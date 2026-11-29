# BLOCK MASTER — Project Roadmap

## Project source of truth
- Android-native work: `migration/native-android-kotlin`
- Current feature branch: `feature/infinite-level-mode`
- Existing web/PWA source remains separate and is not the Android-native target.
- Do not merge feature work into `main` until build and review pass.

## Product constraints
- Keep the Classic mode independent and unchanged.
- Keep the board at 8×8 and preserve current block proportions and visual style.
- Use Kotlin + Android Canvas; no Capacitor and no WebView in the native app.
- Preserve smooth touch interaction and avoid heavy work inside the frame/draw loop.
- Store Classic best score separately from Levels progress.

## LEVEL MODE — agreed design
- Add a home screen with CLASSIC and LEVELS.
- Add a level-selection screen with locked/unlocked states and a Continue action.
- Infinite, deterministic level definitions generated from the level number.
- Hybrid objectives: score targets, line clears, combo clears, and move-limited score goals.
- Increase difficulty gradually after each group of 10 levels; never make a stage impossible.
- Award 1–3 stars based on completion quality and grant progression rewards.
- Persist unlocked level, completed level, stars per level, and level rewards locally.

## Delivery sequence
1. [x] Create a tracking issue for LEVEL MODE.
2. [x] Create an isolated feature branch from the native Kotlin branch.
3. [ ] Implement level rules and progression state.
4. [ ] Integrate HOME, LEVEL SELECT, LEVEL GAME, and RESULT screens.
5. [ ] Keep Classic scoring and save data isolated.
6. [ ] Add tests for objective generation, progression, stars, and persistence.
7. [ ] Run GitHub Actions and produce the native APK.
8. [ ] Review the APK on an Android device, including touch handling and performance.
9. [ ] Update `handoff.md` with exact completed work and remaining issues.
10. [ ] Open a pull request into `migration/native-android-kotlin`; do not merge automatically.

## Tracking
- Main task: https://github.com/a89785285-dev/Cxcc/issues/4
- Feature branch: `feature/infinite-level-mode`

## Verification policy
A workflow configuration is not proof of a successful build. Mark the APK step complete only after GitHub Actions reports success and the artifact is present. Mark device testing complete only after a real-device test.
