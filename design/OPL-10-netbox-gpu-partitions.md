# OPL-10. GPU partition allocation (`netbox-gpu-partitions`)

- Package: `netbox-gpu-partitions`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

A GPU operator (a GPU cloud, an AI platform team, a university cluster) cuts expensive accelerators into smaller, isolated slices and hands each slice to a tenant, a virtual machine or a Kubernetes cluster. NVIDIA calls this Multi-Instance GPU (MIG): one physical GPU is split into up to seven hardware-isolated GPU instances (four on the A30), each with its own share of compute and memory. Three questions then have no good home today:

1. *Which slice layouts are possible on this GPU model, and is the planned layout one the hardware will actually accept?* MIG profile names such as `1g.10gb` differ per GPU model and memory size, and placement is constrained by position, not only by size.
2. *Which physical card, in which server and rack slot, is "device 3" that Kubernetes reports or "gpu:a100_3g.20gb" that Slurm schedules?* The schedulers know their own identifiers. They do not know the NetBox device, module, rack position or tenant.
3. *How many partitions has each tenant been promised, and how many are planned?*

NetBox core holds the GPU card as a `dcim.Module` whose module type uses the "GPU" module-type profile. It does not hold partitions. The scheduler-side state (live claims, running jobs) is owned by Kubernetes or Slurm and would be stale seconds after a copy, so this plugin deliberately does **not** copy it. It records the **intended** layout, the **identity mapping** between NetBox objects and scheduler names, and the **tenant quota**.

## Standards

Dates are those of the pages read on 21 December 2026.

