# OPL-10. GPU partition allocation (`netbox-gpu-partitions`)

- Package: `netbox-gpu-partitions`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

A GPU operator (a GPU cloud, an AI platform team, a university cluster) cuts expensive accelerators into smaller, isolated slices and hands each slice to a tenant, a virtual machine or a Kubernetes cluster. NVIDIA calls this Multi-Instance GPU (MIG): one physical GPU is split into up to seven hardware-isolated GPU instances, each with its own share of compute and memory. Three questions then have no good home today:

1. *Which slice layouts are possible on this GPU model, and is the planned layout one the hardware will accept?* MIG profile names such as `1g.10gb` differ per GPU model and memory size, and placement is constrained by position, not only by size.
2. *Which physical card, in which server and rack slot, is "device 3" that Kubernetes reports or "gpu:a100_3g.20gb" that Slurm schedules?* The schedulers know their own identifiers. They do not know the NetBox device, module, rack position or tenant.
3. *How many partitions has each tenant been promised, and how many are planned?*

NetBox core holds the GPU card as a `dcim.Module` whose module type uses the "GPU" module-type profile. It does not hold partitions. The state on the scheduler side (live claims, running jobs) is owned by Kubernetes or Slurm and would be stale seconds after a copy, so this plugin does **not** copy it. It records the **intended** layout, the **identity mapping** between NetBox objects and scheduler names, and the **tenant quota**.

## Standards

There is no open standard for GPU partitions. The design follows these vendor and project documents:

- **NVIDIA MIG User Guide.**
  - *Concepts*: a GPU Instance combines memory slices, compute (SM) slices and engines. "As GPU Instances are created and destroyed at different locations, fragmentation can occur", and the position of one instance decides what fits next to it.
  - *Supported MIG profiles*: profile names, fractions of memory and compute, and number of instances per GPU model.
  - *Getting started*: the minimum driver per GPU model, and the commands `nvidia-smi mig -lgip` (profiles) and `nvidia-smi mig -lgipp` (possible placements, written `{<start indices>}:<slice count>`). MIG devices do not survive a reboot of the system.
- **NVML** (`nvml.h`, API version 13): a placement is the "index of first occupied memory slice" and the "number of memory slices occupied"; a new GPU instance fails when it overlaps occupied memory slices; a profile ID is unique within the device.
- **NVIDIA GPU Operator**, MIG strategies `single` and `mixed`, and the `none` default of the NVIDIA Kubernetes device plugin.
- **Kubernetes Dynamic Resource Allocation (DRA)**, `resource.k8s.io/v1`. A driver publishes devices in a `ResourceSlice` with `spec.driver`, `spec.pool.name` and `spec.devices[].name`. Partitionable devices are stable since Kubernetes v1.38.
- **Slurm GRES**: `slurm.conf` names GPUs as `gpu:<type>:<count>`, for example `gres=gpu:a100:1,gpu:a100_3g.20gb:2`. The type must be a substring of the "MIG Profile" string the node logs. Slurm expects MIG devices to be partitioned already.
- **NetBox 4.7.6**: the "GPU" module-type profile has the attributes `gpu`, `memory` (integer, in GB, required) and `interface`. A module type points at its profile through `profile` and holds the values in `attribute_data`.

## Data model

The plugin has nine models. All extend `NetBoxModel`. A generic relation is a `ContentType` foreign key plus an object id, as in NetBox core. A field is optional and empty by default unless it is marked required or has a default.

### Reference data

The key design decision: **placement is data, not arithmetic.** A sum of slice sizes is a necessary check only. The valid layouts come from a placement table per GPU model: for each profile, the start positions it may take.

**MigGpuModel**: one GPU product at one memory size.

