# TRAKL Family — Engineering Handover

**Repository:** `nicheTV/TRAKL-Family`  
**Working branch:** `trakl-production`  
**Product:** TRAKL Family Android/iOS tracking client  
**Status date:** 2026-12-16  
**Document role:** Project-specific engineering continuity record. This file is separate from the canonical TRAKL backend handover.

---

## 1. Operating rules

Continue as senior software engineer, systems architect, technical investigator, and implementation agent.

- Inspect the current repository and relevant source before editing.
- Preserve working behavior and the existing architecture unless a justified change is approved.
- Keep TRAKL Family isolated from the TRAKL backend and from Fiwi.
- Make changes on `trakl-production` only unless explicitly authorized otherwise.
- Do not publish to Google Play or App Store, create release tags, or deploy production services without explicit approval.
- Do not make destructive or externally consequential changes without approval.
- Validate changes with actual available tooling; never report an unrun build/test as successful.
- Label work accurately: **verified**, **implemented but unverified**, **planned**, or **blocked**.
- Never commit secrets, signing credentials, service-account keys, or private tokens.
- Maintain Apache 2.0 license/NOTICE attribution from the upstream Traccar Client source.
- Do not use the original Traccar Firebase project or inherited Apple signing identity for TRAKL Family.

## 2. Product and source strategy

TRAKL Family is a separate branded application based on the official Traccar Client / Traccar Client SDK source. The upstream client is the starting point; preserve suitable tracking SDK behavior while creating an independent app identity, Firebase configuration, signing, release pipeline, and family-oriented product experience.

The app is not yet configured as an independently deployable TRAKL Family release. No claim of production readiness should be made.

## 3. Repository and workflow state

The repository was created from the official Traccar Client source and detached from the GitHub fork network. Detachment does not erase source history. Upstream updates must be handled deliberately through an explicit upstream remote/review process; do not auto-merge upstream.

Confirmed repository facts from the prior inspection:
- Repository: public, not archived; default branch was `trakl-production`.
- Branches `main` and `trakl-production` existed and were identical at initial inspection.
- Initial imported source commit: `1cf50e845f029264bb53cc158afa72f957f2ba23`.
- Upstream source license: Apache License 2.0.
- GitHub account access was confirmed with admin/maintain/push permissions.

### Workflow changes committed on `trakl-production`

1. Removed inherited `.github/workflows/release.yml` because it could publish Android builds to Google Play production, sign/upload iOS builds to App Store Connect, and create GitHub releases.
   - Commit: `cd7aad0be5b7590780d3664a8c6c9df4f27f0d86`
2. Replaced inherited analysis workflow with a restricted Flutter analysis workflow for pushes and pull requests targeting `trakl-production`, with read-only contents permission.
   - Commit: `65bf9d1cd3fc9988ea384fb238aeb4d263e81f72`
   - Workflow name: `Flutter Analyze`
   - Steps: checkout, Flutter stable setup, `flutter pub get`, `flutter analyze`.
   - Workflow was confirmed active. A successful run was verified on 2026-12-16: run `49738641651`, triggered by push to commit `644e709fe2532bd9f1020f73ac9882a4e79a42a3`; `flutter pub get` and `flutter analyze` both completed successfully.
3. Removed inherited manual Transifex translation automation, which pulled translations and pushed commits under an upstream bot identity.
   - Commit: `d1146cd9ba3ffdb5952c041371090424fea55df3`

