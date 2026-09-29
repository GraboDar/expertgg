# expertgg ("Simplified 3")

KNU 2026-3 course project: an esports match-betting app. Django REST API backend (`backend/`, app `betting`) + React Native Android app (`mobile/`, display name **Grabovskaya**). Repo: `git@gitlab.com:daria.grabovskaya/expertgg.git`, branch `main`.

Course project, not a production product — correctness/completeness on what's asked matters more than polish beyond it.

## Architecture

- **Backend**: Django 6 + DRF, custom `User` model (`AbstractUser` + `balance`), token auth (`rest_framework.authtoken`). Endpoints: `auth/login/`, `auth/logout/`, `matches/`, `leaderboard/`, `bets/` (read-only). SQLite DB. No self-serve registration — users are created only via Django admin or management commands; this is deliberate, not a gap to fill.
- **Mobile**: RN 0.87.1 (New Architecture), React Navigation v7. Screens: SignIn, Play, History, Leaderboard, Account. Node **22** required (`nvm use 22` — system default is 20.11.0, which crashes Metro's bundler with `util.styleText is not a function`; if `detox build` fails that way after switching Node, also run `cd mobile/android && ./gradlew --stop` to clear a stale Gradle daemon that cached the old `PATH`).

## Testing — three independent layers, all report to Qase (project code `EE`)

Every automated test in all three layers below **must** be tagged with a real, already-existing Qase case ID before it ever runs with `QASE_MODE=testops`. Both `qase-pytest` and `jest-qase-reporter` auto-create a duplicate case *and* a suite tree mirroring the file/describe path for any untagged test, on every single run — this happened twice in this project and needed manual cleanup both times. Use the `qase-manager` subagent (see below) to create/find the right case ID before tagging a new test.

1. **Backend API tests** — `backend/betting/tests.py`, Django REST `APITestCase`. Run with `pytest betting/tests.py` from `backend/` (NOT `manage.py test` — `pytest.ini` sets `DJANGO_SETTINGS_MODULE`, and only pytest understands `@qase.id(N)` from `qase.pytest`). Report to Qase locally: `./run_tests_qase.sh`.
2. **Mobile unit tests** — `mobile/src/**/__tests__/*.test.tsx`, `mobile/__tests__/App.test.tsx`, Jest. Every test wrapped in `qase(id, title)` from `jest-qase-reporter/jest`. Run: `npx jest` (plain) or `npm run test:qase` (reports to Qase).
3. **Mobile e2e** — `mobile/e2e/`, Detox, Page Object Model (`pages/*.js` + `auth-flow.e2e.js`). Needs Android emulator `Pixel_4_API_35_rootable`, `ANDROID_SDK_ROOT`/`ANDROID_HOME` exported in the same shell invocation as the command, and `adb uninstall com.expertgg.mobile{,.test}` before each run (Detox doesn't reliably reinstall a stale test APK). Run: `npm run e2e:test` (local) / `npm run e2e:test:qase` (reports to Qase).

**Qase suite structure** (top-level suite → flat feature sub-suites, never mirroring file paths): `LogIn`/`Play`/`History`/`Ledearboard`/`Account` (manual e2e-covered cases) · `Unit tests` → `API client`/`Validation`/`Auth context`/`Sign In screen`/`App` · `API tests` → `User model`/`Match model`/`Bet model`/`Login`/`Logout`/`Matches endpoint`/`Leaderboard endpoint`/`Bets endpoint`. Every case needs `preconditions` + `steps` (`action`/`data`/`expected_result`, concrete values — not just a title) + `layer` (Unit/API/E2E) + `severity`/`priority`.

## CI/CD

`.gitlab-ci.yml` — two jobs on GitLab.com's **shared runners** (`backend-api-tests`, `mobile-unit-tests`), running on every commit to `main`, reporting to Qase as `CI backend-api-autotest: <sha>` / `CI mobile-unit-autotest: <sha>`. Requires a masked+protected `QASE_TESTOPS_API_TOKEN` CI/CD variable (Settings → CI/CD → Variables) — without it the jobs still run/gate normally, they just skip Qase reporting. Detox e2e is deliberately **not** in CI — needs an Android emulator with KVM, unavailable on shared runners; stays manual/local only.

## Deployment

Backend was deployed to a cloud server (Ubuntu 24.04, gunicorn under systemd on port 80) during the course; **that server was destroyed after the project was handed in**, so there is no live environment any more — run the backend locally (see README.md). `PRODUCTION_API_URL` in `mobile/src/config/index.ts` still holds the old address by the user's decision, so a plain release APK has nothing to talk to: build with `EXPERTGG_API_URL` pointing at a local backend if a working APK is needed.

## Subagents (`.claude/agents/`)

- **`qa-test-writer`** — writes/expands tests for all three layers above, following the tagging conventions.
- **`code-reviewer`** — read-only review for bugs/security/complexity, Django + RN/TS aware.
- **`qase-manager`** — creates/reorganizes Qase cases and suites, keeps the flat feature-based structure, prevents the auto-creation-clutter trap described above.
