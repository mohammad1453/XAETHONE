# Testing AETHONE from Android Studio

The app is Flutter (UI) + Kotlin (VPN service) + **native cores** (Rust
Aether, Go Psiphon/lyrebird/Lantern, Zig zeptun). The native `.so` files are
**not in git** (`android/app/src/main/jniLibs/` is gitignored): they are built
from source at pinned versions. Without them the app opens, but every connect
fails, because there is no core to load.

So there are two ways to test. Pick one.

---

## Route A: let GitHub build the APK (no local toolchain, recommended)

1. On GitHub, open **Actions → «AETHONE DA — Debug APK» → Run workflow**.
2. Branch: `main`. ABI: **`arm64-v8a`** (almost every modern phone; faster
   build). Run.
3. When it finishes (the first run takes a while: it compiles the cores),
   download the APK from the run's **Artifacts** and install it on the phone.
   It is the *DA* variant (`com.chakcaad.aethone.da`, «AETHONE DA»), so it
   installs **beside** a regular AETHONE instead of replacing it.

If the Actions tab says workflows are disabled (forks start that way), enable
them once on that tab.

---

## Route B: build everything locally and run from Android Studio

### 1. Install once

| Tool | Version | Notes |
|---|---|---|
| Android Studio | any recent | + **Flutter** and **Dart** plugins (Settings → Plugins) |
| Android SDK | Platform 36, Build-Tools 36.0.0 | SDK Manager |
| Android NDK | **26.3.11579264 (r26d)** exactly | SDK Manager → SDK Tools → *Show Package Details* |
| Flutter | **3.47.9** | `git clone https://github.com/flutter/flutter.git -b 3.47.9 --depth 1` |
| JDK | 17 | Android Studio's bundled JBR is fine |
| Rust | **1.99.1** + `rustup target add aarch64-linux-android` | `rust-toolchain.toml` pins it |
| cargo-ndk | **4.1.2** | `cargo install cargo-ndk --version 4.1.2` |
| Go | **1.26.3** | go.dev/dl |
| Zig | **0.16.0** | ziglang.org |

On **Windows**, run the build scripts below in **Git Bash** or **WSL**.

### 2. Clone

```bash
git clone https://github.com/mohammad1453/XAETHONE.git
cd XAETHONE
flutter pub get
```

### 3. Build and stage the native cores (once; 20–45 min the first time)

```bash
# The NDK r26d you installed (adjust the SDK path to yours):
export ANDROID_NDK_HOME="$HOME/Android/Sdk/ndk/26.3.11579264"
#   Windows (Git Bash): export ANDROID_NDK_HOME="/c/Users/<you>/AppData/Local/Android/Sdk/ndk/26.3.11579264"

bash scripts/build_native.sh \
  --abi arm64-v8a --rust-target aarch64-linux-android --goarch arm64 \
  --api-level 29 --src-cache .native-cache --out .native-out/arm64-v8a

JL=android/app/src/main/jniLibs/arm64-v8a
mkdir -p "$JL"
cp .native-out/arm64-v8a/aether/libaether.so           "$JL/libaether.so"
cp .native-out/arm64-v8a/aether/pt/lyrebird            "$JL/liblyrebird.so"
cp .native-out/arm64-v8a/aether/pt/psiphon-tunnel-core "$JL/libpsiphon.so"
cp .native-out/arm64-v8a/zeptun/libzeptun-jni.so       "$JL/libzeptun-jni.so"

# Optional, only for the Lantern protocol:
bash scripts/build_lantern.sh --abi arm64-v8a --goarch arm64 --out out/lantern/arm64-v8a
cp out/lantern/arm64-v8a/liblantern.so "$JL/liblantern.so"
```

`build_native.sh` fetches Aether v2.5.0 and applies every recorded patch in
`scripts/`, including `aether-connection-info.patch` (the connection-details
line).

### 4. Open and run

1. Android Studio → **Open** → the cloned **`XAETHONE`** folder (the root,
   not `android/`). Android Studio writes `android/local.properties` with your
   SDK and Flutter paths. If it doesn't, create it:
   ```properties
   sdk.dir=C:\\Users\\<you>\\AppData\\Local\\Android\\Sdk
   flutter.sdk=C:\\path\\to\\flutter
   ```
2. Plug in the phone (USB debugging on), pick it in the device list, and run
   `main.dart`. A debug run is enough. For a release APK:
   `flutter build apk --release --target-platform android-arm64`.

The full Persian guide, with troubleshooting, is
[`docs/LOCAL_BUILD_FA.md`](docs/LOCAL_BUILD_FA.md).

---

## Checking the connection-details feature on the phone

1. Connect with **MASQUE**.
2. Under the connection status the home screen shows
   `ip:port · sni`. Tap it for the full sheet (entry IP, port, SNI,
   transport, obfuscation profile, exit IP, data centre, ping, **Copy**).
3. Optional: **Settings → General → Show details on connect** opens the
   sheet by itself on every connect.
4. Cross-check: **Settings → General → Core logs** should contain a line
   like `[+] [connection] hop=masque carrier=masque-h3 transport=udp
   peer=…:443 sni=…` with the same values.

Details and limits: [`docs/connection-details.md`](docs/connection-details.md).