The analysis workflow currently remains; the inherited release and translation workflows were confirmed absent after deletion.
A dedicated `.github/workflows/android-debug-apk-build.yml` workflow has now been added. It builds an unsigned Android debug APK on pushes and pull requests targeting `trakl-production`, and supports manual dispatch. It uses an Ubuntu runner, Java 17, Flutter stable, `flutter pub get`, and `flutter build apk --debug`; the APK is uploaded as the `trakl-family-android-debug` artifact for seven days. It has read-only repository permissions and does not sign a release APK, publish to Google Play, or deploy production. Initial workflow commit: `61c7259d443e6d887325f64032cfad8e5adaa56e`. First run: `49739985667` (https://github.com/nicheTV/TRAKL-Family/actions/runs/49739985667). At the time of this handover update, the run has started but its final build result and artifact availability have not yet been verified.
A manual-only `.github/workflows/ios-simulator-build.yml` workflow has now been added; it uses a macOS GitHub-hosted runner, resolves Flutter dependencies, builds `Runner.app` for the iOS Simulator without signing, and uploads the simulator app as a seven-day artifact. It requires no Apple Developer credentials and has been manually dispatched successfully. Verified run: `49736140489` (commit `19350d18a49a3546171d4b324c2beab6d79e210e`). The `ios-simulator` job and all steps passed; artifact `trakl-family-ios-simulator` (70,361,069 bytes) expires 2026-12-23 06:41:50 UTC. This was the first simulator build; later iOS configuration edits require a fresh run. Deleting the release workflow does not itself cancel any run that may already have been queued or started; no such run status was verified.

The user inspected GitHub Actions repository secrets, variables, environments, and environment secrets/variables and reported that none were retained. This is user-reported, not independently verified through the GitHub API. Do not attempt to retrieve secrets. Add only the minimum required credentials after the app's own Firebase and signing setup is ready.

## 4. Approved permanent app identity

The user explicitly selected the permanent application identifier:

```text
com.bignicheinnovation.traklfamily
```

Human-readable app display name: **TRAKL Family**.

The identity migration is implemented and committed on `trakl-production`:
- Initial identity migration: `f642a539d2508567eef1595609e0f23db60578be` (see Git history for authoritative SHA; do not rely on abbreviated handover text).
- Verification/handover follow-up: `f27201171a95c8236780793f4f9d87f3d8304bb5`.

Verified source changes include Android namespace/applicationId, Android manifest label and URL scheme, Kotlin MainActivity package/path, iOS display name, bundle identifiers and URL scheme, iOS heartbeat task identifier, Dart package name/imports, and README identity. Inherited Apple team assignments were removed rather than guessed.

Current Android Gradle source has:
- `namespace = "com.bignicheinnovation.traklfamily"`
- `applicationId = "com.bignicheinnovation.traklfamily"`

The Android and iOS app identities are source-level verified. A successful iOS Simulator debug build was verified on GitHub Actions (run `49736140489`, commit `19350d18a49a3546171d4b324c2beab6d79e210e`). Android debug build is now being validated through workflow run `49739985667`; final build outcome and artifact availability are not yet verified. Flutter dependency resolution and `flutter analyze` succeeded in GitHub Actions run `49738641651`.

## 5. Firebase and signing boundary

### TRAKL Family Firebase project

The owner created a dedicated Firebase project:
- Project ID: `trakl-family`
- Project number: `989739099824`
- Android Firebase app ID: `1:989739099824:android:ec194596b3658b7e683d75`
- Registered Android package: `com.bignicheinnovation.traklfamily`

The owner supplied the Android client configuration. It was checked against the approved package ID and committed to:
`android/app/google-services.json`.

Android Firebase SDK integration is now source-configured:
- `android/build.gradle.kts` declares Google Services Gradle plugin version `4.6.0` with `apply false`.
- `android/app/build.gradle.kts` applies `com.google.gms.google-services`.
- `pubspec.yaml` already contained `firebase_core: ^5.0.0` and `firebase_messaging: ^17.0.0`; no duplicate dependencies were added.
- `lib/main.dart` calls `Firebase.initializeApp()` on Android and iOS, each using its platform-specific native configuration.
- Android post-frame startup calls the existing `PushService.init()`, which requests notification permission, registers the background handler, listens for messages/Firebase Installation ID registration, and attempts FID upload through the existing client flow.
- iOS push-service startup is now deliberately gated off until APNs credentials and Apple signing/provisioning are available. Firebase Core and the iOS plist remain integrated; this keeps the iOS target buildable without attempting push registration or prompting for notification permission.
- `android/app/src/main/AndroidManifest.xml` enables `firebase_messaging_installation_id_enabled=true`, required by the Firebase Messaging 17.x FID registration API.

The Firebase client config contains an API key intended to be embedded in the Android client. It is not a private service-account key. Configure appropriate API restrictions in Google Cloud/Firebase; never place service-account private keys, signing keys, or private credentials in this repository.

### Platform and operational boundaries

- Android Firebase configuration is **implemented but not build-validated**.
- iOS is registered in the same dedicated Firebase project with bundle ID `com.bignicheinnovation.traklfamily`. Its `GoogleService-Info.plist` is committed at `ios/Runner/GoogleService-Info.plist` and referenced by the Xcode Runner target. Firebase Core initializes on iOS, while `PushService.init()` is deliberately not called on iOS until APNs/signing access is restored. This integration is source-configured but not build-validated.
- Firebase Analytics, Gemini, Crashlytics, and other optional products have not been enabled or integrated.
- The existing push handler supports Traccar client commands, but FCM delivery is not yet proven end-to-end.
- Successful token upload depends on a valid device ID and server URL in app preferences and a reachable compatible TRAKL server endpoint.
- Source-level compatibility with the current TRAKL backend is verified: its `FirebaseCommandSender` treats 22-character values as Firebase Installation IDs and calls `addFid()`; other values are sent as registration tokens. Its OsmAnd decoder accepts the `notificationToken` field and passes it to `updateNotificationToken()`.
- Server-side Firebase service-account credentials/configuration have not been verified. Do not claim parent remote commands work until runtime credentials, device FID registration, and actual command delivery are tested.
- The client config file does not grant server-side send capability. Backend service-account credentials must be stored in a secure server secret manager, never in Git.
- No inherited Traccar Firebase project configuration is to be restored.
- Android/iOS signing credentials remain separate and unconfigured; do not commit keystores or `key.properties`.

## 6. Tracking SDK findings to preserve

The imported Flutter app declares `traccar_client_sdk: ^1.1.3`. The official SDK tag inspected was `traccar-client-sdk v1.1.4`; because the repository had no `pubspec.lock` at the inspected revision, the exact SDK version resolved in a previously installed APK is unknown.

SDK v1.1.4 inspection found:
- Location/background location, activity recognition, foreground-service, notification, boot receiver, and wake-lock permissions.
- Tracking service declares foreground service type `location`.
- Successful startup returns sticky service behavior; boot and app-replacement receivers support restart.
- Battery optimization helper opens system settings; it does not silently grant exemption.
- Partial wake lock is for CPU availability while active tracking is enabled; it cannot power on a powered-off phone.
- No guarantee against force-stop, permission revocation, OEM process restrictions, or all OS lifecycle termination.

### Location configuration semantics

SDK defaults observed:
- Accuracy: MEDIUM
- Distance: 75 m
- Interval: 300 s
- Angle: 0°
- Stop detection: enabled
- Stop timeout: 60 s
- Stationary radius: 100 m
- Heartbeat: disabled (0)

Critical constraints:
- Timed interval mode requires Distance = 0 and a non-HIGHEST accuracy mode.
- HIGH uses high-accuracy provider priority while retaining the timed interval.
- HIGHEST is a distinct mode and forces distance and interval to zero.
- If Distance > 0, the effective interval is forced to zero.
- The SDK does not enforce the proposed 150-second minimum; enforce that in TRAKL Family app validation/managed configuration.
- Angle is a heading-change threshold, not a wake-up command.
- Stationary heartbeat is separate from normal movement updates and should be tested separately.

Provisional first prototype settings:
- Accuracy: HIGH
- Distance: 0 m
- Interval: 200 s
- Angle: 0°
- Wake lock: disabled initially
- Buffering: enabled
- Stop detection: enabled
- Heartbeat: determine through stationary-device testing; do not assume default zero is suitable for family stale-status UX.

Do not claim short-interval instability is caused by the server without isolating client sampling, filtering, queueing, network delivery, server filters, and UI refresh behavior.

### FCM commands inspected upstream

The client push handler supports:
- `positionSingle`
- `positionPeriodic`
- `positionStop`
- `factoryReset`

`positionSingle` is an existing remote-refresh primitive, not a general device wake-up. It depends on FCM delivery, permissions, OS restrictions, token registration, and server-side push credentials/configuration. It cannot turn on a powered-off device. Live TRAKL Firebase credential presence and actual push delivery have not been verified. Do not expose administrative command privileges directly to parent accounts.

## 7. Identity migration — completed at source level

The approved TRAKL Family identity migration is committed and source-checked. Preserve the existing identifiers; do not repeat or partially redo the migration.

The next validation work is:
1. Build the Android debug APK and resolve any Firebase/Gradle/plugin integration issues.
2. Re-run the iOS Simulator build against the latest source after the heartbeat identifier and APNs-entitlement cleanup. The earlier simulator build succeeded before those corrections.
3. Inspect and align the app's initial tracking defaults with the approved policy before device-level tracking tests. Current source defaults are Accuracy MEDIUM, Distance 75 m, Interval 300 s, and Heartbeat 0; with Distance above zero, the SDK does not operate in timed-interval mode. The intended target is Accuracy HIGH, Distance 0 m, default Interval 300 s, preferred 200 s, and a 150 s minimum.
4. When Apple Developer access returns, configure signing/provisioning. APNs can remain disabled until iOS push is required.
5. Verify iOS foreground/background location behavior on a physical iPhone; simulator compilation does not prove runtime tracking.
6. Verify Android FCM token registration and actual push delivery separately from build success.

Do not claim a successful build, static analysis, or push test until the relevant command/test has actually completed.

## 8. Other confirmed / unconfirmed boundaries

- Android/iOS/Flutter application identity migration is committed and source-checked.
- Dedicated TRAKL Family Firebase project has Android and iOS registrations; both platform client configurations and Flutter startup are integrated at source level.
- Firebase Android build and FCM delivery remain unverified.
- iOS Firebase configuration is integrated at source level and an iOS Simulator build has succeeded. APNs credentials, Apple signing/provisioning, physical-device installation, and runtime tracking validation remain pending.
- No new signing credentials have been established.
- No Android/iOS release has been built and validated in this work session.
- No release has been published and no production backend/service/database/account/device has been changed.
- Parent/child account creation, tenant isolation, and family-specific UX remain to be designed and tested.
- The earlier quick test on another Android device demonstrated a parent-to-child device view during preliminary testing, but no new account was created; this is not evidence of production account isolation or full reliability.

## 9. Separate TRAKL backend project — do not conflate

The canonical backend continuity document remains:
`nicheTV/TRAKL` → `trakl-production` → `Chatgpt Trakl Handoff/TRAKL.md`.

The backend, its production Fly.io service, database, and web frontend are separate from this mobile client repository. Do not modify backend production settings while implementing TRAKL Family. The backend handover must remain its own source of truth.

## 10. Immediate next-session checklist

1. Flutter dependency resolution and `flutter analyze` succeeded in GitHub Actions run `49738641651` on commit `644e709fe2532bd9f1020f73ac9882a4e79a42a3`.
2. Build the Android debug APK and resolve any Firebase/Gradle/plugin issues.
3. Test Android FCM token registration against the TRAKL endpoint using a configured test device.
4. Verify backend Firebase sender credentials/configuration securely, then test an authorized `positionSingle` command.
5. Re-run the manual macOS/Xcode iOS Simulator build against the latest post-correction source. The first simulator build succeeded before the heartbeat/APNs configuration cleanup.
6. For a physical iPhone install or distributable device IPA, obtain Apple Developer access and configure signing/provisioning. APNs can remain disabled until push delivery is required.
7. Later, upload the APNs authentication key to Firebase Cloud Messaging and test iOS push independently of build success.
8. Add owner signing credentials only through secure local/CI secret handling.
7. Update this handover with actual build/test outcomes.

**Current immediate state:** approved app identity and dedicated Firebase client configuration are committed; `flutter pub get` and `flutter analyze` passed in GitHub Actions run `49738641651`; first iOS Simulator build passed in run `49736140489` but predates the latest iOS configuration corrections; Android debug build and runtime tracking remain unverified; iOS push is intentionally deferred and APNs/signing remain pending; inherited release and translation workflows are removed.

### Post-commit verification — 2026-12-16

- Identity migration was verified by re-fetching the Android Gradle files, Android manifest, iOS Info.plist, iOS Xcode project, pubspec, Flutter entry point, and handover. Approved app identifiers and Dart package imports were confirmed in the relevant source files.
- Inherited Traccar Firebase configuration was removed during identity isolation. The new TRAKL Family Android Firebase config has since been added at `android/app/google-services.json`.
- Android Firebase Gradle integration was re-fetched and confirmed: Google Services plugin version `4.6.0` is declared in the Android root Gradle file and applied to the app module.
- Android manifest was updated to enable Firebase Installation ID registration, required by firebase_messaging 17.x.
- Current TRAKL backend source was inspected without modifying it: `FirebaseCommandSender` supports FIDs through `MulticastMessage.addFid()` for 22-character IDs; the OsmAnd decoder accepts `notificationToken` and calls `updateNotificationToken()`. This verifies source-level protocol compatibility, not live server credentials or delivery.
- The supplied Firebase configuration was checked: project ID `trakl-family`, project number `989739099824`, and Android package `com.bignicheinnovation.traklfamily`.
- `lib/main.dart` initializes Firebase Core on Android and iOS, but starts `PushService.init()` only on Android. iOS push registration remains intentionally deferred.
- Existing Flutter dependencies already include Firebase Core and Firebase Messaging; no duplicate dependencies were added.
- GitHub Actions Flutter Analyze run `49738641651` completed successfully on 2026-12-16; both dependency resolution and static analysis passed.
- Flutter dependency resolution and static analysis have passed in run `49738641651`. Android debug build and FCM token registration/delivery remain unverified. The first iOS Simulator build passed in run `49736140489`; a fresh simulator build is required after the latest iOS configuration cleanup.
- No production backend, database, customer account, device, Play Store, or App Store action was performed.


### iOS Firebase integration — 2026-12-16

The owner supplied the iOS Firebase configuration. The plist was parsed and its identity fields verified:
- Project ID: `trakl-family`
- Sender/project number: `989739099824`
- iOS Firebase app ID: `1:989739099824:ios:6acd2374ee5a97b4683d75`
- Bundle ID: `com.bignicheinnovation.traklfamily`

Source changes committed on `trakl-production`:
- Added `ios/Runner/GoogleService-Info.plist` using the exact Xcode/Firebase filename.
- Added a PBXFileReference and PBXBuildFile entry and included the plist in the Runner target's Resources build phase.
- Updated `lib/main.dart` to initialize Firebase on both Android and iOS using their respective native configuration files.
- Initially enabled the existing `PushService.init()` on both platforms; this was subsequently narrowed to Android only while iOS APNs/signing access is unavailable.
- Preserved the existing `UIBackgroundModes` entries, including `remote-notification`, and the existing `aps-environment=development` entitlement.
- Removed the inherited Xcode Crashlytics symbol-upload build phase because Crashlytics is not integrated in this product and that script would introduce an unnecessary FlutterFire CLI/build dependency.

iOS push boundary:
- iOS push registration is currently intentionally disabled in `lib/main.dart`. The app does not request notification permission, register with APNs/FCM, upload an iOS push identifier, or receive remote commands on iOS in this interim configuration.
- The Apple Push Notification service (APNs) authentication key has not yet been uploaded to Firebase. This blocks iOS push delivery, not compilation of the iOS target. When access returns, the owner can create an APNs key in the Apple Developer account and upload the `.p8` key, Key ID, and Team ID in Firebase Console → Project settings → Cloud Messaging. Do not commit the `.p8` key or send it in chat.
- The unused `Runner.entitlements` file and its Xcode `CODE_SIGN_ENTITLEMENTS` references have now been removed because iOS push is intentionally deferred. The `remote-notification` background mode was also removed. Reintroduce the APNs capability, matching entitlement, and remote-notification mode only when APNs setup and iOS push implementation are resumed.
- No physical iPhone install, APNs registration, iOS FCM token upload, or end-to-end iOS push delivery has been run. Those capabilities remain **deferred/unverified**.
- The Firebase plist contains a client API key; it is expected in a client app configuration. Never add private APNs keys, Apple signing credentials, or Firebase service-account keys to Git.

The iOS Xcode project also had an inherited Crashlytics symbol-upload build phase despite Crashlytics not being included in the app dependencies. That inactive phase was removed; Firebase Core and Messaging remain enabled.


### iOS build without Apple Developer access — 2026-12-16

The owner cannot currently access the Apple Developer account and has explicitly prioritized obtaining an iOS build while accepting that iOS push delivery can wait.

Interim implementation:
- iOS Firebase Core configuration remains in place (`GoogleService-Info.plist` is still included in the Runner target).
- `lib/main.dart` initializes Firebase Core on iOS, but now calls `PushService.init()` only on Android.
- This prevents the iOS app from requesting notification permission or attempting APNs/FCM registration/token upload while APNs credentials and Apple signing access are unavailable.
- Android push behavior is unchanged.
- iOS remote push commands are unavailable in this interim state; this is intentional, not a build failure.

Build strategy and constraints:
- APNs credentials are **not required to compile** the iOS target.
- A macOS machine with Xcode is required for an actual Flutter iOS build. A simulator build can be produced without an Apple Developer account and without code signing.
- A simulator artifact is for the iOS Simulator, not a physical iPhone.
- A device-targeted unsigned build may be compiled with code signing disabled, but it cannot be installed on a normal iPhone without valid signing/provisioning. A signed device IPA and App Store/TestFlight distribution require appropriate Apple account access and signing assets.
- The first iOS Simulator debug build succeeded on 2026-12-16 (GitHub Actions run `49736140489`; artifact `trakl-family-ios-simulator`). This build predates the subsequent heartbeat identifier and APNs-entitlement cleanup commits; rerun the workflow against the latest branch before treating the latest source as build-validated.
- The next validation target is source/runtime inspection and a fresh simulator build. Physical-device install and background-location behavior still require a real iPhone and valid signing/provisioning.


### iOS SDK source audit and configuration corrections — 2026-12-16

The iOS implementation of the Flutter dependency was inspected directly in the upstream `traccar/traccar-client-sdk` repository at source commit `e56ca0840656e785629d7d3d2b0b275a6c110489`. The Flutter package changelog identifies the inspected package release as 1.1.4; TRAKL Family declares `traccar_client_sdk: ^1.1.3`. There is no committed `pubspec.lock`, so the exact Dart package resolution used by the earlier CI run is not recorded in the repository. The plugin's Swift Package manifest pins its native SDK dependency to 1.1.4.

Confirmed iOS SDK behavior from source:
- `IosLocationSource` uses Core Location, sets the configured accuracy, sets no distance filter, enables background location updates, and disables automatic pausing.
- When authorization is undetermined, it calls `requestAlwaysAuthorization()`; the continuous source accepts either Always or When-In-Use authorization before starting updates. The region detector separately requires Always authorization. Actual background delivery and permission-prompt behavior still require physical iPhone testing.
- The SDK's iOS background heartbeat uses `BGTaskScheduler` with the hard-coded identifier `org.traccar.client.heartbeat`. The upstream sample Info.plist uses that exact identifier.
- The SDK auto-init shim registers the heartbeat task at application launch and reconstructs the persisted tracker. The heartbeat signal is only wired when stop detection is enabled and heartbeat interval is greater than zero. iOS background refresh scheduling is OS-managed/best-effort, not an exact timer guarantee.
- The inspected SDK package requires iOS 15.0 or later; the TRAKL Family Xcode deployment target is 15.0.

Configuration corrections committed after the first successful simulator build:
1. Updated `ios/Runner/Info.plist` to permit `org.traccar.client.heartbeat`, matching the SDK's hard-coded identifier.
2. Removed `remote-notification` from `UIBackgroundModes` while iOS remote push remains disabled.
3. Removed the unused APNs `Runner.entitlements` file and all three Xcode `CODE_SIGN_ENTITLEMENTS` build-setting references. This avoids carrying an APNs signing entitlement into a build that has no iOS push capability configured. Add the correct APNs capability and signing entitlement later when push is deliberately enabled.

These configuration corrections are committed on `trakl-production`, but a new simulator build has not yet been run against the post-correction commit. Do not mark the latest commit build-verified until that workflow succeeds.

---

## 11. Current owner decisions and test status — 2026-12-16

**This section supersedes earlier immediate-next-session checklists wherever they conflict with the current owner direction below.**

### Family GPS tracking — PAUSED pending repeat test

The owner has asked to pause further tracking changes until a better network connection is available and a repeat test can be performed. Preserve the current app and backend settings for that comparison. Do not change tracking interval, heartbeat, distance threshold, accuracy, filters, buffering, or backend settings in the meantime.

Latest recorded test configuration:
- Location interval: **300 seconds**.
- Heartbeat: **120 seconds**.
- Distance threshold: **75 m**.

Latest user-observed results:
- Some device positions were received and visible in the TRAKL administrator interface.
- Fix-time values updated, and position replay was available.
- Intermittent gaps in received fixes/updates remain unexplained.
- Weak connectivity or VPN behavior may contribute, but this has not been isolated or established as the root cause.
- The earlier parent-to-child view test on another Android device was preliminary; no new user/account was created. It does not prove tenant isolation, account provisioning, or production reliability.

Testing discipline on resumption:
1. Keep the above settings unchanged for the first comparison run.
2. Record client timestamps, server receive times, displayed fix times, device/network/VPN conditions, and any visible gaps.
3. Separate location sampling, SDK filtering, local buffering, network delivery, server filtering/ingestion, and UI refresh before assigning cause.
4. Change one variable at a time only after the baseline comparison.
5. Do not claim reliability or root cause from a single successful position or replay.

### Camera feature — DEFERRED

- The owner explicitly deferred the camera feature and asked that work continue on the separate backend customer/user/fleet/group architecture.
- Do not investigate, design, or implement camera functionality now.
- The historical dashboard Live View item may refer to a camera attached to vehicle-tracking hardware rather than the phone camera. This remains unverified and is not a reason to begin camera work.
- No emergency silent-view or covert camera capability is to be developed. Any future camera feature must be transparent, permission-based, and visibly active to the device user.
- Revisit camera only when the owner explicitly returns to that scope.

### iOS push and build boundary — unchanged

- iOS push delivery remains intentionally bypassed/deferred while Apple Developer access and APNs setup are unavailable. This does not block the objective of maintaining a buildable iOS target.
- Do not turn iOS push back on or add APNs credentials/entitlements until the owner resumes that work and the required Apple access is available.
- Existing source-level Firebase integration and previously recorded CI results remain subject to the verification qualifications in earlier sections. Do not treat them as proof of current physical-device tracking or push delivery.

### Separate backend workstream — current priority

The backend customer, account, user, group, fleet and device security architecture is being advanced separately in nicheTV/TRAKL, branch trakl-production, documented in Chatgpt Trakl Handoff/TRAKL.md.

- This Family repository remains the mobile client source of truth; do not implement backend tenant/account architecture here.
- Do not change Family app source or backend tracking pipeline while the tracking test is paused.
- The backend work may proceed with read-only source audit and design, but production schema, customer data, access-control, billing and deployment changes remain subject to explicit approval.
- The Family product is one of TRAKL's commercial/product lines, but its customer/guardian/child authorization model must be designed and enforced in the backend, not assumed from the mobile UI.

### Current handover priority

1. Continue the separate TRAKL backend read-only audit and produce the customer/role/resource permission matrix and lifecycle design.
2. Leave Family tracking settings and source unchanged until the owner can perform a better-connected repeat test.
3. Do not start camera work.
4. When Family tracking resumes, establish a repeatable baseline using the recorded 300 s / 120 s / 75 m settings before tuning.

**No Family app source, Firebase configuration, push behavior, production backend, database, customer account, device, or deployment was changed as part of this status update.**
---

## 12. Family account role clarification — 2026-12-16

The owner clarified that Family owners do not need to manage people. In the Family product, the authorized adults are the parents and guardians themselves; there is no separate Family Owner/Family Manager role that should receive user-management powers.

Current design direction:
- A household is represented by a Family customer/account container.
- Each parent/guardian is an ordinary authenticated user associated with that household and explicitly authorized for the relevant child devices/resources.
- Parents/guardians do not receive Traccar manager status, userLimit, or broad account-management permissions merely because they are parents/guardians.
- Child phones are device records associated with the household; an elevated child user account is not required merely to establish tracking.
- TRAKL-controlled provisioning handles initial setup and adult access invitations/revocation initially.
- A future parent-initiated guardian invitation can be considered only as a narrowly scoped, auditable feature if a real requirement emerges; it must not require broad manager privileges.
- Multiple parents/guardians can be associated with the same household. Their access can be granted/revoked independently.

Repeatable setup direction: use a reusable Family onboarding template/profile to create real household records, groups, initial adult associations and device assignments. Do not populate production with fake placeholder households/users/devices. The reusable template is configuration; each provisioned household is a real customer instance with its own security boundary.

This is a design clarification only. Family tracking remains paused pending the better-connected repeat test, and the camera feature remains deferred. No Family app source, Firebase configuration, tracking setting, backend schema, customer record or production permission was changed.