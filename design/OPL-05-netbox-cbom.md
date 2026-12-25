# OPL-05. Cryptographic inventory for post-quantum readiness (`netbox-cbom`)

- **Package:** `netbox-cbom`
- **Status:** Proposal; nothing is built.
- **NetBox:** 4.7.6.

## Problem

Before moving to post-quantum cryptography, an organisation must know where quantum-vulnerable cryptography is in use: which device or service speaks which protocol, with which key exchange, signature and certificate. Public TLS certificate lifetimes are shrinking to 47 days, so certificate data goes stale fast. The plugin keeps this inventory on NetBox's own devices, virtual machines, addresses and services, checks it, exchanges it as a CycloneDX cryptography bill of materials (CBOM), and shows what is ready and what still has to be migrated.

## Standards

- **CycloneDX** 1.6 and 1.7, JSON format. Version 1.7 is ECMA-424 2nd edition, December 2025. The plugin imports 1.6 and 1.7 and exports 1.7.
- **NIST** FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA).
- **NIST IR 8547**, final, October 2026. Tables 2 and 4 list ECDSA, EdDSA and RSA signatures, and finite-field DH, elliptic-curve DH and RSA key establishment, as "Deprecated after 2030" and "Disallowed after 2035", for every approved key size. Earlier dates apply to some United States federal systems.
- **EU roadmap:** "A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography", part 1, version 1.1 of 11 June 2025. Section 4.1 sets three dates for the Member States:
  - 31 December 2026: the first steps are implemented, national roadmaps exist, and planning and pilots for high- and medium-risk use cases have started. Supporting cryptographic asset management, with inventories, is one of the first steps (section 6.2, which recommends a standard format such as CBOM).
  - 31 December 2030: high-risk use cases have completed the transition.
  - 31 December 2035: medium-risk use cases have completed it, and low-risk use cases as much as feasible.
- **TLS:** RFC 9846 (TLS 1.3, July 2026, which obsoletes RFC 8446), RFC 10024 (hybrid groups, August 2026) and the IANA TLS Supported Groups registry.
- **Certificates:** CA/Browser Forum Baseline Requirements for TLS server certificates, version 2.3.2.

## Data model

The plugin has seven models. Eight link tables, which have no pages of their own and are not counted, are described at the end of this section. The seven models extend `PrimaryModel`, so each also has `description`, `comments`, `owner` and tags. A field is optional and empty by default unless stated otherwise. No private key, secret or other key value is ever stored.

### Reference tables

**CryptoAlgorithm**: an algorithm with one parameter set, a TLS group, or a signature scheme.

- `name`: string, required, unique without regard to case, for example `ML-KEM-768`.
- `aliases`: list of strings, other names under which documents and scanners report it.
- `oid`: string, dotted form. Not unique.
- `parameter_set`: string, CycloneDX `parameterSetIdentifier`, for example `768`.
- `primitive`: required, default `unknown`. The CycloneDX 1.7 values: `drbg`, `mac`, `block-cipher`, `stream-cipher`, `signature`, `hash`, `pke`, `xof`, `kdf`, `key-agree`, `kem`, `ae`, `combiner`, `key-wrap`, `other`, `unknown`. All but `key-wrap` also exist in 1.6.
- `crypto_functions`: set of the CycloneDX values `generate`, `keygen`, `encrypt`, `decrypt`, `digest`, `tag`, `keyderive`, `sign`, `verify`, `encapsulate`, `decapsulate`, `other`, `unknown`.
- `nist_quantum_security_level`: integer 0–6, CycloneDX `nistQuantumSecurityLevel`. 0 means that no NIST category is met; empty means not known.
- `tls_group`: integer 0–65535, unique when set, the code point in the IANA TLS Supported Groups registry.
- `components`: many-to-many to `CryptoAlgorithm`, not symmetrical, the parts of a hybrid.
- `standard_reference`: string.
- `quantum_status`: computed, **not a CycloneDX field**:

  | Primitive | Condition | Status |
  | --- | --- | --- |
  | `signature`, `pke`, `key-agree`, `kem` | level 1–6 | resistant |
  | | level 0 | vulnerable |
  | | level empty | unknown |
  | `combiner` | every component resistant | resistant |
  | | at least one component resistant, but not all | hybrid |
  | | every component vulnerable | vulnerable |
  | | anything else, including no components | unknown |
  | `other`, `unknown` | any | unknown |
  | all others (symmetric algorithms and hashes) | any | not judged |

  Symmetric algorithms and hashes are not judged. NIST IR 8547 §4.1.3 calls them significantly less vulnerable and believes those with at least 128 bits of classical security to meet category 1. Those at the 112-bit level will be disallowed in 2030, which this plugin does not track.

