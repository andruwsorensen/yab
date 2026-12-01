# Personal Dev update, December 1, 2026

The Dev checkout was 22 upstream commits behind, with four personal commits.
`andruw/upstream-sync-2026-12-01` starts at `c2b7640`, the existing
`andruw/apple-passwords-focus` tip, and merges upstream `662c960` without
conflicts. All four personal commits remain ancestors of this update.
The update is tracked in [PR #2](https://github.com/andruwsorensen/yab/pull/2),
against `andruw/apple-passwords-focus`. The user authorized merging that PR after
the checks. The original autofill tip `c2b7640` remains in the preserved history;
the credential-isolation branch stays at its existing tip.

The upstream changes include Gemini recovery and model-selection fixes,
Illustrator download names, address and date parsing, memory-search locations,
settings row identities, compiler fixes, and Chromium privacy preferences.
This is a source update to upstream main, not a claim that the checkout matches
the latest published release. Upstream's `VERSION` remains `0.47.19`.

## Inspect the update

From this source checkout:

```sh
git status --short --branch
git rev-list --left-right --count HEAD...upstream/main
git merge-base --is-ancestor c2b7640 HEAD
git log --oneline c2b7640..HEAD
git diff --stat andruw/apple-passwords-focus...HEAD
```

The two counts are commits unique to your branch and commits you are behind.
Zero in the second column means this branch contains the fetched upstream tip.
`merge-base --is-ancestor` exits successfully when the old personal history is
still included. A merge preserves both histories rather than rewriting your
personal commits. Fetch again before using these commands for a future update.

## Checks and build

From the enclosing workspace:

```sh
python3 scripts/test-dev-isolation.py
cd dev
swift test --jobs 4 --no-parallel --filter 'PasswordAutofillTests|ManagerVaultTests|ApplePasswordsTests'
YAB_PROBE=yab-sync-upstream-20261201 swift test --skip-build --jobs 4 --no-parallel --filter 'AddressTests|DayThreadsTests|MemorySearchTests|PromisesTests|DownloadRequestTests|DownloadPipelineTests|GeminiDefaultTests|GeminiRunnerTests|GeminiToolErrorTests|ThreadFormAnchorTests|AutomaticPiPEntryTests|FullscreenPiPDepartureTests|AIUseTests|AppleModelAccessTests'
swift test --skip-build --jobs 4 --no-parallel --filter 'AutomaticPiPEntryTests|FullscreenPiPDepartureTests'
git diff --check c2b7640..HEAD
./design-check --base c2b7640
node --check Resources/PageScripts/forms.js
# When ready to use Dev again:
YAB_SIGN_IDENTITY=- YAB_APP_CACHE=0 YAB_JOBS=4 ./build.sh
```

The isolation check uses disposable bundles and never opens the keychain.
The selected Swift suites cover your autofill patch and the upstream areas that
changed; they use test fixtures rather than real Apple Passwords authentication.
`--skip-build` reuses the successfully compiled tests. `YAB_PROBE` gives the
upstream run its own test profile; the final command repeats only its failing
picture-in-picture suites in the default test profile.
The build produces the separate WebKit-based Dev app through the existing
`build` link to `~/Applications/yab-development-build`. Chromium source changes
are included in Git but this default build does not build the CEF helper.
Regular Yab and its profile are outside this update.

Real Apple Passwords and Touch ID remain blocked by the missing managed browser
entitlement. See [the autofill guide](personal-autofill.md). Do not mark that
scenario verified just because automated tests or the Dev build pass.

## Verification results

- Merge: no conflicts; upstream `662c960` is included, with all personal history.
- Credential isolation: both identities and all seven service namespaces passed.
- Design, whitespace and form-script syntax checks passed.
- Swift app and test-module compilation passed on macOS 27.2.
- Autofill/password-manager regression run: all 82 tests in three suites passed.
- Upstream regression run: two MailCore tests passed; the FastTests run executed
  193 tests in 15 suites and reported 18 issues in `AutomaticPiPEntryTests` and
  `FullscreenPiPDepartureTests`. The other 13 FastTests suites passed.
  Failures included `__policy.resolve` being null in the WebKit fixture and
  unexpected picture-in-picture request counts. These PiP source/test files
  are byte-identical to upstream `662c960`; no separate pristine-upstream run
  was performed, so the cause is not established.
- Default-profile PiP retry: 33 tests in the same two suites reported the same
  18 issues. The failures are not limited to the named test profile. These
  failures remain unresolved; this update is not a fully passing validation.
- Dev app rebuild and launch: deferred at the user's request to keep this a
  source update while Dev is not in use. The existing app bundle is older than
  the updated checkout; build it before testing the new source in the app.

Practice: run `git show --stat 662c960` to inspect one upstream fix without
changing any files.
