# iOS builds without a Mac: Codemagic → TestFlight

Goal: install waylo on friends' iPhones without an App Store release and without
a local Mac. Codemagic builds on a cloud Mac (`codemagic.yaml` at the repo root)
and uploads to TestFlight; friends install from a TestFlight link.

Status (2026-12-11): config prepared, **never built yet**. Expect the first
builds to surface errors that only a real Xcode build shows.

## Costs and limits (checked 2026-12-11)
- Apple Developer Program: US$99 / year, required for TestFlight.
  <https://developer.apple.com/kr/programs/enroll/>
- TestFlight external testers: up to 10,000, invited by email or public link.
  <https://developer.apple.com/kr/programs/>
- Codemagic personal account: 500 free macOS M2 build minutes / month, one build
  at a time. <https://docs.codemagic.io/billing/pricing/>

## What is already in the repo
- `app/ios/Runner/Info.plist`: camera, location (when in use) and photo library
  usage strings. Without them iOS kills the app when it asks for the permission.
  English only for now (no `InfoPlist.strings` per language yet).
- iOS minimum raised 13.0 → 14.0 (`project.pbxproj` + new `app/ios/Podfile`):
  `mapbox_maps_flutter` 2.25.0 declares `platform :ios, '14.0'` in its podspec.
- `app/tool/write_app_keys.sh`: writes the gitignored `lib/config/app_keys.dart`
  from CI environment variables; refuses missing, placeholder or secret keys.
- `codemagic.yaml`: workflow `ios-testflight` (manual start only).
- App icon: every size in `AppIcon.appiconset` generated from the 1024 master
  `app/icon/ic_launcher.png` (same image as Android), RGB without alpha as the
  App Store requires; iOS rounds the corners itself.
- No Mapbox secret token is needed for iOS: mapbox_maps_flutter 2.4.0 changelog,
  "Configuring Mapbox's secret token is no longer required".

## One-time setup (done by a person, in a browser)
Apple's and Codemagic's menu names may differ slightly from these.

1. **Apple Developer Program**: enroll and pay at developer.apple.com.
2. **Bundle ID**: developer.apple.com → Certificates, Identifiers & Profiles →
   Identifiers → + → App IDs → App → explicit bundle ID `com.waylo.waylo`.
3. **App Store Connect API key**: App Store Connect → Users and Access →
   Integrations → App Store Connect API → generate a key with **App Manager**
   access. Download the `.p8` (only once) and note the Key ID and Issuer ID.
   Keep the `.p8` out of the repo.
4. **App record**: App Store Connect → Apps → + → New App: iOS, bundle ID
   `com.waylo.waylo`, any SKU (e.g. `waylo-ios`). The name must be unique on
   the App Store; if "Waylo" is taken, pick another (the home-screen name
   still comes from `CFBundleDisplayName`). Codemagic needs this record to
   exist before it can publish.
5. **Codemagic account**: sign up with GitHub and add the repo
   `Waylo-Project/waylo-app` (an org admin may have to grant Codemagic access).
   Choose `codemagic.yaml` as the configuration.
6. **API key in Codemagic**: Team settings → Team integrations → Developer
   Portal → Manage keys → Add key. Name it exactly **`waylo_asc`**; enter the
   Issuer ID, Key ID and upload the `.p8`.
7. **Certificate**: Team settings → codemagic.yaml settings → Code signing
   identities → iOS certificates → Generate certificate (distribution type),
   using `waylo_asc`. It can be downloaded only once; if you keep it, keep it
   out of the repo.
8. **Provisioning profile**: developer.apple.com → Profiles → + → Distribution
   / App Store Connect → App ID `com.waylo.waylo` → the certificate from step 7.
   Then in Codemagic → iOS provisioning profiles → Fetch profiles → select it.
9. **Client keys**: Codemagic app → Environment variables → group
   **`waylo_app_keys`**, both marked **Secret** (hidden in UI and build logs):
   - `SUPABASE_PUBLISHABLE_KEY` = the `sb_publishable_...` value in your local
     `app_keys.dart`
   - `MAPBOX_PUBLIC_TOKEN` = the `pk....` value in your local `app_keys.dart`
10. **Push the repo** to GitHub (Codemagic builds from GitHub, not this disk).

## Each build
1. Codemagic → Start new build → workflow **iOS TestFlight** → branch `main`.
2. When it finishes, the build appears in App Store Connect → TestFlight after
   Apple's processing.
3. If the build shows **Missing Compliance**, answer the export-compliance
   question in App Store Connect. (Adding `ITSAppUsesNonExemptEncryption` to
   `Info.plist` skips that question on every build, but it is a legal
   declaration: decide it consciously.)

## Inviting friends (first time)
1. App Store Connect → the app → TestFlight → External Testing → + group
   (e.g. `Friends`) → add the build. The first external build goes through
   Apple's beta review.
2. Turn on the group's **public link** and send it. Friends install the
   TestFlight app from the App Store, then open the link.
3. Optional: uncomment `beta_groups` in `codemagic.yaml` so later builds go
   to that group automatically.

## Known gaps on iOS
- **Push notifications**: not set up (no APNs key, no
  `GoogleService-Info.plist`). Firebase init is wrapped in try/catch in
  `main.dart` and `push_messaging.dart`, so the app runs, just without pushes.
- **Permission strings** are English only.
- **Supabase free plan** pauses after about 7 idle days; then nobody can reach
  it until it is restored from the dashboard.

## If the first build fails
- Read the failing step's log in Codemagic and `xcodebuild` logs (artifacts).
- Flutter 3.41.7 with `xcode: latest` incompatible → pin an older Xcode
  version in `codemagic.yaml` (`xcode: <version>`).
- Signing errors → check steps 6–8 (key name, certificate and profile for
  `com.waylo.waylo`).