**CipherSuite**: its own object, as in CycloneDX.

- `name`: string, required, unique without regard to case; the IANA name for TLS.
- `tls_code_point`: integer 0–65535, unique when set. Exported as the two CycloneDX `identifiers`, for example `0x13` and `0x01`.
- `algorithms`: many-to-many to `CryptoAlgorithm`.

**MigrationMilestone**: a date from a plan the organisation follows. The table is editable.

- `name`: string, required, unique.
- `risk_level`: `high`, `medium` or `low`; empty for a date that applies to every risk level.
- `due_date`: date, required.
- `standard_reference`: string.

**Reference rows.** An action "Load reference rows" adds the rows below when no row has the same name, alias, `tls_group` or `tls_code_point`. It never changes an existing row, and reports what it added and skipped. The user needs the add permission for the three models. Loaded rows can be edited like any other.

| Rows | Primitive | Level | Source |
| --- | --- | --- | --- |
| ML-KEM-512, ML-KEM-768, ML-KEM-1024 | `kem` | 1, 3, 5 | FIPS 203 §8; TLS groups 512–514 from the IANA registry |
| ML-DSA-44, ML-DSA-65, ML-DSA-87 | `signature` | 2, 3, 5 | FIPS 204 §4 |
| SLH-DSA-SHA2- and SLH-DSA-SHAKE-, each with 128s, 128f, 192s, 192f, 256s and 256f | `signature` | 1, 1, 3, 3, 5, 5 | FIPS 205, Table 2 |
| secp256r1 (23), secp384r1 (24), secp521r1 (25), x25519 (29), x448 (30), ffdhe2048, ffdhe3072, ffdhe4096, ffdhe6144 and ffdhe8192 (256–260) | `key-agree` | 0 | RFC 9846 §4.3.7 |
| SecP256r1MLKEM768 (4587), X25519MLKEM768 (4588), SecP384r1MLKEM1024 (4589), each with its two components | `combiner` | empty | RFC 10024 §7 |
| the 14 signature schemes of RFC 9846 §4.3.3 and its two legacy schemes `rsa_pkcs1_sha1` and `ecdsa_sha1` | `signature` | 0 | RFC 9846 §4.3.3 |
| ECDSA with SHA-256, with SHA-384 and with SHA-512; RSASSA-PSS (certificate signatures) | `signature` | 0 | RFC 5758, RFC 8017 |
| RSA key transport | `pke` | 0 | NIST IR 8547, Table 4 |
| DH in a cipher suite, ECDH in a cipher suite | `key-agree` | 0 | NIST IR 8547, Table 4 |
| AES-128-GCM, AES-256-GCM, AES-128-CCM, AES-128-CCM-8, ChaCha20-Poly1305 | `ae` | empty | RFC 9846 §B.4 |
| SHA-256, SHA-384 | `hash` | empty | RFC 9846 §B.4 |

The aliases of these rows include the names used by the two scanners, for example `prime256v1` for secp256r1, `MLKEM768` for ML-KEM-768, and `RSA+SHA256` and `SHA256 with RSA` for `rsa_pkcs1_sha256`. These rows carry their OIDs:

- the `rsa_pkcs1` rows and RSASSA-PSS from RFC 8017;
- the ECDSA certificate rows from RFC 5758, and `ecdsa_sha1` from RFC 3279 (1.2.840.10045.4.1);
- `ed25519` and `ed448` from RFC 8410 (1.3.101.112 and 1.3.101.113);
- ML-DSA-44, -65 and -87 from RFC 9881 (2.16.840.1.101.3.4.3.17 to .19);
- the SLH-DSA rows from RFC 9909 (2.16.840.1.101.3.4.3.20 to .31, first the SHA2 and then the SHAKE rows, each in the order of the table above).

The action also adds the five TLS 1.3 cipher suites of RFC 9846 §B.4 (0x1301 to 0x1305) with their algorithms, and five milestones:

