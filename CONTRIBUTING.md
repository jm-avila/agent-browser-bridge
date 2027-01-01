# Contributing

- Keep it dependency-free: plain Node 18+ ESM, bash, no build step.
- Run `npm test` (`node --test test/`) and `npm run check` before sending a change. CI also runs shellcheck.
- Tests must use throwaway directories (`tmpDir()` in `test/helpers.mjs`) and pass `--prefix`/`--nm-dir` (and `--firefox-nm-dir` with `--firefox`) to the installers, with a temp `HOME`. Never touch `~/.tabpilot` or a real browser's native-messaging folder.
- One `extension/background.js` serves Chrome and Firefox. Gate Chromium-only APIs (`chrome.debugger`) behind `HAS_CDP` and give the `dom` engine a fallback; `tools/build-firefox.mjs` derives the Firefox manifest from `extension/manifest.json`, so edit only that one.
- Never commit a private key. Test fixtures may contain public keys only, and `extension/manifest.json` must not contain `"key"`.
- Back-compat matters: existing installs rely on `tabpilot`, `~/.tabpilot`, the `TABPILOT_*` variables and `com.tabpilot.bridge`. If you rename one, make install.sh migrate old installs and test it like `test/migrate.test.mjs`.
- If you change a message between the host and the extension, bump `PROTOCOL` in `host/protocol.mjs` and `extension/background.js`, and add an entry to `CHANGELOG.md`.
- Every bug fix gets a regression test that fails before the fix.
