# OPL-05. Cryptographic inventory for post-quantum readiness (`netbox-cbom`)

- **Package:** `netbox-cbom`
- **Status:** Proposal; nothing is built.
- **NetBox:** 4.7.6.

## Problem

Before moving to post-quantum cryptography, an organisation must know where quantum-vulnerable cryptography is in use: which device or service speaks which protocol, with which key exchange, signature and certificate. Public TLS certificate lifetimes are shrinking to 47 days, so certificate data goes stale fast. A plugin is worth building only if it adds what the NetBox Labs Custom Objects recipe and `netbox-ssl` lack: a fixed CycloneDX-aligned schema with checks, CBOM import and export, and a per-platform readiness view.

## Standards

- **CycloneDX:** 1.6, and 1.7 (announced 21 Oct 2025; ECMA-424 2nd edition, Dec 2025). The cryptographic fields of 1.6 carry over to 1.7. The plugin imports 1.6 and 1.7 and exports 1.7. Tool support for 1.7 is not known (open question Q1).
- **NIST:** FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA).
- **TLS:** RFC 9846 (TLS 1.3, July 2026, which obsoletes RFC 8446), the IANA TLS Supported Groups registry, and RFC 10024 (hybrid X25519MLKEM768, Proposed Standard, August 2026).
- **Certificates:** the CA/Browser Forum Baseline Requirements as changed by ballot SC-081.
- **NIST IR 8547:** final on 27 Oct 2026. The deprecation date of 2030 and the disallowance date of 2035 are taken from secondary sources; the PDF has not been read (open question Q4).
- **EU coordinated post-quantum roadmap** (June 2025): Member States start the transition by end-2026; high-risk use cases are migrated by end-2030, and the rest as far as feasible by end-2035. That the end-2026 step includes inventories is stated only by a secondary source; the roadmap PDF has not been read (open question Q5).

## Data model

**CryptoAlgorithm**: a reference table, mapped one to one to CycloneDX `algorithmProperties`.

- `name`, `parameter_set` (maps to `parameterSetIdentifier`, a free string).
- `primitive`, using the exact CycloneDX values: `drbg`, `mac`, `block-cipher`, `stream-cipher`, `signature`, `hash`, `pke`, `xof`, `kdf`, `key-agree`, `kem`, `ae`, `combiner`, `other`, `unknown`. 1.7 adds `key-wrap`.
- `crypto_functions` (CycloneDX `cryptoFunctions`).
- `nist_quantum_security_level`: 0–6.
- `quantum_vulnerable`: a plugin field, **not a CycloneDX field**, derived from the level and the primitive.
- `standard_reference`.

Rows name a specific parameter set: ML-KEM-512, -768 and -1024; ML-DSA-44, -65 and -87; and one of the twelve SLH-DSA parameter sets. These parameter-set names have not been confirmed on the NIST pages read (open question Q2).

**CipherSuite**: its own object, as in CycloneDX, not an algorithm.

- `name`, `identifiers` (for example the IANA code points), `algorithms` (many-to-many to `CryptoAlgorithm`).

**ProtocolEndpoint**:

- `assigned_object`: generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `ipam.IPAddress` or `ipam.Service`.
- `protocol`: the CycloneDX protocol type. In 1.6 the values are `tls`, `ssh`, `ipsec`, `ike`, `sstp`, `wpa`, `other` and `unknown`; 1.7 adds `dtls`, `quic`, `eap-aka`, `eap-aka-prime`, `prins` and `5g-aka`. Protocols outside the list (MACsec, DNSSEC, SNMPv3) are stored with a `protocol_detail` and exported as `other`.
- `version`, `port`.
- `key_exchange_groups`: many-to-many, including hybrid groups such as X25519MLKEM768 (TLS group 4588, 0x11EC, RFC 10024, marked Recommended in the IANA registry).
- `signature_algorithms`, `cipher_suites`.
- `certificate`: FK to `netbox-ssl`'s model when installed, else a light record.
- `observed_on`, `source`.

**PlatformCryptoSupport**:

- `platform`: FK to `dcim.Platform`.
- `software_version`, `supports` (per protocol), `vendor_reference`.
- `pqc_ready`: computed under the organisation's policy setting `hybrid_counts_as_pqc`. The policy decides whether a hybrid group such as X25519MLKEM768 satisfies readiness, or only a pure ML-KEM group does. The standards do not decide this for the operator.

**MigrationItem**:

- `endpoint`, `priority` (computed with a manual override), `target_algorithms`.
- `due_date`: tied to the chosen plan's milestones, for example EU end-2030 for high-risk and end-2035 for the rest (open questions Q4 and Q5).
- `responsible`: `tenancy.Tenant` or `tenancy.Contact` (not named `owner`, because `PrimaryModel` already has a field of that name).
- `status`.