| Milestone | Risk level | Due date |
| --- | --- | --- |
| EU roadmap, high-risk use cases | high | 2030-12-31 |
| EU roadmap, medium-risk use cases | medium | 2035-12-31 |
| EU roadmap, low-risk use cases (as much as feasible) | low | 2035-12-31 |
| NIST IR 8547, deprecated after 2030 | empty | 2030-12-31 |
| NIST IR 8547, disallowed after 2035 | empty | 2035-12-31 |

Whether one of these plans applies is the operator's decision. SSH, IKE and IPsec algorithms are not in the reference rows; they are entered by hand or arrive with a CBOM.

### Inventory

**CertificateRecord**: the plugin's own light record of a certificate.

- `subject`: string, required.
- `issuer`, `serial_number`: strings. On save, a serial number that is hexadecimal once colons, spaces and a leading `0x` are taken out is stored that way, in lower case and without leading zeros. Any other is stored as written.
- `fingerprint_sha256`: 64 lower-case hexadecimal digits, unique when set. Colons and capitals are normalised on save.
- `valid_from`, `valid_to`: date and time.
- `signature_algorithm`: FK to `CryptoAlgorithm`, protected (see "Deletion").
- `public_key_type`: string, for example `RSA` or `EC secp256r1`. Informative, not checked.
- `key_size`: integer, bits.
- `publicly_trusted`: yes, no or empty (not known).
- Issuer and serial number together are unique when both are set.

There is no foreign key to `netbox-ssl`, because a database relation to an optional plugin would break when that plugin is absent or removed. The link is computed: when `netbox-ssl` is installed and one of its `Certificate` rows has the same SHA-256 fingerprint (compared without colons and case), the record's page links to it for users who may view it. Without `netbox-ssl` nothing is missing but the link.

**ProtocolEndpoint**: one protocol in one version on one object and port. A server that offers TLS 1.2 and TLS 1.3 has two endpoints.

- `assigned_object`: required generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `ipam.IPAddress` or `ipam.Service`.
- `port`: integer 1–65535; empty for a protocol without one.
- `protocol`: required, the CycloneDX 1.7 values `tls`, `ssh`, `ipsec`, `ike`, `sstp`, `wpa`, `dtls`, `quic`, `eap-aka`, `eap-aka-prime`, `prins`, `5g-aka`, `other`, `unknown`. The first six and the last two also exist in 1.6.
- `protocol_detail`: string, the name of a protocol outside the list, such as MACsec, DNSSEC or SNMPv3.
- `version`: string. For `tls` it is `SSLv2`, `SSLv3`, `1.0`, `1.1`, `1.2`, `1.3` or empty (not known); for other protocols it is free text.
- `key_exchange_groups`: many-to-many to `CryptoAlgorithm`, the groups or methods offered.
- `signature_algorithms`: many-to-many to `CryptoAlgorithm`.
- `cipher_suites`: many-to-many to `CipherSuite`.
- `certificates`: many-to-many to `CertificateRecord`. A server may present more than one.
- `observed_on`: date and time of the observation.
- `source`: required, `manual` (default), `cbom`, `testssl` or `sslyze`.
- Object, port, protocol, protocol detail and version together are unique; empty values count as equal.
- `host`: computed, the device or virtual machine behind the object: the object itself, the parent of a service, or the parent of the interface an address is assigned to. It is empty for a service on an FHRP group and for an address without such an interface. Site, tenant and platform in the views are those of the host.
- `readiness` and `signature_readiness`: computed, see below.

**PlatformCryptoSupport**: what a software release can do, as stated by its vendor.

- `platform`: FK to `dcim.Platform`, required.
- `software_version`: string; empty means every version. NetBox does not record the software version of a device, so the version is not compared with devices.
- `protocol`, `protocol_detail`, `protocol_version`: as `protocol`, `protocol_detail` and `version` of an endpoint.
- `key_exchange_groups`, `signature_algorithms`: many-to-many to `CryptoAlgorithm`.
- `vendor_reference`: URL.
- Platform, software version, protocol, protocol detail and protocol version together are unique; empty values count as equal.
- `pqc_ready`: computed from `key_exchange_groups`. Yes when at least one is acceptable; no when there are some and every one is unacceptable; otherwise unknown.

**MigrationItem**: the work to move one endpoint.