- `name`, `slug`: unique, required.
- `memory_gb`: positive integer, required.
- `mig_supported`: boolean, default true. A GPU without MIG can be recorded too; it is only ever handed out whole.
- `compute_slices_total`, `memory_slices_total`: positive integers, required when `mig_supported` is true and empty otherwise.
- `minimum_driver`: text, dotted digits such as `525.85.12`.
- `placement_origin`: `none`, `documentation` or `driver`; required, default `none`. With `none` the placement table is not in use (rule 5).
- `reference_source` (URL), `reference_date` (date), `reference_driver` (text): where and when the rows were taken, and the driver version when known.

**MigModuleType**: which cards are this GPU model.

- `module_type`: one-to-one to `dcim.ModuleType`, required, `CASCADE`. A module type is therefore at most one GPU model.
- `gpu_model`: FK to `MigGpuModel`, required, `PROTECT`.

One GPU model can have several module types, for example the PCIe and SXM variants. The link is made by the operator, never guessed from text.

**MigProfile**: one profile name on one GPU model.

- `gpu_model`: FK, required, `CASCADE`.
- `name`: text, required, as NVIDIA writes it without the "MIG " prefix (`1g.10gb`, `1g.10gb+me`).
- `compute_slices`, `memory_slices`: positive integers, required.
- `memory_gb`: positive integer, required; the size in the name. The driver reports a little less, so the value is a label, not a capacity.
- `max_instances`: positive integer, required.
- `minimum_driver`: text, dotted digits, for a profile that needs a newer driver than its GPU model.
- `nvml_profile_id`: integer, 0 or higher, written by the import, informational. An ID identifies a profile only within one device, so nothing is matched by it across captures.
- Unique together: `gpu_model`, `name`.

**MigPlacement**: one allowed start of a profile.

- `profile`: FK, required, `CASCADE`.
- `start_slot`: integer, 0 or higher, required; the first memory slice.
- `slice_count`: positive integer, required; the memory slices occupied from there.
- Unique together: `profile`, `start_slot`.

### Reference rows that ship with the plugin

`manage.py load_gpu_reference` creates the rows below. It creates a GPU model together with its profiles and placement rows, and only when no GPU model with that name or slug exists. An existing GPU model is left exactly as it is, so an operator's edits and imported placements are safe; profiles it lacks are listed. The slug is the name in lower case with hyphens and without brackets, for example `a100-40gb` and `h100-96gb-gh200`.

Every model with seven compute and eight memory slices has the same seven profiles, which differ only in name:

| Position | Compute | Memory | Instances |
| --- | --- | --- | --- |
| P1 | 1 of 7 | 1 of 8 | 7 |
| P2 (the `+me` profile) | 1 of 7 | 1 of 8 | 1 |
| P3 | 1 of 7 | 2 of 8 | 4 |
| P4 | 2 of 7 | 2 of 8 | 3 |
| P5 | 3 of 7 | 4 of 8 | 2 |
| P6 | 4 of 7 | 4 of 8 | 1 |
| P7 | 7 of 7 | 8 of 8 | 1 |

| GPU model | Minimum driver | P1 (P2 is P1 with `+me`) | P3 | P4 | P5 | P6 | P7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A100 40GB | 450.80.02 | 1g.5gb | 1g.10gb | 2g.10gb | 3g.20gb | 4g.20gb | 7g.40gb |
| A100 80GB | 450.80.02 | 1g.10gb | 1g.20gb | 2g.20gb | 3g.40gb | 4g.40gb | 7g.80gb |
| H100 80GB | 525.85.12 | 1g.10gb | 1g.20gb | 2g.20gb | 3g.40gb | 4g.40gb | 7g.80gb |
| H100 94GB | 525.85.12 | 1g.12gb | 1g.24gb | 2g.24gb | 3g.47gb | 4g.47gb | 7g.94gb |
| H100 96GB (GH200) | 525.85.12 | 1g.12gb | 1g.24gb | 2g.24gb | 3g.48gb | 4g.48gb | 7g.96gb |
| H200 141GB | 550.90.07 | 1g.18gb | 1g.35gb | 2g.35gb | 3g.71gb | 4g.71gb | 7g.141gb |
| B200 180GB | 570.133.20 | 1g.23gb | 1g.45gb | 2g.45gb | 3g.90gb | 4g.90gb | 7g.180gb |
| GB200 186GB | 570.133.20 | 1g.23gb | 1g.47gb | 2g.47gb | 3g.93gb | 4g.93gb | 7g.186gb |
| B300 288GB | 580.82.07 | 1g.34gb | 1g.67gb | 2g.67gb | 3g.135gb | 4g.135gb | 7g.269gb |
| GB300 252GB | 595.58.03 | 1g.31gb | 1g.63gb | 2g.63gb | 3g.126gb | 4g.126gb | 7g.251gb |

