# Windows installer

This script packages the official AMWin-RP v1.6.3 x64 release by PKBeam into a per-user setup.
It does not compile the source in this repository.
Source for that release: https://github.com/PKBeam/AMWin-RP/tree/v1.6.3

## Build

1. Install NSIS (https://nsis.sourceforge.io).
2. Download AMWin-RichPresence-v1.6.3-x64.zip from https://github.com/PKBeam/AMWin-RP/releases/tag/v1.6.3
3. Extract it into `installer/app/`.
4. Copy the repository's `LICENSE` to `installer/app/LICENSE.txt`.
5. Run `makensis setup.nsi` from the `installer` folder.