- `endpoint`: FK to `ProtocolEndpoint`, required.
- `subject`: required, `key-exchange` (default) or `signature`. An endpoint has at most one item per subject.
- `risk_level`: required, `high`, `medium` or `low`, the quantum risk categories of the EU roadmap. The operator sets it.
- `status`: required, `planned` (default), `in-progress`, `completed` or `cancelled`.
- `target_algorithms`: many-to-many to `CryptoAlgorithm`.
- `milestone`: FK to `MigrationMilestone`.
- `due_date`: date, a date of the item's own.
- `effective_due_date`: computed: `due_date`, else the date of the milestone, else empty. A changed milestone therefore moves its items.
- `responsible_tenant`: FK to `tenancy.Tenant`; `responsible_contact`: FK to `tenancy.Contact`.

### Link models

Eight many-to-many fields use a link model of their own, so that the database relation can refuse the deletion of an algorithm or cipher suite in use. Each has exactly two required foreign keys. The first, to the record that holds the field, deletes the link with that record (`CASCADE`). The second, to the algorithm or cipher suite, refuses its deletion (`PROTECT`). Each pair is unique. The link models have no pages or API of their own; they are written through the field.

| Link model | Field | First key | Second key |
| --- | --- | --- | --- |
| **AlgorithmComponent** | `CryptoAlgorithm.components` | `combiner`: `CryptoAlgorithm` | `component`: `CryptoAlgorithm` |
| **CipherSuiteAlgorithm** | `CipherSuite.algorithms` | `cipher_suite`: `CipherSuite` | `algorithm`: `CryptoAlgorithm` |
| **EndpointKeyExchange** | `ProtocolEndpoint.key_exchange_groups` | `endpoint`: `ProtocolEndpoint` | `algorithm`: `CryptoAlgorithm` |
| **EndpointSignature** | `ProtocolEndpoint.signature_algorithms` | `endpoint`: `ProtocolEndpoint` | `algorithm`: `CryptoAlgorithm` |
| **EndpointCipherSuite** | `ProtocolEndpoint.cipher_suites` | `endpoint`: `ProtocolEndpoint` | `cipher_suite`: `CipherSuite` |
| **PlatformKeyExchange** | `PlatformCryptoSupport.key_exchange_groups` | `platform_support`: `PlatformCryptoSupport` | `algorithm`: `CryptoAlgorithm` |
| **PlatformSignature** | `PlatformCryptoSupport.signature_algorithms` | `platform_support`: `PlatformCryptoSupport` | `algorithm`: `CryptoAlgorithm` |
| **MigrationTarget** | `MigrationItem.target_algorithms` | `item`: `MigrationItem` | `algorithm`: `CryptoAlgorithm` |

`ProtocolEndpoint.certificates` is a plain many-to-many field without a link model.

### Readiness

The plugin setting `hybrid_counts_as_pqc` (boolean, default true) says whether a hybrid group such as X25519MLKEM768 satisfies readiness. The standards do not decide this for the operator. An algorithm is **acceptable** when its quantum status is resistant, or hybrid with the setting on. It is **unacceptable** when the status is vulnerable, or hybrid with the setting off. An unknown one is neither.

The *key-exchange set* of an endpoint is its `key_exchange_groups` plus the `pke`, `key-agree`, `kem` and `combiner` algorithms of its cipher suites, except a combiner of signatures. An endpoint that offers a cipher suite with RSA key transport is therefore not ready. The *signature set* is its `signature_algorithms`. Certificates are shown with their own status and do not enter the set.

| Set | `readiness`, `signature_readiness` |
| --- | --- |
| not empty, all acceptable | ready |
| some acceptable, the rest not | partial |
| none acceptable, at least one unacceptable | not ready |
| empty, or all unknown | unknown |

With the setting on, an endpoint that offers X25519MLKEM768 with x25519 as a fallback is `partial`, because a client may still negotiate the vulnerable group. All of these values are computed when they are read and are never stored, so a changed level or setting takes effect at once.

## Rules enforced on save

The rules sit in each model's `clean()`. NetBox 4.7.6 places the submitted many-to-many values on the instance as `_m2m_values` before it calls `clean()`, in model forms, bulk edit and REST serializers. The entries are objects or primary keys, depending on the way in. A rule on a many-to-many field reads the submitted value and, when the field was not submitted, the stored one. The importers do the same.

**Reference tables**

1. No name or alias of an algorithm equals a name or alias of another one, without regard to case.
2. Only a `combiner` has components. A component is not a combiner. The components are either all of the primitives `pke`, `key-agree` and `kem`, or all `signature`.
3. A change to an algorithm's primitive, components or `tls_group` is refused when an existing endpoint, platform record, migration item, certificate or hybrid that uses it would then break rule 2, 4, 6 or 7, or put an item's target outside the primitives of rule 8. The same holds for the name and code point of a cipher suite and rules 6 and 7.