The other models have equal compute and memory fractions; the number of instances is in brackets:

| GPU model | Slices | Minimum driver | Profiles |
| --- | --- | --- | --- |
| A30 24GB | 4 | 460.73.01 | 1g.6gb (4), 1g.6gb+me (1), 2g.12gb (2), 2g.12gb+me (1), 4g.24gb (1) |
| RTX PRO 6000 Blackwell 96GB | 4 | 575.51.03 | 1g.24gb (4), 1g.24gb+me (1), 1g.24gb+gfx (4), 1g.24gb+me.all (1), 1g.24gb-me (4), 2g.48gb (2), 2g.48gb+gfx (2), 2g.48gb+me.all (1), 2g.48gb-me (2), 4g.96gb (1), 4g.96gb+gfx (1) |
| RTX PRO 5000 Blackwell 48GB | 2 | 575.57.08 | 1g.24gb (2), 1g.24gb+me (1), 1g.24gb+gfx (2), 1g.24gb+me.all (1), 1g.24gb-me (2), 2g.48gb (1), 2g.48gb+gfx (1) |
| RTX PRO 4500 Blackwell 32GB | 2 | 575.64 | 1g.16gb (2), 1g.16gb+gfx (2), 1g.16gb+me.all (1), 1g.16gb-me (2), 2g.32gb (1), 2g.32gb+gfx (1) |

On these four models the number before `g` is the number of compute slices and of memory slices. `minimum_driver` of a single profile is set where the guide states it: 470 for `1g.5gb+me` (A100 40GB) and `1g.6gb+me`, 525 for `1g.10gb` (A100 40GB) and `2g.12gb+me`.

Placement rows ship for one model only, the A100 40GB, because it is the only one whose `-lgipp` output the guide prints as text. Its `placement_origin` is `documentation`; the page does not state the driver version of the sample, so `reference_driver` is empty.

| Profile | `start_slot` | `slice_count` |
| --- | --- | --- |
| 1g.5gb | 0, 1, 2, 3, 4, 5, 6 | 1 |
| 1g.5gb+me | 0, 1, 2, 3, 4, 5, 6 | 1 |
| 1g.10gb | 0, 2, 4, 6 | 2 |
| 2g.10gb | 0, 2, 4 | 2 |
| 3g.20gb | 0, 4 | 4 |
| 4g.20gb | 0 | 4 |
| 7g.40gb | 0 | 8 |

Every other model starts with `placement_origin` `none`. Its rows are imported from the driver of a real card, or typed in by the operator. Until then its plans are checked by rules 2 to 4, and the plan page says "placement not judged for this GPU model".

### Planning

**GpuPartitionPlan**: the planned state of one physical GPU.

- `module`: one-to-one to `dcim.Module`, required, `PROTECT`; the GPU card. Its server is `module.device`.
- `gpu_model`: FK to `MigGpuModel`, `PROTECT`; never empty in the database. It may be left out in the form, the import and the REST API and is then filled from the module type in `save()`.
- `mode`: `whole` (the GPU is handed out undivided) or `mig`; required, default `mig`.
- `status`: `planned`, `active` or `decommissioning`; required, default `planned`.
- `tenant` (FK to `tenancy.Tenant`, `PROTECT`) and `assigned_object` (generic relation to `virtualization.VirtualMachine`, `virtualization.Cluster` or `ipam.Service`): who has the GPU, used only with mode `whole`.
- `purpose`, `comments`: text.

