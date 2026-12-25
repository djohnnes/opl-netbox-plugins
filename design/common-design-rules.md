# Common design rules

These rules apply to all eighteen OPL plugins (OPL-01 to OPL-18). They state facts about NetBox 4.7.6 that every plugin design relies on.

The following NetBox 4.7.6 facts were taken from the NetBox 4.7.6 source code (paths relative to the `netbox/` folder of the source tree). Every plugin follows them.

**Core models.** Every core model named in this document exists in 4.7.6:

- `dcim`: `Device`, `Interface`, `Module`, `ModuleType`, `ModuleTypeProfile`, `Site`, `Location`, `Rack`, `PowerFeed`, `Platform`, `Cable`, `Region`, `DeviceType`, `Manufacturer`, `PowerPanel`, `PowerPort`, `PowerOutlet`, `ConsoleServerPort`, `InventoryItem`;
- `ipam`: `Prefix`, `IPAddress`, `VRF`, `Service`, `FHRPGroup`;
- `virtualization`: `VirtualMachine`, `Cluster`;
- `circuits`: `Circuit`, `CircuitTermination`, `Provider`, `ProviderAccount`;
- `wireless`: `WirelessLink`;
- `tenancy`: `Tenant`, `Contact`, `ContactAssignment`, `ContactRole`;
- `users`: `User`, `Token`, `Owner`; `core`: `ObjectChange`.

The cooling models of 4.7 are `dcim.CoolingSource`, `dcim.CoolingFeed`, `dcim.CoolingIntake` and `dcim.CoolingOutflow`; racks carry `cooling_capability`, `cooling_capacity` and `cooling_feeds`. NetBox 4.7.6 ships a "GPU" module-type profile, loaded by `dcim/migrations/0206_load_module_type_profiles.py:19` from `dcim/migrations/initial_data/module_type_profiles/gpu.json`. Devices and VMs have no `retired` status; `decommissioning` and `offline` exist (`dcim/choices.py:202-211`, `virtualization/choices.py:50-56`).

**1. Base classes.** Plugin models extend `NetBoxModel` (`netbox/models/__init__.py:134`), which gives change logging, journal entries, tags, custom fields, custom validation and event rules. A plugin may use `PrimaryModel` instead (documented in `docs/plugins/development/models.md:76-82`), which adds `description`, `comments` and an optional `owner`.

**2. No plugin field is named `owner`.** `PrimaryModel` already defines `owner`, a foreign key to `users.Owner`, through `OwnerMixin` (`netbox/models/mixins.py:15-25`, `netbox/models/__init__.py:147`). A plugin field of that name would clash. Responsible people are held in fields such as `responsible_contact` or `owner_contact`, or as contact roles.

**3. People are NetBox contacts.** `NetBoxModel` does not include `ContactsMixin`. A model that needs contacts takes `netbox.models.features.ContactsMixin` (`netbox/models/features.py:423-431`), which is documented for plugins, registers the "contacts" feature and its Contacts tab, and lets `tenancy.ContactAssignment` rows point at the object. A `ContactAssignment` holds its object through a ContentType and `object_id` and has a `role` (`tenancy/models/contacts.py:130-145`); `ContactAssignment.clean()` refuses an object type without the feature. Roles that count as "owner", "custodian" or "human oversight" are named by plugin settings. A person on whom a save rule depends may stay an explicit foreign key to `tenancy.Contact`, because contact assignments are saved after the object.

**4. Generic relations.** A reference to one of several core models is a `ContentType` foreign key plus a positive big integer object id, with a `GenericForeignKey`, limited by `limit_choices_to` to the listed models; this is how core `ipam.Service` holds its parent (`ipam/models/services.py:162-171`).

**5. `ipam.Service` has a generic parent and no tenant.** Its parent is `parent_object_type` + `parent_object_id`, limited to `dcim.Device`, `ipam.FHRPGroup` and `virtualization.VirtualMachine` (`ipam/constants.py:85-89`). It has no `tenant` field. A rule that needs a service's tenant or site reads the parent device or VM; a service whose parent is an FHRP group is not judged.

**6. Save rules in `clean()`.** Validation sits in each model's `clean()`, so the UI form, CSV import and the REST API (`netbox/api/serializers/base.py:142`) refuse the same input. A rule that needs related rows is checked when the parent is moved to the status that requires them, because related rows are created after the parent.

