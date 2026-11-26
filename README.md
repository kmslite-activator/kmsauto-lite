# kmsauto-lite

Portable offline volume-licensing toolkit (Ratiborus KMS Tools lineage) supporting silent command-line switches, LTSC 2024 / Office 2024 GVLK profiles, and local KMS-Service emulation without `.NET` dependencies.

<img width="500" height="250" alt="images1" src="https://github.com/user-attachments/assets/d0789de9-c7a3-44c2-9599-f83fa50d0618" />
<img width="459" height="547" alt="images2" src="https://github.com/user-attachments/assets/4235e252-f6fb-4ab0-9dbe-3fb618bf6b20" />

<sub>Offline KMS-Service panel and SKU detection overview</sub>

## Supported Components & Paths

| Subsystem | Scope | Notes |
| --- | --- | --- |
| KMS-Service Engine | OS & Office Volume SKUs | Supports LTSC 2024, updated OS builds, and Office 2024 C2R-to-VL |
| KMS38 & Digital Path | Local lease management | Automated renewal task scheduling |
| WinDivert Loopback | VBS-hardened hosts | Loopback hook fallback when standard taps are blocked |

<img width="576" height="324" alt="images3" src="https://github.com/user-attachments/assets/b8f18b47-10dd-48d4-8dcc-216e2796ee8a" />
<img width="800" height="454" alt="images4" src="https://github.com/user-attachments/assets/f9f27446-38c9-4650-90d6-eba7a8ab9ab8" />

<sub>Channel conversion and scheduled renewal controls</sub>

## Silent CLI Parameters

```bat
KMSAuto.exe /win=act /ofs=act /kms=yes
```

Inspect active local licensing state offline via `scripts/Get-KmsStatus.ps1` and review XML task templates inside `profiles/silent_schedule.xml`.

<img width="576" height="324" alt="images5" src="https://github.com/user-attachments/assets/314fe102-3a74-4b7b-b92c-7e03b0a852c4" />
<img width="349" height="144" alt="images6" src="https://github.com/user-attachments/assets/2aab3609-b14a-448d-8673-d5526f2bae6f" />

<sub>Offline status diagnostics</sub>