**PartitionInstance**: one planned GPU instance.

- `plan`: FK, required, `CASCADE`.
- `profile`: FK to `MigProfile`, required, `PROTECT`.
- `start_slot`: integer, 0 or higher (rule 5).
- `status`: `planned`, `allocated` or `released`; required, default `planned`. A released instance has been given back; it still occupies its slots until the row is deleted.
- `tenant`: FK to `tenancy.Tenant`, `PROTECT`.
- `assigned_object`: generic relation to the same three models.
- `purpose`: text.
- Scheduler names, informational and never checked against a scheduler: `mig_uuid` (text, up to 96 characters), `dra_device_name`, `slurm_gres_type` (for example `a100_3g.20gb`).
- Unique together: `plan`, `start_slot`, when `start_slot` is set.

**TenantGpuQuota**: what a tenant was promised.

- `tenant`: FK, required, `PROTECT`. `gpu_model`: FK to `MigGpuModel`, required, `PROTECT`.
- `unit`: `profile`, `any_profile` or `whole_gpu`; required.
- `profile`: FK to `MigProfile`, `PROTECT`; set with unit `profile` and empty otherwise.
- `intended_count`: positive integer, required.
- `valid_from`: date, required. `valid_until`: date.
- `contract_reference`: text.

### Identity

**DeviceIdentity**: the names one physical GPU has elsewhere.

- `module`: one-to-one to `dcim.Module`, required, `CASCADE`. The serial number is the module's own `serial` and is not copied.
- `gpu_uuid`: text, up to 96 characters, unique when set. NVML describes a five-part hexadecimal string of at most 96 characters, and the guide shows it with the prefix `GPU-`. The form is not checked, so that a driver's own spelling is never refused.
- `pcie_address`: text, `domain:bus:device.function` in hexadecimal, as NVML defines it. The domain is padded to eight digits, as `nvidia-smi` prints it (`00000000:36:00.0`), and the value is stored in lower case.
- `driver_version`: text, dotted digits.
- `mig_enabled`: boolean or empty; the MIG mode last seen.
- `dra_driver`, `dra_pool`, `dra_device_name`: `spec.driver`, `spec.pool.name` and `spec.devices[].name` of the whole GPU in its ResourceSlice.
- `slurm_node_name`: the node name in `slurm.conf`. `slurm_gres`: the `name:type` of the whole GPU, for example `gpu:a100`.
- `observed_at`: date and time, read-only; when an import last confirmed the row.

The names are stored without a check because the drivers choose them. NVIDIA's own DRA driver, for example, uses the driver name `gpu.nvidia.com`, the node name as pool name, and device names such as `gpu-0` and `gpu-0-mig-1g5gb-19-0`, which contain the index of the GPU and not its identity. The attributes that a driver publishes are not copied.

**GpuNodePolicy**: the Kubernetes MIG strategy of one GPU server.

- `device`: one-to-one to `dcim.Device`, required, `CASCADE`.
- `strategy`: `none`, `single` or `mixed`; required, default `none`, as in the NVIDIA device plugin.
- `cluster`: FK to `virtualization.Cluster`, `SET_NULL`; the Kubernetes cluster the node belongs to.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. A rule over several instances is checked when an instance is saved, against the other instances of the plan, and when the plan is saved. Two values are filled or changed in `save()`: the `gpu_model` of a plan and the form of `pcie_address`; `clean()` applies the same step before it checks. A deletion is refused by `PROTECT` where the use is a foreign key. Where it depends on a status, a placement or a generic relation, a `pre_delete` receiver raises `AbortRequest`; NetBox's own receiver does not empty generic relations, so the use is still there to be found.

