# Noomi Physics (prototype)

Touch-first, 3D swing-and-flip prototype inspired by physics gym games. Original implementation; not affiliated with NoomiClone.

## Controls
- Hold **SWING** to pump momentum while hanging.
- **RELEASE** launches from the bar.
- **TUCK** adds rotation; **EXTEND** slows rotation.
- Reset button returns to the bar.

## Build an APK from your phone
1. Create a GitHub repository and upload the contents of this folder.
2. In the repository, open **Actions** and allow workflows if GitHub asks.
3. Select **Build Android APK** → **Run workflow**.
4. After the run completes, open it and download **NoomiPhysics-debug-apk** from Artifacts.
5. Extract the zip and install `app-debug.apk` on Android (allow installing from that source if prompted).

This is an early prototype. It uses a stylized articulated body and simplified swing/flight dynamics, not a full rigid-body ragdoll solver.
