# zaylo-debug.keystore - test-only signing key

This keystore is committed on purpose. It is the one fixed key the Zaylo test
builds use, so every build installs straight over the previous one instead of
needing an uninstall each time.

It lives in a public repository, so its signing identity is public: anyone can
produce an APK that Android accepts as an update to these test builds. That is
acceptable for test builds and only for test builds.

## Rules

- This key must never sign anything shipped as a real release.
- A real release needs a new key, generated once, kept private (a CI secret or an
  offline keystore) and never committed here.
- Do not reuse this file for a real release because it already works. Switching
  from this key to a private one costs one uninstall on the phone, the same
  one-time uninstall that moving onto this key cost.

The passwords for this test key are in `keystore.properties`, committed beside
it. They are not secrets: the file is public and the key is public with it.