**Endpoints and platforms**

4. Each algorithm field takes only the primitives it expects. `key_exchange_groups` takes `pke`, `key-agree`, `kem` and `combiner`; `signature_algorithms` and a certificate's `signature_algorithm` take `signature` and `combiner`. A combiner whose components belong to the other kind is refused. An algorithm with the primitive `unknown` is refused too; its primitive is set first.
5. `protocol_detail` is required when the protocol is `other` and empty otherwise. The assigned object must exist and be of a listed type.
6. For protocol `tls` with version `1.3`, on endpoints and platform records:
   - Every key-exchange group has a `tls_group`. TLS 1.3 negotiates its asymmetric key exchange over named groups, and RFC 9846 §1.3 states: "Static RSA and Diffie-Hellman cipher suites have been removed".
   - The `tls_group` is not 1–22, 26–28, 65281 or 65282. RFC 9846 §B.3.1.4 marks these as reserved, and TLS 1.3 implementations must not offer or negotiate them.
   - On an endpoint, no cipher suite has `_WITH_` in its name. TLS 1.2 suites cannot be used with TLS 1.3 (RFC 9846 §B.4).

   Any other group is accepted, because new groups are registered with IANA and not in the RFC.
7. For protocol `tls` with version `SSLv2` to `1.2`, a key-exchange group with the primitive `kem` or `combiner` is refused, because these groups are defined for TLS 1.3, and so are the cipher suites 0x1301 to 0x1305 on an endpoint. With an empty version neither rule 6 nor rule 7 applies.

**Migration**

8. The targets of an item have the primitives of its subject as in rule 4, and none of them is vulnerable. A milestone with a risk level has the risk level of the item. The risk level of a milestone cannot be changed while items with another level use it.
9. An item can be set to `completed` only when the endpoint's readiness for that subject is `ready`.

The check of the targets in rule 8 runs when the targets or the subject change, and rule 9 runs when the status, the endpoint or the subject changes. An item that is overtaken by a later change elsewhere can therefore still be edited; it carries a warning instead.

These conditions are shown as warnings and are never refused:

- **A completed item whose endpoint is no longer ready**, after a new observation, an edited level or a changed setting. A refusal would keep the observation out of the inventory.
- **An item whose target has become vulnerable** after an edit of its level or components.
- **A late item:** the effective due date has passed and the item is neither completed nor cancelled.
- **A publicly trusted certificate that is valid for too long.** The maximum depends on the issue date, for which `valid_from` stands in (Baseline Requirements §6.3.2). The reuse period for domain validation (§4.2.1) is shown beside it.

  | Issued from | Maximum validity | Domain validation reuse |
  | --- | --- | --- |
  | before 2026-03-15 | 398 days | 398 days |
  | 2026-03-15 | 200 days | 200 days |
  | 2027-03-15 | 100 days | 100 days |
  | 2029-03-15 | 47 days | 10 days |

  The period runs from `valid_from` to `valid_to` inclusive, a day is 86,400 seconds, and any remainder counts as a day. An excess of up to one minute is ignored, because one scanner writes times to the minute only. The check needs both dates and `publicly_trusted` set to yes. The table is the plugin setting `public_certificate_limits`.

**Deletion**

- An algorithm or cipher suite that another record uses cannot be deleted. The link models and `CertificateRecord.signature_algorithm` hold it with `PROTECT`, which Django checks before it sends any deletion signal. A `pre_delete` receiver would come too late, because NetBox's own receiver has by then removed the object from the many-to-many fields. A hybrid is deleted before its components.
- A milestone, tenant or contact cannot be deleted while an item uses it (`PROTECT`).
- A deleted certificate record disappears from its endpoints.
- Endpoints are deleted with their assigned object, by a `pre_delete` receiver on the four core models, and migration items with their endpoint (`CASCADE`). Platform records are deleted with their platform (`CASCADE`).

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST and GraphQL. The endpoint list can be filtered by readiness, host, site, tenant and platform.
- **Readiness overview:** a page with the number of endpoints per readiness value, grouped by protocol, key-exchange algorithm, site, tenant or platform as chosen, with a choice of key exchange or signature. Endpoints without the chosen attribute are counted in a row "none". An endpoint with several algorithms is counted under each. Only objects the user may view are counted.
- **"Crypto" tab** on devices and virtual machines: every endpoint whose `host` is that object, with its certificates, readiness, warnings and migration items.
- **Platform matrix:** one row per platform and software version, one column per protocol and version, with `pqc_ready` in each cell.