**Reference data**

1. The slices of a profile are not more than the totals of its GPU model, and the totals are not lowered below them or below an existing placement row. Only a GPU model with `mig_supported` has profiles, and `mig_supported` cannot be cleared while it has any, or while a plan of the model has mode `mig`. A placement lies inside the GPU: `start_slot` plus `slice_count` is at most `memory_slices_total`. `placement_origin` can leave `none` only when the model has at least one placement row and every instance of the model, whatever its status, that has a `start_slot` passes rule 5. It can be set back to `none` at any time. While it is `none`, rows can be entered, changed and deleted in any order. While it is not `none`, the last placement row of the model cannot be deleted on its own.
2. What is in use is protected. A GPU model or profile used by a plan, instance or quota cannot be deleted. While a profile is used by an instance, its `name`, `compute_slices`, `memory_slices` and `max_instances` cannot change, nor can the slice totals of its GPU model. While `placement_origin` is not `none`, a placement row on which an instance stands cannot be changed or deleted. The two rules on deleting placement rows hold when the deletion is started on the row itself; rows that go with an unused profile or GPU model are not refused. A `MigModuleType` row cannot be changed or deleted while a module of that type has a plan; the module type itself is then protected as well.

**Plans and instances**

3. The module type of the plan's module is linked to a GPU model by `MigModuleType`, and `gpu_model` is that model; this is checked when the plan is created and when `gpu_model` changes, so that a plan can still be wound down after its card was changed. `gpu_model` cannot change while the plan has instances. The mode `mig` needs `mig_supported` when the plan is created or its mode or GPU model changes. The module of a plan cannot change after creation. An instance belongs to a plan with mode `mig`, and its profile belongs to the GPU model of the plan. The mode cannot become `whole` while the plan has instances.
4. The instances of one profile in a plan are at most `max_instances`. The sum of `compute_slices` is at most `compute_slices_total`, and the sum of `memory_slices` at most `memory_slices_total`. Instances of every status count. These budgets are necessary, not sufficient.
5. When `placement_origin` is not `none`, an instance needs a `start_slot` when it is created, when its profile or slot changes, and when its plan is moved to `active`. The pair of profile and `start_slot` is in `MigPlacement`, and the slots of the plan's instances (`start_slot` up to `start_slot` plus `slice_count` minus 1) do not overlap. With `none` a `start_slot` may be entered but is not judged. An instance that was saved without a `start_slot` before the table was in use is shown with a warning; it can still be edited otherwise and released. The plan page says "valid against the placement table", never "valid".
6. Status and assignment agree:
   - an `allocated` instance has a tenant and an `assigned_object`, and its plan was `active` when it was allocated;
   - a `planned` instance may have a tenant, as a reservation, but no `assigned_object`;
   - a `released` instance has neither;
   - a plan cannot go back to `planned` while it has an allocated instance or, with mode `whole`, an `assigned_object`. It can go to `decommissioning`; its instances then stay allocated until they are released, but no further one can be allocated.
7. With mode `whole` the plan may have a tenant; an `assigned_object` needs a tenant and is first set while the plan is `active`. With mode `mig` both are empty on the plan.
8. The assigned object is one of the three allowed types and exists. When it has a tenant of its own, that tenant equals the tenant of the instance or plan. A service has no tenant field, so the tenant of its parent device or virtual machine is compared; a service whose parent is an FHRP group is not judged. The comparison is made when the tenant or the assigned object of the instance or plan is set or changed.

**Identity and quota**

9. The module of a `DeviceIdentity` has a module type that uses the module-type profile named `GPU` or is linked by `MigModuleType`. The three `dra_` fields together are unique when all are set. `pcie_address` is unique among the modules of one device. `slurm_node_name` with `slurm_gres` is not unique, because several GPUs of a node share one type.
10. The profile of a quota belongs to its GPU model. `valid_until` is not before `valid_from`. Two quotas with the same tenant, GPU model, unit and profile do not overlap in time; an empty `valid_until` means no end.

