# Third-party notices: Termux Background

Third-party material distributed with this repository.

| Component | Licence | Copyright / notice | Licence text | Distributed in |
|---|---|---|---|---|
| Gradle wrapper (`gradlew`, `gradle/wrapper/gradle-wrapper.jar`) | Apache-2.0 | Copyright © 2015-2021 the original authors (Gradle) | `licenses/Apache-2.0.txt` | source tree |

## Interfaces (no code included)
This project targets the documented interfaces of termux/termux-app (`RUN_COMMAND`) and Termux:Monet (`~/.termux/background/`). Both projects are GPL-3.0. **No code from them is included**, and none may be copied into this repository without relicensing the combined work.

The native renderer is a patch to termux/termux-app and is GPL-3.0-only. It lives in a separate repository (`termux-app-background`) with its own licence and source, and is built and distributed separately. This project only writes files it reads and reads the status file it writes.

Expanded attribution and provenance: [https://github.com/Outer-Void/credits](https://github.com/Outer-Void/credits) (`projects/termux-background.yaml`). That ledger supplements but does not replace this file.

Credit here implies no endorsement by, or affiliation with, any third party.