### Imports

Three imports exist, each as a form and as a REST action on endpoints (`import-cbom`, `import-testssl`, `import-sslyze`). Common to all:

- **Input:** one JSON file of at most `import_max_size_mb` (default 10), and optionally the assigned object. The user needs add and change permission for algorithms, cipher suites, certificates and endpoints.
- **Matching:** an algorithm is matched by TLS group, then name or alias, then OID when exactly one row has it. A cipher suite is matched by code point, then name. A certificate is matched by fingerprint, then issuer and serial number, then subject, issuer and both dates. Existing reference and certificate rows are not overwritten; only their empty fields are filled, and a primitive `unknown` counts as empty. Between different sources only the fingerprint matches reliably, because each writes issuer and subject in its own form; a certificate that arrives without one may be recorded twice.
- **Unknown names:** an algorithm or cipher suite that is not in the database but is a reference row is created from that row, with its components. Any other algorithm is created as follows:
  - The primitive is the one the document gives. Failing that, a name in a signature position becomes `signature`, one in a key-exchange position `key-agree`, and a group that a scanner lists as post-quantum `combiner` without components.
  - The level is the one a CBOM states. A group that a scanner lists as an elliptic-curve or finite-field group gets level 0. Otherwise the level is empty and the quantum status unknown until someone sets it.
  - `tls_group` comes from a table of names and code points of the IANA registry that ships with the plugin. A name that is not in the table has none, so rule 6 keeps it off a TLS 1.3 endpoint and it is listed.
- **Cipher suites without algorithms:** when a document names no algorithms for a suite and the stored suite has none, its key-exchange algorithm is taken from the start of its name. `TLS_RSA_` gives RSA key transport, `TLS_DH_` and `TLS_DHE_` give "DH in a cipher suite", and `TLS_ECDH_` and `TLS_ECDHE_` give "ECDH in a cipher suite". Any other suite gets no algorithm and is listed.
- **Endpoints:** an endpoint with the same identity is updated. Each set the file contains replaces the stored set; a set the file does not contain is left alone. When the stored `observed_on` is later than that of the file, the endpoint is skipped.
- **Nothing is deleted.** A stored version that the scan reports as not offered is listed in the result.
- **Refusal:** a reference that would break a rule is left out and listed. A file of the wrong format, or any other error, refuses the whole import; all changes are made in one transaction.
- **Output:** lists of created, updated and skipped records and of the parts that were not used, with the reason.

**CBOM import.** The file must have `bomFormat` `CycloneDX` and `specVersion` 1.6 or 1.7, and must be valid against the published JSON schema of that version. The schemas ship with the plugin and nothing is fetched. The XML format is not read.

- `algorithm` assets become algorithms: `name`, `primitive`, `parameterSetIdentifier`, `cryptoFunctions`, `nistQuantumSecurityLevel` and `oid`. The dependencies of a `combiner` on other algorithm assets become its components.
- `certificate` assets become certificate records: subject, issuer, dates, `serialNumber` (1.7), and the signature algorithm from `signatureAlgorithmRef` or `relatedCryptographicAssets`. An asset without a subject takes the component name. The 1.7 `fingerprint` is not used, because the schema defines it as a hash without the signature, which is not the usual SHA-256 fingerprint.
- `protocol` assets become endpoints on the assigned object. All of them go to that one object, so a document that covers several hosts is split first. Without an assigned object they are listed and not imported. The port comes from the property `netbox-cbom:port`, else from an optional `port` input. The observation time is the property `netbox-cbom:observed-on`, else `metadata.timestamp`, else the time of the import. Two assets with the same identity are merged.
- Each entry of a protocol's `cipherSuites` is matched to a cipher suite or creates one, and fills the endpoint's `cipher_suites`. The name comes from `name`, the code point from `identifiers` when they are two one-byte values, and the algorithms from the references in `algorithms`. An entry without a name that matches no suite is listed.
- An endpoint's groups and signature algorithms come from `cryptoRefArray`, `relatedCryptographicAssets`, `ikev2TransformTypes.ke` and `.auth`, and from the 1.7 fields `tlsGroups` and `tlsSignatureSchemes` of its cipher suites. For the two IKE fields both forms are read: the plain references of 1.6 and the 1.7 objects with an `algorithm` reference. They are sorted into key exchange and signature by primitive; others are listed as not used. References to certificate assets fill `certificates`.
- A `tls` version written as `TLSv1.3` or `TLS 1.3` is read as `1.3`; an unrecognised one is left empty and listed. Protocol `other` takes its detail from the property `netbox-cbom:protocol-detail`, else from the component name.
- `related-crypto-material` assets are not imported, and their `value` is neither stored nor shown. All other fields of the document are ignored.