Conditions shown as warnings on the page of the object and in the list filter "has warnings":

- **Card and model.** The `memory` attribute of the module type differs from `memory_gb` of the linked GPU model, or the type of the module was changed and is no longer linked to the plan's GPU model.
- **Driver.** The plan is `active` and `driver_version` of the card is lower than `minimum_driver` of the GPU model or of a profile in the plan. Versions are compared number by number; `525` is the same as `525.0.0`. It is a warning because the driver version is an observation, and an observation is never refused.
- **MIG mode.** The plan is `active` and `mig_enabled` does not match its mode.
- **Node strategy.** The active plans of a device do not fit its `GpuNodePolicy`: with `single`, either no plan has mode `mig`, or all have it, each has at least one instance, and all instances use one profile name; with `none`, no plan has mode `mig`. It is a warning because plans change one at a time, and a node could otherwise never be moved from one profile to another.
- **Tenant.** The tenant of an assigned object was changed afterwards and differs.
- **Quota.** More is planned and allocated for a tenant than the quota valid today promises.

**Deletion.** An allocated instance cannot be deleted; it is released first. A plan with an allocated instance or an `assigned_object` cannot be deleted; otherwise its instances go with it. A module with a plan cannot be deleted, and so neither can its device. A virtual machine, cluster or service cannot be deleted while an instance or plan is assigned to it, because the slice would otherwise look handed out to nobody. Identity rows and node policies are deleted with their module or device.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST and GraphQL; filters by tenant, GPU model, profile, device, status and warnings; a search index on GPU model names, profile names, UUIDs and scheduler names.
- **GPU tab** on module and device pages: per GPU the plan, the instances drawn on a strip of slots 0 to `memory_slices_total` minus 1, the free slots, the budgets, the tenants, the identity and the warnings.
- **Tenant tab:** the instances and whole GPUs of a tenant, and per valid quota the promised, planned and allocated numbers. A quota with unit `profile` counts instances of that profile, `any_profile` all instances on that GPU model, and `whole_gpu` plans with mode `whole`. Planned instances count when they carry the tenant; released ones do not count. A whole GPU counts as allocated when it has an `assigned_object`, else as planned.
- **Next free placement:** `GET /api/plugins/gpu-partitions/plans/<id>/available-placements/?profile=<id>` returns the start slots that pass rules 4 and 5, lowest first. A `POST` with the same input and an optional `tenant` creates a `planned` instance at the lowest one, under a lock on the plan. Both are refused for a plan with mode `whole`, and when `placement_origin` is `none`. The answer to a full GPU is an empty list for `GET` and a refusal for `POST`.
- **Possible layouts:** `GET /api/plugins/gpu-partitions/gpu-models/<id>/layouts/` lists full layouts as numbers per profile, for example `{"3g.20gb": 1, "2g.10gb": 1, "1g.5gb": 2}`. A combination is listed when at least one arrangement of it takes no further instance, and one such set of start slots is given with it. With `?plan=<id>` only layouts that contain the plan's present instances are listed. It is refused when `placement_origin` is `none`. For the A100 40GB rows above it lists 64 different layouts.
- **Not done:** no writes to Kubernetes, Slurm or a GPU, no copy of live claims, no billing.

### Import of placements

`manage.py import_mig_placements <gpu-model-slug> <lgip-file> <lgipp-file> [--gpu-index 0] [--driver <version>] [--dry-run]`, and a REST action on the GPU model with the same input. The two files are the output of `nvidia-smi mig -lgip` and `nvidia-smi mig -lgipp` from one run on one server with a card of that model. `-lgipp` prints only profile IDs, so the first file is needed to find the names.

