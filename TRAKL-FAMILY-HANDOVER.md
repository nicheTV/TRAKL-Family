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
   - Workflow was confirmed active in GitHub; a successful run has not been verified.
3. Removed inherited manual Transifex translation automation, which pulled translations and pushed commits under an upstream bot identity.
   - Commit: `d1146cd9ba3ffdb5952c041371090424fea55df3`

The analysis workflow currently remains; the inherited release and translation workflows were confirmed absent after deletion. Deleting the release workflow does not itself cancel any run that may already have been queued or started; no such run status was verified.

The user inspected GitHub Actions repository secrets, variables, environments, and environment secrets/variables and reported that none were retained. This is user-reported, not independently verified through the GitHub API. Do not attempt to retrieve secrets. Add only the minimum required credentials after the app's own Firebase and signing setup is ready.

## 4. Approved permanent app identity

The user explicitly selected:

```text
com.bignicheinnovation.traklfamily
```

Use this consistently as:
- Android `applicationId`
- Android Gradle `namespace`
- iOS `PRODUCT_BUNDLE_IDENTIFIER`
- Android custom URL/deep-link scheme
- iOS custom URL scheme

Human-readable app display name: **TRAKL Family**.

The identifier is approved, but the identity migration has **not yet been implemented or committed** as of this handover.

### Freshly inspected current values

- Android Gradle file is `android/app/build.gradle.kts` (not `.gradle`).
- Android `namespace` and `applicationId` are both currently `org.traccar.client`.
- Android manifest app label is `Traccar Client`; its custom URL scheme is `org.traccar.client`.
- iOS `CFBundleDisplayName` is `Traccar Client`.
- iOS URL scheme is `org.traccar.client`.
- iOS background task identifier is `org.traccar.client.heartbeat`.
- iOS Xcode project still contains an inherited `DEVELOPMENT_TEAM` assignment and bundle ID `org.traccar.client.TraccarClient`.
- Flutter `pubspec.yaml` package name is `traccar_client`; description is `Traccar Client`.
- README still describes and links to the upstream Traccar Client product.

The iOS RunnerTests target uses a separate `com.example...` test bundle identifier; inspect and decide whether to align it, without confusing it with the app bundle identifier.

## 5. Firebase and signing boundary

The repository currently contains inherited upstream Firebase configuration:
- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`
- `lib/firebase_options.dart`

The Android app Gradle file applies Google Services and Firebase Crashlytics plugins. The iOS Xcode project includes the Google service plist as a build resource.

These files/configuration are associated with the original Traccar Client Firebase project (`traccar-client-app`) and must not be used for TRAKL Family. Do not invent replacement Firebase values, and do not leave the original Firebase project silently active in a distributable TRAKL Family build.

Next steps:
1. Inspect Firebase initialization and all Firebase-dependent code paths.
2. Determine a safe interim development configuration that does not accidentally initialize or ship against the upstream project.
3. Have the owner create/identify the TRAKL Family Firebase project and register the exact approved Android and iOS identifiers.
4. Replace the Android/iOS Firebase files and regenerate FlutterFire options from that project.
5. Verify push-token registration and message delivery independently.
6. Remove inherited Apple development-team assignments or replace them only when the owner's correct Apple team/signing setup is available. Do not guess a Team ID.
7. Inspect local Android signing references; do not commit keystores or `key.properties`.

Firebase client config identifiers/API keys are not equivalent to private service-account credentials, but the project association is still wrong and must be replaced.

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

## 7. Identity migration — initial implementation completed

Before edits, fetch current file contents/blob SHAs again and inspect all related references. Then implement the approved identity coherently:

1. `android/app/build.gradle.kts`: update `namespace` and `applicationId`.
2. Android manifest: update app label and custom URL scheme.
3. iOS `Info.plist`: update display name, custom URL scheme, and background task identifier to the new namespace plus `.heartbeat`.
4. iOS `project.pbxproj`: update Runner bundle ID and remove/neutralize inherited development-team assignments pending the owner's signing setup. Review test target identifiers separately.
5. Flutter `pubspec.yaml`: decide and implement the new Dart package name; search all `package:traccar_client/` imports and generated references before renaming.
6. Update README and remaining user-facing product identity.
7. Search the repository for inherited Traccar app identifiers, Firebase project references, URLs, analytics/crash reporting configuration, and branding. Separate upstream attribution/documentation from active app identity; do not indiscriminately replace every mention of Traccar.
8. Do not change Firebase configuration to fake values. Keep the Firebase-dependent build blocked or provide a deliberately designed safe development stub until TRAKL Family Firebase is configured.
9. Commit only to `trakl-production`.
10. Run Flutter dependency resolution, static analysis, and Android build when tooling/configuration permit. Report exact commands and results. Do not claim iOS build validation from a non-macOS environment.

## 8. Other confirmed / unconfirmed boundaries

- Initial Android/iOS/Flutter application identity migration has been committed; post-commit validation remains pending.
- No TRAKL Family Firebase project has been configured.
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

1. Verify the identity migration and Firebase isolation against the committed tree; resolve any remaining old app identifiers in active build configuration.
2. Run Flutter dependency resolution and static analysis; run an Android build if the available environment supports it.
3. Create/identify the TRAKL Family Firebase project and register the approved Android/iOS identifiers before re-enabling push or crash reporting.
4. Add the owner's correct Apple and Android signing setup only when available.
5. Update this handover with actual test results and any remaining blockers.

**Current immediate state:** namespace approved; identity migration pending; Firebase replacement and signing setup pending; inherited release and translation workflows removed; restricted Flutter analysis workflow configured but successful run not yet confirmed.


### Post-commit verification — 2026-12-16

- Re-fetched Android Gradle, Android manifest, iOS Info.plist, iOS Xcode project, pubspec, Flutter entry point, and handover from `trakl-production` after the identity commit.
- Confirmed the approved identifier is present in Android Gradle, Android manifest, iOS Info.plist, and iOS Runner/RunnerTests bundle settings.
- Confirmed no inherited `DEVELOPMENT_TEAM` assignment or Google service plist reference remains in the Xcode project.
- Confirmed the inherited Android Firebase JSON, iOS Firebase plist, FlutterFire options, Firebase CLI project map, and old Android MainActivity path all return HTTP 404 from the branch. New MainActivity is present at the approved Kotlin package path.
- Scanned all top-level Dart source files under `lib/` for old Dart package imports; all occurrences were migrated to `package:trakl_family/`.
- Confirmed `main.dart` no longer initializes Firebase, configures Crashlytics, or starts push registration. Push implementation remains dormant pending TRAKL Family Firebase setup.
- GitHub Actions API currently reports zero workflow runs for `trakl-production`; the analysis workflow is present, but no CI execution/result is available yet.
- Flutter dependency resolution, static analysis, and Android/iOS builds have not been executed in this session. Treat the identity changes as committed and source-checked, not build-validated.
