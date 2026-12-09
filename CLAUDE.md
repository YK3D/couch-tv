@AGENTS.md

## Working on the code (not setting up a TV)

This fork is `YK3D/couch-tv`; upstream releases are at `Seagey/couch-tv`. The setup flow above is for helping someone install couch-tv; ignore it when changing the code.

- `bridge/`: Python service with web UI and importers. `remote/`: phone remote (JS). `on-tv/android/`: Android TV app `dev.couchtv.ontv` (Kotlin). `lg/`, `roku/`: platform ports. `setup-app/`: desktop setup app for Mac and Windows. `docs/`: setup and platform docs.
- Checks (from `.github/workflows`): `python -m py_compile bridge/*.py scripts/*.py`; `sh scripts/build-apk.sh`; `tv-home/android/gradlew -p on-tv/android testDebugUnitTest`; in `setup-app/`, `python -m unittest discover -s tests -v`.