1. From `-lgip` the import reads, for the given GPU index, the lines `MIG <name> <ID> <free>/<total>`; from `-lgipp` the lines `GPU <index> Profile ID <ID> Placements: {<starts>}:<count>` (also written `Placement`, and with or without a space before the colon).
2. It is refused when a file has no such line for the index, when an ID of the second file is missing in the first, when a profile name is unknown for the GPU model (the operator adds the profile first), when rule 1 fails, or when an instance of an existing plan with a `start_slot` would no longer pass rule 5. The refusal names every profile or plan concerned, and nothing is changed.
3. Otherwise, in one transaction, it sets `placement_origin` to `none`, replaces all placement rows of the model, writes `nvml_profile_id`, and sets `placement_origin` to `driver`, which runs the check of rule 1. It also sets `reference_date` to today and `reference_driver` to the given version. `reference_source` is emptied.
4. It reports, without refusing, profiles that the driver does not list (they get no placement and so cannot be planned), a total that differs from `max_instances`, and a count that differs from `memory_slices`.

Placement rows on which instances stand can be replaced this way or, by hand, after `placement_origin` was set to `none`; in both cases rule 1 checks all instances before the new table is in use.

### Import of identities and drift report

`manage.py import_gpu_state <file> [--dry-run]` and `POST /api/plugins/gpu-partitions/import-state/` read a JSON file of the plugin's own format. The operator's collector writes it; fetching the data from the servers, Kubernetes or Slurm is not part of the plugin, but an example file is in its documentation.

```json
{
  "format": "netbox-gpu-partitions/1",
  "observed_at": "2026-12-25T08:00:00Z",
  "nodes": [
    {
      "device": "gpu-node-01",
      "site": "zrh1",
      "driver_version": "550.90.07",
      "slurm_node_name": "tux1",
      "gpus": [
        {
          "serial": "1234567890",
          "uuid": "GPU-e86cb44c-6756-fd30-cd4a-1e6da3caf9b0",
          "pcie_address": "00000000:36:00.0",
          "mig_enabled": true,
          "slurm_gres": "gpu:a100",
          "dra": {"driver": "gpu.nvidia.com", "pool": "gpu-node-01", "device": "gpu-0"},
          "instances": [
            {
              "profile": "3g.20gb",
              "start": 4,
              "uuid": "MIG-c7384736-a75d-5afc-978f-d2f1294409fd",
              "dra_device": "gpu-0-mig-3g20gb-9-4",
              "slurm_gres_type": "a100_3g.20gb"
            }
          ]
        }
      ]
    }
  ]
}
```

Required are `format`, `observed_at`, `nodes`, in a node `device` and `gpus`, in a GPU `mig_enabled` and either `serial` or `pcie_address`, and in an instance `profile` and `start`. A missing `instances` means "not collected": instances are then neither written nor compared. An empty list means that the GPU has none. `site` is the slug of the site; instead of `device` and `site`, `device_id` can give the NetBox id. An unknown key is refused, so that a misspelt one is noticed.

- **Matching.** A node is matched by name and, when given, site; a name that fits several devices is an error of that node. A GPU is matched to a module of that device by `serial`, and without a serial, or when no module has it, by the `pcie_address` of an existing identity, unless that module has another serial number than the file gives. A serial that several modules of the device share matches none of them. What cannot be matched is listed and not stored; the rest is imported.
- **Writing.** For a matched GPU the import creates or updates the `DeviceIdentity`. A key that is missing from the file leaves its field as it is. For each instance of the plan with the same profile and start slot it writes `mig_uuid`, `dra_device_name` and `slurm_gres_type`; a MIG device gets a new UUID when it is created again, so the last one seen wins. It writes these fields only, without running the other rules, because they are observations. The import never changes a plan, an instance's place or its status. Data with an `observed_at` older than the stored one is skipped. When a value that rule 9 or `gpu_uuid` keeps unique, `pcie_address` included, now belongs to another card, it is first removed from the identity that held it.
- **Drift report.** The answer lists for each GPU: observed but without a plan; mode differs; profiles missing on the GPU; profiles missing in the plan; and instances with the right profile at another start slot, shown as "moved". The last is separate because the NVIDIA driver chooses the positions itself when several profiles are created together. An instance with the status `planned` that is not on the GPU is not reported while its plan is not `active`. The report is returned and shown, not stored.