**7. Refusing a write from outside the model.** NetBox's plugin documentation (`docs/plugins/development/exceptions.md`) describes a receiver on Django's `pre_save` signal that raises `utilities.exceptions.AbortRequest` to abort a create, update or delete, single or bulk. `NetBoxModelViewSet.dispatch()` turns it into HTTP 400 with `{"detail": <message>}` (`netbox/api/viewsets/__init__.py:271-278`); bulk create, update and delete report it per object with 400 (`netbox/api/viewsets/mixins.py:521, 667, 819`); the generic edit, delete and bulk views show its message (`netbox/views/generic/object_views.py:354, 503, 643`; `netbox/views/generic/bulk_views.py:466, 776, 1009, 1171, 1281, 1426`).

**8. Change-log retention.** NetBox deletes change-log rows older than `CHANGELOG_RETENTION` days, default 90, 0 meaning keep for ever (`netbox/config/parameters.py:179-185`), through a daily system job (`core/jobs.py:61, 126-140`). A plugin that must keep an audit record longer copies what it needs.

**9. Middleware and system jobs.** A plugin can add middleware through `PluginConfig.middleware` (`netbox/plugins/__init__.py:79`); it is appended after NetBox's own middleware (`netbox/settings.py:1027-1030`), so it runs after `CoreMiddleware` has set `request.id` (`netbox/middleware.py:70`). A plugin can register a recurring job as a `JobRunner` subclass with `@system_job(interval=...)` (`netbox/jobs.py:45-58, 74`), scheduled when the RQ worker starts (`docs/plugins/development/background-jobs.md:96-123`; `core/management/commands/rqworker.py:19`).

**10. The documented plugin pattern.** Each plugin provides the standard generic views (list, detail, add/edit, import, bulk edit, bulk delete); a REST API built on `NetBoxModelSerializer` and `NetBoxModelViewSet` with nested brief objects; filter sets; GraphQL types in the documented strawberry pattern; search indexes; a menu; tabs on core objects registered with `register_model_view`; and template extensions for panels. Rows that a plugin derives or records itself have read-only views; the design says which. NetBox Custom Objects can hold similar records but cannot express the cross-field rules these specifications enforce, which is the main reason for a plugin.

**11. Refusing a delete.** NetBox's own `pre_delete` receiver (`handle_deleted_object` in `netbox/core/signals.py`) is connected before any plugin's. Inside a request it removes the object from every many-to-many field of a change-logged model and empties every nullable foreign key to it, unless that key is `CASCADE` or `RESTRICT`. A plugin receiver that then looks for uses in those fields finds none and refuses nothing. A use that must block a delete is therefore a foreign key with `on_delete=PROTECT`, which Django checks before any signal is sent; for a many-to-many relation the key sits on a through model. NetBox also writes a change-log row for every object it deletes or changes on the way, so deleting an object with many dependent rows takes time. A plugin receiver on `pre_delete` is right only for conditions that do not depend on such fields, for example the status of the object itself. `bulk_create()` and queryset `update()` send no `pre_save` signal at all.

**12. Filling or changing a value on save.** The REST API runs `clean()` on an instance that it builds only for the check. On create it then builds a new instance from the validated input, so a value that `clean()` wrote is lost; on update the submitted value overwrites it. Only `custom_field_data` and the scalar fields a serializer names in `Meta.model_clean_fields` are carried over (`ValidatedModelSerializer` in `netbox/api/serializers/base.py`). A value that a plugin fills, normalises or empties is therefore set in the model's `save()`, and `clean()` applies the same step first, so that the check sees the final value. Where a design says "on save", this is meant.

## Reading the design documents

- **Unconfirmed points.** A value, statement or reference that could not be confirmed in a primary source is named as such where it appears: as a vendor value, as an assumption, or as a value that is stored without a check. The design does not depend on it.
- **Rules are enforced in `clean()`.** A rule listed under "Rules enforced on save" sits in the model's `clean()`. NetBox 4.7.6 runs `clean()` for the UI form, for CSV import (both through model forms) and for the REST API, whose serializers call `full_clean()` on the instance (`netbox/api/serializers/base.py:142`). The three ways in therefore accept and refuse the same input. Where a rule is enforced elsewhere (in `save()`, at export time, by an importer, by a signal receiver or by a background job), its specification says so.
- **Numbering.** Plugins are numbered 1 to 18 throughout and referred to as "plugin N". Rule numbers are local to each plugin.
- **Standards and law.** Article numbers and clause references tell the reader where a field or rule comes from. They are not a statement that a legal duty applies to the operator; legal classification is the operator's decision.
