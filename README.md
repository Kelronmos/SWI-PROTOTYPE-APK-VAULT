# SWI Prototype APK Vault

Browse, inspect, and download the SWI Android prototype APKs currently committed to this repository. Only artifacts listed below are available; planned applications and evidence are not presented as downloadable files.

## 📦 SWI APK download centre

| Application | Version | APK download | SHA-256 | Source mapping |
|---|---|---|---|---|
| SWI (WebAPK; app identity unverified) | Not verified | [Download `SWI.apk`](https://github.com/Kelronmos/SWI-PROTOTYPE-APK-VAULT/raw/1efdafe60a2ea22c05674dbfed7343fa55f7ea3b/SWI.apk) | `0b06125f8298e254870a07dcc295879cf7c375465422fbbcd71fc9504df83da9` | Pending |
| SWI Core | Not documented | [Download `SWI_Core.apk`](https://github.com/Kelronmos/SWI-PROTOTYPE-APK-VAULT/raw/1efdafe60a2ea22c05674dbfed7343fa55f7ea3b/SWI_Core.apk) | `7403096a890bfa8340593a64f7652fee45e7296ba0b315a47ceba4caaec94b09` | Pending |
| SWI verification prototype | Not documented | [Download `SWI_verification.apk`](https://github.com/Kelronmos/SWI-PROTOTYPE-APK-VAULT/raw/1efdafe60a2ea22c05674dbfed7343fa55f7ea3b/SWI_verification.apk) | `90ddb44b2260f10606469118bbdc4e2c486767fbbf10fff0692fac9c0760fdfd` | Pending |

Verify the downloaded APK's SHA-256 before installation. Use a command such as `sha256sum <file>` on Linux/macOS or `Get-FileHash <file> -Algorithm SHA256` in PowerShell. Version, signing-certificate, compatibility, and functional-test details are not yet documented for these artifacts.

## Other prototypes

These application folders and APKs are not present in the repository yet:

| Application | Availability |
|---|---|
| SWI Device | Not yet available |
| SWI Mesh V3.8 | Not yet available |
| SWI Assistant | Not yet available |
| SWI Governance | Not yet available |
| SWI Memory | Not yet available |
| Experimental Tools | Not yet available |

## Source and rebuild records

The original source repository, branch, and source commit for the APKs above have not been verified. See the [source-to-APK mapping register](source-mapping/SOURCE-TO-APK-MAPPING.csv); do not infer APK provenance from a similar application or repository name.

No APK in this vault is currently mapped to a source repository. The SWI Assistant repository was supplied as a source link; the other repositories below are related candidates only. Their presence here does not establish that they produced any archived APK. Branch names and branch-head commits were checked on 2026-12-16.

| Candidate application | Repository | Branch | Branch-head commit |
|---|---|---|---|
| SWI Assistant (source link supplied) | [SWI-Assistant](https://github.com/Kelronmos/SWI-Assistant) | [main](https://github.com/Kelronmos/SWI-Assistant/tree/main) | [`f1146bf1c8cc1322498d6bc3759663b9278a3179`](https://github.com/Kelronmos/SWI-Assistant/commit/f1146bf1c8cc1322498d6bc3759663b9278a3179) |
| SWI Governance | [SWI-Android-Governance-Layer](https://github.com/Kelronmos/SWI-Android-Governance-Layer) | [main](https://github.com/Kelronmos/SWI-Android-Governance-Layer/tree/main) | [`08e84583359cf8cca51c59b48d4994af70e7d5ee`](https://github.com/Kelronmos/SWI-Android-Governance-Layer/commit/08e84583359cf8cca51c59b48d4994af70e7d5ee) |
| SWI Device | [SWI-Deviation-Device](https://github.com/Kelronmos/SWI-Deviation-Device) | [main](https://github.com/Kelronmos/SWI-Deviation-Device/tree/main) | [`e58497df064a139e903d3e22475508bb047b373e`](https://github.com/Kelronmos/SWI-Deviation-Device/commit/e58497df064a139e903d3e22475508bb047b373e) |
| SWI Mesh (candidate) | [SWI-VIRTUAL-MESH-365](https://github.com/Kelronmos/SWI-VIRTUAL-MESH-365) | [feature/security-maze-node-governance](https://github.com/Kelronmos/SWI-VIRTUAL-MESH-365/tree/feature/security-maze-node-governance) | [`ca7a7e40b0a11cfbad3985aab48cd10f2a5dac6d`](https://github.com/Kelronmos/SWI-VIRTUAL-MESH-365/commit/ca7a7e40b0a11cfbad3985aab48cd10f2a5dac6d) |

## Documentation, evidence, and releases

- [Browse all files in this repository](https://github.com/Kelronmos/SWI-PROTOTYPE-APK-VAULT/tree/main)
- [Source-to-APK mapping register](source-mapping/SOURCE-TO-APK-MAPPING.csv)
- [GitHub Releases](https://github.com/Kelronmos/SWI-PROTOTYPE-APK-VAULT/releases) — no releases are published yet.
- Build documentation, build logs, and rebuild evidence are not yet available in this repository.

When an APK is documented or released, its record should include the original source repository, branch and commit; rebuild branch; APK download and SHA-256; build log; signing-certificate fingerprint; Android compatibility; functional-test results; and known limitations. Keep source commit identity separate from the vault commit that stores the binary.
