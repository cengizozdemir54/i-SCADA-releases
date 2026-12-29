# i-SCADA releases

Signed Windows packages of **i-SCADA**, the SCADA software of i-MES, developed with ISP Group as solution partners.

This repository holds release packages only. The source code is not published here.

## Install or update

- **From inside i-SCADA (0.9.3 and later):** System > Updates > *Check for updates* > *Download and install*. The program downloads the latest release from this page by itself.
- **Server without internet access:** download `i-SCADA-x.y.z-win-x64.zip` from [Releases](../../releases) on another computer, then use System > Updates > *Upload package file*.
- **First install, or 0.9.2 and older:** stop i-SCADA, unzip the package over the old folder (keep the `data` folder and `appsettings.json`), start it again. See `README.txt` in the package.

## What is checked before an update is installed

- The SHA-256 of the downloaded zip must match the `.sha256` file of the release.
- `imza/dosyalar.sha256` (the SHA-256 of every file in the package) must carry a valid i-MES signature (`imza/dosyalar.p7s`), and every file must match it.
- `i-SCADA.exe` and `i-SCADA.dll` must carry the i-MES Authenticode signature.
- Packages signed with any other certificate are refused.

i-MES code signing certificate, SHA-256 fingerprint:
`DC5B1E5DE38AE67B55A9889099831790B89B51697334C36E00FB63F4CEE14406`

Website: https://www.i-mes.com.tr
