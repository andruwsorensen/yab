# Personal Dev update, December 1, 2026

The Dev checkout was 22 upstream commits behind, with four personal commits.
`andruw/upstream-sync-2026-12-01` starts at `c2b7640`, the existing
`andruw/apple-passwords-focus` tip, and merges upstream `662c960` without
conflicts. All four personal commits remain ancestors of this update.
The original autofill and credential-isolation branches stay at their existing
tips. Review this update in a separate PR against `andruw/apple-passwords-focus`.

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
swift test --jobs 4 --no-parallel --filter 'PasswordAutofillTests|ManagerVaultTests|ApplePasswordsTests|AddressTests|DayThreadsTests|MemorySearchTests|PromisesTests|DownloadRequestTests|DownloadPipelineTests|GeminiDefaultTests|GeminiRunnerTests|GeminiToolErrorTests|ThreadFormAnchorTests|AutomaticPiPEntryTests|FullscreenPiPDepartureTests|AIUseTests|AppleModelAccessTests'
git diff --check c2b7640..HEAD
./design-check --base c2b7640
node --check Resources/PageScripts/forms.js
YAB_SIGN_IDENTITY=- YAB_APP_CACHE=0 YAB_JOBS=4 ./build.sh
```

The isolation check uses disposable bundles and never opens the keychain.
The selected Swift suites cover your autofill patch and the upstream areas that
changed; they use test fixtures rather than real Apple Passwords authentication.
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
- Focused Swift regression run and Dev build: results pending.

Practice: run `git show --stat 662c960` to inspect one upstream fix without
changing any files.
