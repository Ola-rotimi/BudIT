# Releasing BudIT

A checklist for every store build. Run the commands from the project root.

## 1. Check the code

```sh
npm run check   # typecheck, lint and expo-doctor
npm run audit   # known vulnerabilities in app dependencies (high and above)
```

Fix anything `check` reports before building. For `audit`, look at where each advisory comes from:
issues in build-time tools (for example `minimatch` or `picomatch`, used by Metro and Babel) don't
ship inside the app. Don't run `npm audit fix --force`: it can install versions that don't match
the Expo SDK. Use `npx expo install --fix` instead, and wait for an SDK patch release when needed.

## 2. Keys live in Expo, not in files

The RevenueCat SDK keys are read from `EXPO_PUBLIC_REVENUECAT_IOS_KEY` and
`EXPO_PUBLIC_REVENUECAT_ANDROID_KEY`. Locally they come from `.env` (never committed). For cloud
builds, store them as Expo environment variables so no build depends on someone's laptop:

```sh
npx eas-cli@latest env:create --environment production --name EXPO_PUBLIC_REVENUECAT_IOS_KEY --value appl_... --visibility sensitive
npx eas-cli@latest env:create --environment production --name EXPO_PUBLIC_REVENUECAT_ANDROID_KEY --value goog_... --visibility sensitive
```

Repeat with `--environment preview`. The `development` environment uses RevenueCat's Test Store
key instead, and that key must never be added to `preview` or `production`. Each build profile in
`eas.json` names its environment, so `eas build --profile production` picks up the production keys.
To work locally with the same values: `npx eas-cli@latest env:pull --environment development`.

`EXPO_PUBLIC_` values are compiled into the app, which is fine for these *public* SDK keys. Never
give a secret key (RevenueCat secret API key, signing keys) an `EXPO_PUBLIC_` name.

## 3. Build

```sh
npx eas-cli@latest build --profile production --platform all
npx eas-cli@latest submit --profile production --platform all
```

Use `--profile development` for a development build: it's needed to test the home-screen widget,
Face ID / fingerprint unlock and database encryption, which Expo Go can't run.

## 4. Over-the-air updates

JavaScript-only changes (screens, text, translations, fixes, the `EXPO_PUBLIC_` keys) can reach
installed apps without a store build. Each build profile in `eas.json` has a channel: `preview`
builds listen on `preview`, `production` builds (Play and App Store) on `production`.
Development builds ignore channels.

```sh
npx eas-cli@latest update --channel production --environment production --message "What changed"
```

- `--environment` is required: it decides which Expo environment variables (the RevenueCat keys)
  are compiled into the update. `.env` is not used.
- Apps download an update in the background and run it on the next launch after that.
- `runtimeVersion` uses the `fingerprint` policy, so an update only reaches builds with the same
  native code. Adding or upgrading a library with native code, or changing native settings in
  `app.json`, needs a new store build. To check whether a build can still take updates:
  `npx eas-cli@latest fingerprint:compare --build-id <build id>`.
- Publish to `preview` first and try it on a preview build before publishing to `production`.
- Store rules still apply: an update may fix and improve the app, but not change what it is.

### Code signing (not set up yet)

Updates are currently trusted because they come from Expo over HTTPS. For stronger protection,
turn on end-to-end code signing, so the app only runs updates signed with your own private key:

```sh
npx expo-updates codesigning:generate --key-output-directory keys --certificate-output-directory certs --certificate-validity-duration-years 10 --certificate-common-name "BudIT"
npx expo-updates codesigning:configure --certificate-input-directory certs --key-input-directory keys
npx eas-cli@latest update --private-key-path keys/private-key.pem
```

- `keys/` is git-ignored. Keep the private key in a password manager; if it's lost, signed updates
  can't be published to existing installs.
- Commit `certs/certificate.pem` and make a new store build so it's embedded in the app. Builds
  without the certificate keep accepting unsigned updates.
- Expo Update code signing needs an Expo Production or Enterprise plan.

## 5. Before submitting

- Version and build number bumped (`autoIncrement` handles the build number).
- Privacy policy (`docs/privacy-policy.html`) still matches what the app does.
- The 7-day free trial is set on both subscriptions in App Store Connect and Google Play.
- Test a restore from a backup made by the previous version.