## Design risks

- **Placement tables need real cards.** For every model except the A100 40GB the only textual source is a card's driver. NVIDIA's open-source test library (`go-nvml`) holds placement tables for more models, but they are not used, because its H100 table gives `3g` profiles three slices where the guide gives four of eight.
- **Rules beyond the table.** The plugin judges position, budgets and counts only. Limits that come from media engines (`+me.all` takes all of them) or from older drivers (before release R510 a `4g` and a `3g` profile could not be combined on an A100) are not judged.
- **Placements may change with the driver.** No source that was read says whether they do. `reference_driver` records the version, and a new import replaces the table.
- **Not modelled.** Compute Instances, the subdivision of a GPU instance; time-slicing and MPS, which share a GPU without hardware isolation and are settings of the scheduler; DRA counter sets and compatibility groups, which are the scheduler's own state.
- **GPUs without rows.** The H20 is supported by MIG, but the guide has no profile table for it; the operator can enter it by hand. The Thor iGPU shares the system memory and has no memory slices, so it does not fit this model.
- **Vendor.** The partition model is NVIDIA's. Other vendors' GPUs can be recorded only as whole GPUs.
- **Overlap with NetBox Labs' NVIDIA integration.** The models of `netbox-nv-config-manager` are fabric models: overlays, VXLANs, InfiniBand keys, NVLink domains, resource blocks and configuration state. Its "partitions" are InfiniBand and NVLink partitions. It holds no GPU slices.
- **Overlap with [`netbox-ai`](https://github.com/JamesonRGrieve/netbox-ai)** (AGPL-3.0; its README names NetBox 4.6 and 4.7). It places models on whole GPUs by their memory. Its README does not mention MIG or partitions. This plugin uses none of its code and does not depend on it.
- **Stale identity data.** The identities are as fresh as the last import. `observed_at` is shown beside them.
- **Core profile.** The `interface` attribute of the core "GPU" profile lists PCIe values only, so an SXM card cannot record its interface there. The plugin reads only the profile name and `memory`.

## Sources

Read on 21 December 2026:

- Kubernetes documentation: the DRA concepts page.
- NetBox 4.7.6 code: `dcim/migrations/0206_load_module_type_profiles.py`, `dcim/choices.py`, `ipam/models/services.py`, `netbox/models/__init__.py`.

Read on 25 December 2026:

- The README of the `netbox-ai` project: <https://github.com/JamesonRGrieve/netbox-ai>.
- NVIDIA MIG User Guide: Concepts, Supported GPUs, Supported MIG profiles and Getting started.
- NVIDIA `nvml.h`, API version 13, in the `go-nvml` repository, and the GPU definitions of its test library.
- NVIDIA GPU Operator: GPU Operator with MIG; the README of the NVIDIA Kubernetes device plugin.
- The source of the NVIDIA DRA driver (`kubernetes-sigs/dra-driver-nvidia-gpu`, main branch, version v0.6.0-dev): device names, pool names and attributes.
- Kubernetes documentation: the DRA features page. Slurm documentation: the GRES page.
- The README and models of `netboxlabs/netbox-nv-config-manager`, and the NetBox Labs article on NVIDIA of 13 October 2026.
- NetBox 4.7.6 code: `dcim/migrations/initial_data/module_type_profiles/gpu.json`, `dcim/models/modules.py`, `dcim/models/devices.py`, `virtualization/models/`, `core/signals.py`.
