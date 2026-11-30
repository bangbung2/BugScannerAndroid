# BugScanner Pro — Android

A lightweight native Android network-diagnostics app for domains and servers you own or are authorized to test.

## Included
- Native Kotlin UI (no WebView, no third-party runtime dependencies)
- TCP reachability, TLS/SNI handshake, ordinary HTTP GET, and standard WebSocket handshake checks
- Persistent local settings: SSH target label/domain, bridge host note, SNI, TCP/TLS ports, timeout, retry, thread count, User-Agent
- Parallel checks with a configurable cap of 32 workers
- Save results to the Android Downloads folder
- Custom vector launcher icon
- GitHub Actions workflow to build APK and publish a Release when a `v*` tag is pushed

## Safety and scope
This build intentionally provides ordinary connectivity diagnostics only. The SSH Domain and Bridge Host fields are saved configuration fields; the app does not perform SSH tunnel negotiation, SSH host-key fingerprint harvesting, operator-bug discovery, or traffic/billing bypass. Test only systems you own or have explicit permission to assess.

## Build on GitHub
1. Create an empty GitHub repository.
2. Upload/push the contents of this folder to the repository root.
3. Open **Actions** and enable workflows if GitHub asks.
4. To build an artifact without publishing a Release, use **Actions → Build APK and GitHub Release → Run workflow**.
5. To automatically create a GitHub Release with the APK attached, push a version tag:

   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

The APK will appear under the repository's **Releases** page and as a workflow artifact.

## Signing note
For convenient sideload testing, CI signs the release variant with the Android debug signing key. Before Play Store distribution or production use, configure a private upload/release keystore through GitHub Actions Secrets and update the Gradle signing configuration. Never commit a keystore or passwords to the repository.

## Requirements
- Android 10+ (API 29+)
- GitHub Actions: JDK 17, Gradle 8.9, Android Gradle Plugin 8.7.3