## Rules enforced on save

1. Each algorithm field takes only the primitives it expects. For example, a key-exchange field takes `key-agree`, `kem` or `combiner` (hybrid), never a block cipher.
2. A TLS 1.3 endpoint lists only key-exchange groups valid for TLS 1.3. TLS 1.3 key exchange is (EC)DHE or PSK over named groups. The list of groups valid for TLS 1.3 is the plugin's own table, because the IANA registry has no TLS 1.3 column. The exclusion of RSA and static-DH key exchange in TLS 1.3 has not been quoted from RFC 9846 (open question Q3).
3. An endpoint marked "migrated" uses no quantum-vulnerable key exchange under the organisation's hybrid policy.
4. A publicly trusted certificate whose lifetime exceeds the Baseline Requirements maximum for its issue date gets a warning: 200 days from 15 Mar 2026, 100 days from 15 Mar 2027, 47 days from 15 Mar 2029. The domain-validation reuse periods that go with these (200, 100 and 10 days) are shown alongside.

## UI, API and integrations

- **Readiness overview:** per protocol, algorithm, site, tenant and platform.
- **Device tab:** a "Crypto" tab on devices and VMs.
- **Platform matrix:** post-quantum support per software version.
- **CBOM:** import of 1.6 and 1.7, export of 1.7.
- **Scanners and keys:** converters for TLS scanner output (testssl.sh, sslyze), whose output formats have not been read (open question Q6); SSH host keys from `netbox-ssh-fingerprint`.

## First version and later

**First version:** algorithms, cipher suites, endpoints, platform support, migration items; rules 1–3; CBOM import.
**Later:** export, scanner converters, rule 4.

## Design risks

- **Competition.** The plugin competes with a free NetBox Labs Custom Objects recipe and with `netbox-ssl`. It is worth building only for what those lack (a fixed CycloneDX-aligned schema with checks, CBOM import and export, a per-platform readiness view), and only after users confirm they want it (open question Q7).
- **Policy, not standard.** Whether a hybrid group counts as post-quantum is the organisation's policy setting (`hybrid_counts_as_pqc`); the standards do not decide it.
- **Shared export code.** OPL-09 (`netbox-mlbom`) also writes CycloneDX. A design option: a shared export library would reduce work.

## Sources

Read on 21 December 2026:

- CycloneDX 1.6 and 1.7 schema files; ECMA-424 2nd edition (Dec 2025).
- NIST FIPS 203, FIPS 204 and FIPS 205 pages.
- IANA TLS Supported Groups registry; RFC 9846; RFC 10024.
- CA/Browser Forum Baseline Requirements as changed by ballot SC-081.

Not read: the NIST IR 8547 PDF (Q4); the EU coordinated post-quantum roadmap PDF (Q5).

## Open questions

Q1. Which tools read and write CycloneDX 1.7 documents with cryptographic assets? It affects CBOM export (1.7) and import of documents from scanners. A test of the main CycloneDX tools against the 1.7 schema settles it.

Q2. Do the ML-KEM-512, -768 and -1024, ML-DSA-44, -65 and -87 and twelve SLH-DSA parameter-set names used in the `CryptoAlgorithm` reference rows match the names on the NIST FIPS 203, 204 and 205 pages? They have not been confirmed there. Reading the parameter-set tables of the three standards settles it.

Q3. Does RFC 9846 word the exclusion of RSA and static-DH key exchange in TLS 1.3 as rule 2 assumes? The wording has not been quoted. Quoting the relevant text of RFC 9846 settles which groups rule 2 may refuse.

Q4. Are the NIST IR 8547 deprecation date (2030) and disallowance date (2035) correct? They come from secondary sources and feed `MigrationItem.due_date`. Reading the final NIST IR 8547 PDF settles it.

Q5. Does the end-2026 step of the EU coordinated post-quantum roadmap include inventories? Only a secondary source says so, and the roadmap PDF has not been read. Reading the roadmap settles it, and with it the milestones used for `MigrationItem.due_date`.

Q6. What are the output formats of testssl.sh and sslyze? The scanner converters depend on them. Running both tools against a test server and recording the JSON they produce settles it.

Q7. Do users want this plugin over the free NetBox Labs Custom Objects recipe and `netbox-ssl`? The plugin is worth building only for what they lack. Confirmation from prospective users that a fixed CycloneDX-aligned schema with checks, CBOM import and export and a per-platform readiness view is wanted settles it.