- **NVIDIA MIG User Guide.**
  - *Supported MIG profiles* page: profile names, instance counts, fraction of streaming multiprocessors (SMs, the GPU's compute units) and fraction of memory, per GPU model; the meaning of the name suffixes.
  - *Concepts* page: placement rules, and the terms GPU Instance (GI) and Compute Instance (CI). The page has not been checked again since the statements below were taken from it (open question Q1).
  - *Getting started* page: the minimum driver per GPU model (prerequisites table); `nvidia-smi mig -lgip` lists profiles with their IDs; `nvidia-smi mig -lgipp` prints the possible placements per profile in the form `{<start indices>}:<slice count>`.
- **NVIDIA GPU Operator, MIG with Kubernetes**: the `single` and `mixed` strategies. The page has not been checked again (open question Q2).
- **Kubernetes Dynamic Resource Allocation (DRA).**
  - Core DRA: "Stable since Kubernetes v1.35", "first available in the v1.30 release", feature gate `DynamicResourceAllocation` locked (DRA concepts page, last modified 23 November 2026).
  - *Partitionable devices*: "Stable since Kubernetes v1.38", feature gate `DRAPartitionableDevices` locked (DRA features page). An older source reported KEP-4815 at beta in v1.36; the current page is newer and is the one followed.
  - *Device compatibility groups*: "Alpha since Kubernetes v1.37; disabled by default", so the plugin does not model them.
  - ResourceSlice field names: from the example on the DRA features page, `apiVersion: resource.k8s.io/v1` (see DeviceIdentity).
- **Slurm GRES (Generic RESource)**, page labelled "Version 26.11":
  - the `--gres` job option takes "the form `name[:type:count]`"; the page's MIG node example is `NodeName=tux[1-16] gres=gpu:a100:1,gpu:a100_3g.20gb:2` in `slurm.conf`;
  - `AutoDetect=nvml` in `gres.conf` for nodes with MIGs;
  - the type "must be a substring of the "MIG Profile" string as reported by the node in its slurmd log under the `debug2` log level";
  - "The sanity-check AutoDetect mode is not supported for MIGs."
- **NetBox 4.7.6** (release 4.7.6 of 24 November 2026; code read in the NetBox 4.7.6 source, paths relative to the `netbox/` folder of the source tree):
  - the "GPU" profile is loaded by migration `dcim/migrations/0206_load_module_type_profiles.py:19` from `dcim/migrations/initial_data/module_type_profiles/gpu.json`;
  - its schema has three attributes: `gpu` (string, title "GPU", gpu.json:14-17), `memory` (integer, title "Memory (GB)", **required**, gpu.json:18-25) and `interface` (string, one of `PCIe 4.0`, `PCIe 4.0 x8`, `PCIe 4.0 x16`, `PCIe 5.0 x16`, gpu.json:5-13). The database row in a running NetBox 4.7.6 instance holds the same schema (read with `manage.py shell`, 21 December 2026);
  - a module type points at its profile through `ModuleType.profile` (FK, PROTECT, `dcim/models/modules.py:126`); the attribute values sit in `ModuleType.attribute_data` (JSON, modules.py:168) and are validated against the profile's schema in `ModuleType.clean()` (modules.py:293-299). `ModuleTypeProfile.name` is unique (modules.py:96-100);
  - `dcim.Module` has `device` (modules.py:379), `module_bay` (384), `module_type` (389), `status` (`ModuleStatusChoices`: offline, active, planned, staged, failed, decommissioning; `dcim/choices.py:261-270`), `serial` (max 50 characters, modules.py:400) and `asset_tag` (unique, modules.py:405);
  - plugin models extend `NetBoxModel` (`netbox/models/__init__.py:134`).

Not read, so marked where used: the NVML (NVIDIA Management Library) placement API, the GPU Operator page of the current release (open question Q2), the AWS Parallel Computing Service page (a secondary source) and NVIDIA's driver release notes (open questions Q3 and Q8).

## Data model

**Core models used.** `dcim.Module` (the GPU card), `dcim.ModuleType`, `dcim.ModuleTypeProfile`, `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster`, `ipam.Service`, `tenancy.Tenant`, all confirmed in NetBox 4.7.6. All plugin models extend `NetBoxModel`. Every generic relation is a `ContentType` foreign key plus a `PositiveBigIntegerField` object id, as core `ipam.Service` holds its parent (`ipam/models/services.py:162-171`).

### Reference data (shipped, editable, versioned)

The key design decision: **placement is data, not arithmetic.** A sum of slice sizes is a necessary check only. NVIDIA states that "the physical position of one GPU Instance will play a role in which other GPU Instances can be instantiated next to it" and that creating and destroying instances at different places fragments the GPU (Concepts page; open question Q1). The valid layouts therefore come from a per-GPU-model **placement table**: for each profile, the list of start positions it may occupy and the number of slices it occupies there.

**MigGpuModel**: one row per GPU product and memory size.

- `name` (unique, for example "H100 80GB"), `slug` (unique).
- `module_types`: many-to-many to `dcim.ModuleType`; the module types (for example the PCIe and SXM variants) whose cards are this GPU model. Matching is by explicit link, never by guessing from text.
- `memory_gb`: positive integer.
- `compute_slices_total`: positive integer; 7 for the A100, H100 and B200, 4 for the A30 (the "fraction of SMs" column: `x/7`, `x/4`).
- `memory_slices_total`: positive integer; 8 for A100, H100 and B200, 4 for A30 (the "fraction of memory" column: `x/8`, `x/4`).
- `mig_supported`: boolean.
- `minimum_driver`: optional text, the driver floor of the getting-started prerequisites table: A100 "R450 (>= 450.80.02)", A30 "R460 (>= 460.73.01)", H100 "R525 (>= 525.85.12)", B200 "R570 (>= 570.133.20)".
- `reference_source` (URL), `reference_date` (date): where and when the rows were taken.
- `placement_origin`: choice `imported-from-driver`, `typed-from-documentation`, `none`. See rule 1.

**MigProfile**: one row per profile name on one GPU model.

- `gpu_model`: FK to `MigGpuModel` (PROTECT). Unique on (`gpu_model`, `name`).
- `name`: text, exactly as NVIDIA writes it without the "MIG " prefix (`1g.10gb`, `1g.10gb+me`, `7g.80gb`). Suffixes defined on the supported-profiles page: `+me` "includes at least one media engine (NVDEC, NVENC, NVJPG, or OFA)"; `+gfx` "adds graphics API support", new in the GB20X architecture; `+me.all` allocates all media engines, no graphics; `-me` excludes all media engines. Of the four seeded GPU models only `+me` occurs; the other three appear in the RTX PRO and Thor tables.
- `compute_slices`: positive integer, the numerator of the fraction of SMs; equal to `compute_slices_total` where the page writes "Full".
- `memory_slices`: positive integer, the numerator of the fraction of memory written over `memory_slices_total` (the page writes 1g.20gb on H100 as `1/4`, stored as 2 of 8); `memory_slices_total` where the page writes "Full".
- `memory_gb`: positive integer, the nominal size in the name. The driver reports less (4.75 for `1g.5gb` in the guide's `-lgip` sample), so the value is a label, not a capacity.
- `max_instances`: positive integer, the "Number of Instances Available" column.
- `nvml_profile_id`: optional integer, informational. The guide's A100 40GB `-lgip` sample shows 19 `1g.5gb`, 20 `1g.5gb+me`, 15 `1g.10gb`, 14 `2g.10gb`, 9 `3g.20gb`, 5 `4g.20gb`, 0 `7g.40gb`. Whether IDs are stable across GPU models or drivers is an open question (Q4).

Seeded profile rows (supported-profiles page, read 21 December 2026; compute and memory fractions in brackets):

| GPU model | Profiles: name (instances) [SMs, memory] |
| --- | --- |
| H100 80GB | 1g.10gb (7) [1/7, 1/8], 1g.10gb+me (1) [1/7, 1/8], 1g.20gb (4) [1/7, 2/8], 2g.20gb (3) [2/7, 2/8], 3g.40gb (2) [3/7, 4/8], 4g.40gb (1) [4/7, 4/8], 7g.80gb (1) [7/7, full] |
| A100 40GB | 1g.5gb (7) [1/7, 1/8], 1g.5gb+me (1) [1/7, 1/8], 1g.10gb (4) [1/7, 2/8], 2g.10gb (3) [2/7, 2/8], 3g.20gb (2) [3/7, 4/8], 4g.20gb (1) [4/7, 4/8], 7g.40gb (1) [7/7, full] |
| A30 24GB | 1g.6gb (4) [1/4, 1/4], 1g.6gb+me (1) [1/4, 1/4], 2g.12gb (2) [2/4, 2/4], 2g.12gb+me (1) [2/4, 2/4], 4g.24gb (1) [4/4, full] |
| B200 180GB | 1g.23gb (7) [1/7, 1/8], 1g.23gb+me (1) [1/7, 1/8], 1g.45gb (4) [1/7, 2/8], 2g.45gb (3) [2/7, 2/8], 3g.90gb (2) [3/7, 4/8], 4g.90gb (1) [4/7, 4/8], 7g.180gb (1) [full, full] |

A100 80GB, H200, GB200, B300, H20 and the other supported GPUs have tables on NVIDIA's pages that were not read (open question Q5). That the H100 80GB and A100 80GB share profile names has not been checked (open question Q5).

**MigPlacement**: one row per allowed start of a profile.

- `profile`: FK to `MigProfile` (CASCADE).
- `start_slot`: non-negative integer, zero-based, below `memory_slices_total`.
- `slice_count`: positive integer, the number of slices the instance occupies from that start.
- Unique on (`profile`, `start_slot`).

**Where the placement table comes from.** NVIDIA's documentation shows placements of most models only as figures, which cannot be read as text. The one textual source is the output of `nvidia-smi mig -lgipp`. The getting-started page prints it in full for an A100 40GB:

| Profile (ID) | Placements |
| --- | --- |
| 1g.5gb (19) | `{0,1,2,3,4,5,6}:1` |
| 1g.5gb+me (20) | `{0,1,2,3,4,5,6}:1` |
| 1g.10gb (15) | `{0,2,4,6}:2` |
| 2g.10gb (14) | `{0,2,4}:2` |
| 3g.20gb (9) | `{0,4}:4` |
| 4g.20gb (5) | `{0}:4` |
| 7g.40gb (0) | `{0}:8` |

Therefore:

1. The A100 40GB placement rows are seeded from that printed sample, with `placement_origin = typed-from-documentation` and the page as `reference_source`. The driver version of the sample is not stated on the page (open question Q6).
2. Every other model's placement rows are **imported from the driver**: the operator runs `nvidia-smi mig -lgipp` once per GPU model on a real card and loads the text with `manage.py import_mig_placements <gpu-model-slug> <file>`, which sets `placement_origin = imported-from-driver`. The plugin ships no placement row it cannot trace to such an output.
3. In the A100 40GB sample `slice_count` equals the memory-fraction numerator for all seven profiles. Whether this holds for other models is an open question (Q7); the plugin stores both values and never derives one from the other.
4. Until a model has placement rows, its plans are checked by rules 2 to 4 only, and the plan page says "placement not judged for this GPU model".

### Planning objects

**GpuPartitionPlan**: the planned state of one physical GPU.

- `module`: one-to-one FK to `dcim.Module` (CASCADE): the GPU card. Its device is `module.device`.
- `gpu_model`: FK to `MigGpuModel` (PROTECT).
- `mode`: choice `whole` (the GPU is handed out undivided) or `mig`. A time-sliced mode is **not** offered: NVIDIA's pages read here do not describe it, and a secondary source (AWS) states that time-slicing has no effect on MIG instances and that sharing one MIG instance uses MPS (Multi-Process Service); whether time-sliced or MPS sharing should be modelled is an open question (Q8).
- `status`: choice `planned`, `active`, `decommissioning`.
- `mig_enabled_observed`: optional boolean, last observed MIG mode. Read-only in the form and REST serializer; written only by the import command.
- `comments`.

**PartitionInstance**: one planned GPU instance.

- `plan`: FK to `GpuPartitionPlan` (CASCADE).
- `profile`: FK to `MigProfile` (PROTECT).
- `start_slot`: optional non-negative integer; required when the GPU model has placement rows (rule 5).
- `tenant`: optional FK to `tenancy.Tenant` (PROTECT).
- `assigned_object_type` (FK to `ContentType`, limited to `virtualization.virtualmachine`, `virtualization.cluster`, `ipam.service`) and `assigned_object_id` (positive big integer), together the generic relation `assigned_object`; both empty while the slice is unallocated.
- `purpose`: text; `status`: choice `planned`, `allocated`, `released`.
- Scheduler names (all optional, all informational, never validated against a scheduler):
  - `mig_uuid`: the identifier the driver reports for the instance (format: open question Q9);
  - `dra_device_name`: the device `name` in the Kubernetes ResourceSlice;
  - `slurm_gres_type`: the Slurm GRES type string, for example `a100_3g.20gb` from the page's example `gres=gpu:a100:1,gpu:a100_3g.20gb:2`.

### Later objects

**GpuNodePolicy**: the Kubernetes MIG strategy of one GPU server.

- `device`: one-to-one FK to `dcim.Device`.
- `strategy`: choice `single`, `mixed`, `none` (no MIG on this node). From the GPU Operator page as summarised in a source read earlier (open question Q2): under `single`, MIG devices are advertised as plain `nvidia.com/gpu`, all MIG devices on the node use the same profile and MIG is enabled on every GPU; under `mixed`, per-profile resources such as `nvidia.com/mig-1g.10gb` are exposed.
- `cluster`: optional FK to `virtualization.Cluster`, the Kubernetes cluster the node belongs to.

**DeviceIdentity**: the bridge, one per physical GPU.

- `module`: one-to-one FK to `dcim.Module`. The serial number is the module's own `serial` field (modules.py:400) and is not copied.
- `gpu_uuid`: text, the driver's GPU UUID (format: open question Q10).
- `pcie_address`: text in `domain:bus:device.function` form (a general convention; no primary source has been checked, open question Q11).
- `driver_version`: text, the last observed driver version.
- `dra_driver`, `dra_pool`: texts naming `spec.driver` and `spec.pool.name` of the ResourceSlice that publishes this GPU.
- `dra_device_name`: the `spec.devices[].name` of the whole-GPU device in that slice.
- `slurm_node_name`: the node name in `slurm.conf`.
- `slurm_gres_name_type`: the `name:type` the node uses for the whole GPU (for example `gpu:a100`).
- `observed_at`: date and time an import last confirmed the mapping; read-only in forms.

The DRA field names above (`spec.driver`, `spec.pool.name`, `spec.pool.generation`, `spec.pool.resourceSliceCount`, `spec.nodeName`, `spec.devices[].name`, `spec.sharedCounters[]`, `spec.devices[].consumesCounters[].counterSet`) were read in the example ResourceSlices of the device-compatibility-groups section of the DRA features page (`apiVersion: resource.k8s.io/v1`); the partitionable-devices section itself links elsewhere for examples. The attributes a vendor driver publishes for a MIG device are the driver's own and are an open question (Q12), which is why the plugin stores only names and no attribute copies.

**TenantGpuQuota**: what a tenant was promised.

- `tenant` (FK), `gpu_model` (FK), `profile` (optional FK; empty means "any profile of the model").
- `intended_count`: positive integer.
- `valid_from`, `valid_until` (optional): dates.
- `contract_reference`: text.
- Computed on the page, not stored: planned and allocated instances for that tenant, model and profile.

## Rules enforced on save

Each rule is raised in the model's `clean()` so the form, REST API and CSV import give the same refusal. A rule that spans several rows (rules 3 to 5) is checked in `PartitionInstance.clean()` against the plan's other instances and again in `GpuPartitionPlan.clean()`.

1. **Placement origin matches the rows.** A `MigGpuModel` with `placement_origin = none` has no `MigPlacement` rows; a `MigPlacement` row cannot be saved for a model whose origin is `none`.
2. **Profile belongs to the plan's GPU model.** `PartitionInstance.profile.gpu_model` equals `plan.gpu_model`.
3. **Counts per profile.** The number of instances of one profile in a plan is at most `profile.max_instances`.
4. **Compute and memory budgets (necessary, not sufficient).** The sum of `compute_slices` of a plan's instances is at most `compute_slices_total`, and the sum of `memory_slices` at most `memory_slices_total`. Both are checked because they are separate columns on the page (1g.10gb on the H100 uses 1/7 of the SMs and 1/8 of the memory). A passing budget check never means the layout is valid.
5. **Placement (the real check).** When the model has placement rows: every instance has a `start_slot`; (`profile`, `start_slot`) exists in `MigPlacement`; and the half-open intervals [`start_slot`, `start_slot` + `slice_count`) of the plan's instances do not overlap. Any hardware constraint beyond the imported table is not judged, and the plan page says "valid against the imported table", never "valid".
6. **One mode per GPU.** A plan with `mode = whole` has no `PartitionInstance` rows, and a plan's GPU model has `mig_supported = true` when `mode = mig`. This is the plugin's own consistency rule.
7. **Plan matches the card.** `plan.module.module_type` is one of `plan.gpu_model.module_types`. When that module type uses the "GPU" profile and its `attribute_data` holds `memory`, the value equals `gpu_model.memory_gb`.
8. **Module is a GPU.** The module of a plan or of a `DeviceIdentity` has a module type whose `profile.name` is `GPU`, or that is linked to a `MigGpuModel`; any other module is refused. A module type belongs to at most one `MigGpuModel`.
9. **Assignment targets.** `assigned_object_type` is one of the three allowed types and the object exists. Tenant agreement when the instance has a tenant: a VM's or cluster's `tenant`, when set, equals it; for a service, the tenant of its parent device or VM, when set, equals it (`ipam.Service` has no tenant of its own; a service whose parent is an FHRP group is not judged).
10. **Allocated means owned and assigned.** Status `allocated` needs `tenant` and `assigned_object`; status `planned` or `released` may have neither.
11. **Reference data is protected.** `MigGpuModel` and `MigProfile` rows used by a plan or instance cannot be deleted (PROTECT). While a profile is used, its `compute_slices`, `memory_slices` and `max_instances` cannot be changed, and its `MigPlacement` rows cannot be edited in the UI or API. The import command may replace placement rows only if every existing plan of that model still passes rule 5; otherwise it changes nothing and lists the failing plans.
12. *(later)* **Driver floor.** For an `active` plan whose module has a `DeviceIdentity.driver_version`, a version below `gpu_model.minimum_driver` is refused. The comparison of NVIDIA version strings (`R525 (>= 525.85.12)`) is taken on the dotted number in brackets.
13. *(later)* **Kubernetes `single` strategy.** For a device whose `GpuNodePolicy.strategy` is `single`, all `mig` plans on the device's modules use one profile name across all their instances, and no plan on the device has `mode = whole`. Both halves restate the Operator page as summarised in a source read earlier (open question Q2).
14. *(later)* **Identity uniqueness.** `gpu_uuid` is unique when set; (`dra_driver`, `dra_pool`, `dra_device_name`) is unique when all three are set; `pcie_address` is unique among the modules of one device. (`slurm_node_name`, `slurm_gres_name_type`) is **not** unique: several GPUs of one node share `gpu:a100`.
15. *(later)* **Quota sanity.** `valid_until`, when set, is not before `valid_from`; two quotas with the same tenant, model and profile (an empty profile counting as its own value) do not overlap in time.

## UI, API and integrations

- **GPU tab on every `dcim.Module` and `dcim.Device`**: shows the plan, the instance layout drawn as a slot strip (slots 0 to `memory_slices_total` − 1) with each instance on its start slot, free slots, budgets, tenants, and "placement not judged" where rule 5 could not run.
- **Next free placement**: a REST action "suggest placement for profile X on plan Y" returning the first start that passes rules 3 to 5, and "list valid layouts" for planning. Both use only the table.
- **Import and export**:
  - profile and placement import from `nvidia-smi mig -lgip` and `-lgipp` text (the `import_mig_placements` command; the same parser behind a REST upload);
  - *(later)* identity import from a JSON file produced by a small collector the operator runs (a DRA ResourceSlice dump and the Slurm `scontrol show node` output). The collector is a separate script, not part of the plugin; the file format is the plugin's own and is documented in the plugin. How identity data will be collected is an open question (Q15).
- **Drift report** *(later)*: compares the observed MIG layout from the collector with the plan and lists differences. It reports; it never writes to Kubernetes or Slurm.
- **REST and GraphQL**: all models, nested brief objects, filters by tenant, GPU model, profile, device, module, status; search index on GPU model name, profile name and the scheduler names.
- **Tenant view** *(later)*: a tab on `tenancy.Tenant` with the instances and quotas, and the difference between promised and planned.
- **Not done**: no writes to Kubernetes, Slurm or the GPU; no copy of live claims; no billing.

## First version and later

**First version:** `MigGpuModel`, `MigProfile`, `MigPlacement` with the import command; `GpuPartitionPlan`, `PartitionInstance` with rules 1 to 11; the GPU tab; the suggest action; REST and GraphQL. Seeded with the H100 80GB, A100 40GB, A30 24GB and B200 180GB profile rows and the A100 40GB placement rows from the guide.

**Later:** `DeviceIdentity` and `GpuNodePolicy` (rules 12 to 14) and the collector format; `TenantGpuQuota` (rule 15) and the tenant view; the drift report; a DRA partitionable-device view (counter sets); further GPU models.

## Remaining data task

Beyond the first version, a small data task captures placement tables from real cards of the other three models.

## Design risks

1. **Overlap with NetBox Labs' NVIDIA integration.** The Labs/NVIDIA post of 13 October 2026 says NVIDIA's configuration manager (NVCM) reads "devices, interfaces, cabling, IPAM, overlays, partitions, domains" from NetBox. The post does not mention MIG or GPU partitions, so "partitions" most likely means fabric (network) partitions, but the post does not define the term (open question Q13). The Labs provider and companion plugin are described as Apache-2.0 and have not been inspected. Before building, the plugin's models must be read to confirm it holds no GPU slice objects. If it later adds some, this plugin should become an importer or extension rather than a rival.
2. **Overlap with `netbox-ai`.** Its README (read 21 December 2026): AGPL-3.0, NetBox 4.6; `GpuDevice` references "a core `dcim` hardware record" (whether a module is not stated) and derives VRAM from a `gpu` module-type profile, by default from an attribute named `vram_gb` (setting `gpu_vram_attribute`) of the optional netbox-inventory plugin's profile; `InferenceDeployment` places a model on a GPU. It says nothing about MIG, partitions or MCP. NetBox core's own "GPU" profile names the attribute `memory`, not `vram_gb` (gpu.json:18). Risks: both plugins may want to own "the GPU of a module"; the AGPL licence means code must not be copied across licences. Proposal: link by `dcim.Module` only, never by importing its classes, and expose each instance's `memory_gb` through the API so `netbox-ai` could read the VRAM of a partition.
3. **Placement table maintenance.** Outside the one A100 40GB sample, a card's driver is the only textual source. The table must be captured per GPU model and driver generation, and new generations need new captures. Whether placements differ for the same GPU model between driver versions is an open question (Q3).
4. **Core profile too narrow.** The core "GPU" profile's `interface` enum lists four PCIe values only (gpu.json:5-13), so an SXM card cannot record its interface there. The plugin does not depend on `interface`; it reads only the profile name and `memory`.
5. **Stability of scheduler vocabularies.** DRA partitionable devices are stable only since v1.38 per the current page, while an older source reported beta in v1.36; a cluster on an older Kubernetes behaves differently. Slurm's GRES type rule is a substring match on a string reported at `debug2` log level, which is fragile. Hence names are stored as free text and never validated against the schedulers.
6. **Stale identity data.** The bridge is only as fresh as the last collector run. `observed_at` is shown, and the drift report is the control; there is no push from the scheduler side.
7. **Undecided points.** Which GPU models are in scope in the first release (Q14), whether the A100 80GB and H200 profile tables should be read before the first version (Q5), whether time-sliced and MPS sharing should be modelled at all (Q8), and how identity data will be collected (Q15) are listed under Open questions.

## Sources

- <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/supported-mig-profiles.html> (read 21 December 2026)
- <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/getting-started-with-mig.html> (read 21 December 2026)
- <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/concepts.html> (not checked again; open question Q1)
- <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/supported-gpus.html> (not checked again; its content has not been checked)
- <https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html> (not checked again; open question Q2)
- <https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/> (read 21 December 2026)
- <https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/> (read 21 December 2026)
- <https://slurm.schedmd.com/gres.html> (read 21 December 2026)
- <https://docs.aws.amazon.com/pcs/latest/userguide/mig-configuration.html> (secondary source; open question Q8)
- <https://netboxlabs.com/blog/nvidia-netbox-labs-ai-data-center-partnership> (not checked again; open question Q13)
- The `netbox-ai` project README on GitHub (read 21 December 2026)
- NetBox 4.7.6 source: `dcim/migrations/initial_data/module_type_profiles/gpu.json`, `dcim/migrations/0206_load_module_type_profiles.py`, `dcim/models/modules.py`, `dcim/choices.py`, `ipam/models/services.py`, `netbox/models/__init__.py`

## Open questions

Q1. The NVIDIA MIG *Concepts* page has not been checked again since its placement rules and the quoted sentence on the position of GPU instances were taken from it. Checking again it would confirm the wording and any figures that rule 5 and the placement-table design rest on.

Q2. The NVIDIA GPU Operator MIG page of the current release has not been read. It would settle whether the `single` and `mixed` strategies behave as `GpuNodePolicy.strategy` and rule 13 state (same profile on all MIG devices of a node and MIG on every GPU under `single`; per-profile resources under `mixed`).

Q3. The NVML placement API and NVIDIA's driver release notes have not been read. Do the placements printed by `nvidia-smi mig -lgipp` for one GPU model differ between driver versions? The answer decides whether placement rows must carry a driver version and how often tables must be captured again.

Q4. Are NVML profile IDs (`nvml_profile_id`; 19, 20, 15, 14, 9, 5, 0 in the A100 40GB sample) stable across GPU models and driver versions? A capture from several models and drivers, or NVIDIA documentation, would settle whether the field can be more than informational.

Q5. The profile tables of the A100 80GB, H200, GB200, B300, H20 and the other supported GPUs on NVIDIA's pages have not been read, and it has not been checked that the H100 80GB and A100 80GB share profile names. Should the A100 80GB and H200 tables be read before the first version is built, and which of the remaining models go into the seed data?

Q6. Which driver version produced the A100 40GB `nvidia-smi mig -lgipp` sample on the getting-started page? The page does not state it; the `reference_source` of the seeded placement rows would record it once known.

Q7. Does `slice_count` equal the numerator of the memory fraction (`memory_slices`) on GPU models other than the A100 40GB? A `-lgipp` capture on a real card of each model in scope would settle it; the plugin stores both values in either case.

Q8. Should time-sliced and MPS sharing be modelled at all? NVIDIA's pages read here do not describe time-slicing; the statement that time-slicing has no effect on MIG instances and that sharing one MIG instance uses MPS comes from a secondary source (AWS) and has not been checked against NVIDIA's documentation.

Q9. What is the format of the MIG instance UUID the driver reports (`mig_uuid`)? Output from a real card, or NVIDIA documentation, would settle whether the field needs a format check.

Q10. What is the format of the driver's GPU UUID (`gpu_uuid`)? The same kind of source as Q9 would settle whether a format check is possible.

Q11. Which primary source defines the `domain:bus:device.function` format of `pcie_address`? It is a general convention that has not been checked against a specification.

Q12. Which attributes does a vendor driver publish in a Kubernetes ResourceSlice for a MIG device? They are the driver's own and have not been read; the plugin stores only names and no copies of attributes until this is known.

Q13. What do "partitions" mean in the NetBox Labs/NVIDIA post of 13 October 2026, and which models does the NetBox Labs/NVIDIA plugin hold? Reading the plugin's models settles whether it holds GPU slice objects, in which case this plugin should become an importer or extension of it.

Q14. Which GPU models are in scope for the first release? The seed data covers the H100 80GB, A100 40GB, A30 24GB and B200 180GB; the choice decides which placement tables must be captured from real cards.

Q15. How will identity data (scheduler names, GPU UUIDs, driver versions) be collected? The collector script and its file format depend on the answer.