**Scanner imports.** Both create one endpoint per offered TLS version. Without an assigned object, the endpoint goes to the one `ipam.IPAddress` with the scanned host address; when there is none or more than one, that server is skipped and listed. The port is the scanned one. Several ports of one address give several endpoints. With an assigned object, a file with more than one scanned address is refused. Square brackets around an IPv6 address are taken off.

*testssl.sh* 3.2, flat JSON (`--jsonfile`), an array of findings with `id`, `ip` (written as name/address), `port`, `severity` and `finding`. The structured `--jsonfile-pretty` format is refused. The flat file has no scan time, so `observed_on` is a required input.

| Finding `id` | Used for |
| --- | --- |
| `SSLv2`, `SSLv3`, `TLS1`, `TLS1_1`, `TLS1_2`, `TLS1_3` | the version is offered when the finding begins with "offered" or "supported", or for `SSLv2` with "vulnerable with". A `TLS1_3` finding that names drafts only, without "final", does not count |
| `cipher-tls1_2_xc02f` and the like | cipher suites by code point, with the name beginning with `TLS_` from the finding, else the OpenSSL name; the suites of SSLv2 are matched by name only. The default run writes these findings, and so do `--server-preference` and `--cipher-per-proto`. A finding that ends in "not a/v" is ignored. Without any of these findings the suites are left alone and the result says so |
| `FS_KEMs` | groups of the TLS 1.3 endpoint; the text "No KEMs offered" means none |
| `FS_ECDHE_curves`, `DH_groups` | groups of the TLS 1.2 and TLS 1.3 endpoints, because the scanner does not report them per version. Only names of known groups are used |
| `FS_TLS12_sig_algs`, `FS_TLS13_sig_algs` | signature algorithms of the endpoint of that version |
| `cert_commonName`, `cert_caIssuers`, `cert_serialNumber`, `cert_fingerprintSHA256`, `cert_notBefore`, `cert_notAfter`, `cert_signatureAlgorithm` | certificate; with several certificates each `id` ends in ` <hostCert#n>`. Times are UTC |

*SSLyze* 7.0, the JSON output described by the project's published schema. Each entry of `server_scan_results` with `scan_status` `COMPLETED` is read, and in it each command with status `COMPLETED`:

| Field | Used for |
| --- | --- |
| `server_location` | `ip_address` and `port`; an entry without an address needs an assigned object |
| `ssl_2_0_cipher_suites` to `tls_1_3_cipher_suites` | the version is offered when `is_tls_version_supported` is true; suites from `accepted_cipher_suites`, by name |
| `supported_groups` | `supported_post_quantum_groups` for TLS 1.3; the elliptic-curve and finite-field groups for TLS 1.2 and TLS 1.3, as above |
| `certificate_info` | the first certificate of each `received_certificate_chain`: subject, issuer, serial number, dates, `fingerprint_sha256` (Base64, converted), signature algorithm by OID, key type and size. An OID that no row has creates an algorithm named by the dotted OID |
| `date_scans_completed` | `observed_on` |

SSLyze does not report signature algorithms per server, so that set is left alone.

**Copy from `netbox-ssl`.** An action on the certificate list, offered only when that plugin is installed. Input: the chosen certificates of that plugin, which the user must be allowed to view. It copies common name, issuer, serial number, fingerprint, dates, key algorithm and key size into certificate records, with the matching and the output of the imports. Nothing is written to `netbox-ssl`. That plugin does not store the signature algorithm as a field, so it stays empty.

### CBOM export

A button on the endpoint list and on the Crypto tab, and a REST action `export-cbom` that takes the filters of the endpoint list. The output is one CycloneDX 1.7 JSON document. It contains the endpoints the user may view and what they refer to:

- Each algorithm, certificate and endpoint is a component of type `cryptographic-asset` with a `bom-ref` made of model and primary key. A protocol asset carries `type`, `version`, `cipherSuites` with their algorithms, and `relatedCryptographicAssets` for its groups, signature algorithms and certificates. Its name is made of protocol, version, object and port.
- An algorithm asset carries the fields the import reads. A certificate asset has the subject as its name and carries `subjectName`, `issuerName`, `serialNumber`, `notValidBefore`, `notValidAfter`, and its signature algorithm in `relatedCryptographicAssets`. The fields that 1.7 marks as deprecated are not written.
- A `combiner` depends on its components through `dependencies`.
- Each host is a component, of type `device` for a device and `platform` for a virtual machine, that depends on its endpoints. An endpoint without a host has no such parent.
- Port, protocol detail and observation time are written as the properties `netbox-cbom:port`, `netbox-cbom:protocol-detail` and `netbox-cbom:observed-on`.
- Quantum status, readiness, platform records and migration items have no CycloneDX field and are not exported. The certificate fingerprint is left out for the reason given under the import.

The document is validated against the shipped schema before it is returned. An export without endpoints is refused.

## Design risks

- **Demand.** The plugin competes with a free NetBox Labs Custom Objects recipe and with `netbox-ssl`. It adds a fixed schema with checks, CBOM import and export, and a readiness view per platform. Whether users want this over the free alternatives has not been confirmed.
- **CycloneDX 1.7 support varies.** The CycloneDX projects' own Python library, Java library and command-line tool state support for 1.7. Other tools may read 1.6 only, and the plugin does not write 1.6.
- **Policy, not standard.** Whether a hybrid group counts as post-quantum is the organisation's setting. NIST IR 8547 §3.2 leaves the use of hybrids to the application.
- **No computed priority.** The EU roadmap bases risk on the weakness of the cryptography, the impact and the effort of migration. NetBox does not hold the last two, so the operator sets the risk level.
- **Scanner formats can change.** The testssl.sh converter depends on finding texts of version 3.2 that are not a formal interface. A finding that is not recognised is listed, not guessed.
- **One service, two records.** An endpoint recorded on a device and again on its IP address counts twice in the overview. The Crypto tab shows both.
- **No SSH converter.** The plugin `netbox-ssh-fingerprint` records the SSH host keys of devices and virtual machines, and the key-exchange methods a host offered at its latest scan. An import from it is left out to keep the design to TLS scanners and CBOM. SSH endpoints are entered by hand, by CSV or by CBOM.
- **Shared export code.** OPL-09 (`netbox-mlbom`) also writes CycloneDX. Each plugin carries its own code, so that neither depends on the other.

## Sources

Read on 21 December 2026:

- CycloneDX 1.6 and 1.7 schema files; ECMA-424 2nd edition (Dec 2025).
- NIST FIPS 203, FIPS 204 and FIPS 205 pages.
- IANA TLS Supported Groups registry; RFC 9846; RFC 10024.
- CA/Browser Forum Baseline Requirements as changed by ballot SC-081.

Read on 25 December 2026:

- NIST FIPS 203 (§8), FIPS 204 (§4) and FIPS 205 (Table 2): parameter sets and security categories.
- NIST IR 8547, final, October 2026: §3.2 and §4.1.
- EU coordinated post-quantum roadmap, part 1, version 1.1: sections 4 to 6.
- RFC 9846 (§1.3, §4.3.3, §4.3.7, §B.3.1.4, §B.4 and §F.10); RFC 10024; the object identifiers in RFC 3279, RFC 5758, RFC 8017, RFC 8410, RFC 9881 and RFC 9909.
- IANA TLS Supported Groups registry.
- CycloneDX 1.6 and 1.7 JSON schemas, cryptographic assets; change log or README of the CycloneDX Python library, Java library and command-line tool.
- CA/Browser Forum Baseline Requirements 2.3.2 (§4.2.1 and §6.3.2).
- testssl.sh 3.2 manual and source (version 3.2.5); SSLyze 7.0 JSON output schema and certificate output source.
- Ecma International's page on ECMA-424.
- `netbox-ssl` 1.4.0: certificate model.
- `netbox-ssh-fingerprint`: README and models.
- NetBox Labs, "Building a cryptographic inventory in NetBox" (the parts on SSH and on Custom Objects).
- NetBox 4.7.6 source: model forms, serializers, bulk edit, deletion signals, `dcim.Platform`.
