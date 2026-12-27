---
name: exaspark-mobile
description: Build, share and release the Android app of an ExaSpark project. Use when the user wants an Android app or a phone version of their product, an APK to try on a phone, an install link for testers, an AAB for Google Play, another app name or icon, or an update for people on an old version, and when an Android build fails or the installed app behaves unlike the preview.
---

# Ship the Android app

An Expo app in the project (`apps/<name>`) that ExaSpark compiles, numbers and signs. The result is a link that installs it on a phone, or a bundle for Google Play. The app shares the backend, the accounts and the payments with the project's website. A project has one Android app, and there is no iPhone build.

**An APK talks to the live backend.** Building one first brings this version's migrations and functions to the live database, as publishing the website does. If nothing was published before, it also copies development's rows and accounts there, so delete what you made up for testing first. Build when the change is ready for real users. To try something earlier, use Expo on this computer.

## Start the app

- **No app yet:** let ExaSpark's Agent make it, with sign-in, navigation and updates already in place, then get the code.

  ```sh
  exaspark delegate "Add an Android app to this project: <what it does>" --wait
  exaspark pull
  ```

- **An Expo app you already have:** put it in `apps/<name>` with Expo SDK 58 and a committed `package-lock.json`. Read the backend's address from `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY`; every build sets them, and `exaspark env pull --out apps/<name>/.env.local` does here.

The starter opens with a list of its parts, titled "Components". While `app/index.tsx` still shows that list, there is no app yet: tell the user, and make the real first screen before you build. Its own `AGENTS.md`, `REGISTRY.md` and `docs/` say which part to use for what. What in them is not about this computer is in `references/project-files.md` of the `exaspark` skill.

Try it in its folder with `npx expo start`: press `w` for the browser, or scan the code with Expo Go on a phone.

## Build and share

1. Check that it type-checks and bundles. This takes about a minute. `<name>` is its folder in `apps/`. An app at the root takes no `--app`.

   ```sh
   exaspark push --json
   exaspark check --remote --app <name> --artifact <artifactId>
   ```

2. Set what people see under the icon. The icon is a 512 × 512 PNG, the name has up to 30 characters.

   ```sh
   exaspark android config --name "Fieldnotes" --icon ./icon.png
   ```

3. Build. The first one compiles everything and can take longer than the ten minutes a command waits. Later ones take a minute or two when only JavaScript changed. On the free plan the app opens with ExaSpark's launch screen.

   ```sh
   exaspark android build --artifact <artifactId> --timeout 3000 --json
   ```

4. Give the user the link. They open it on the phone and allow the browser to install apps. The link stays the same and installs the newest APK. Sharing an earlier release goes back to that one until the next APK is built.

   ```sh
   exaspark android share <releaseId>
   ```

`exaspark android status` lists the builds and what is shared. A project has one Android app, so `android build` needs neither `--app` nor `--new-app`.

## Keep installed versions working

People keep the version they have until they install another. The live database has to work for all of them: add columns, and do not rename or remove what an older version reads. `exaspark android config --minimum-version <code>` names the oldest version you support. Only a reminder inside the app acts on it. The starter has a place for one in `features/app-update.tsx`.

## Google Play

The owner uploads the app in the [Play Console](https://play.google.com/console), and ExaSpark submits nothing. Tell them at the start what Google asks for, because some of it takes weeks:

1. **A developer account** with a verified identity. A personal account made after November 13, 2023 needs a closed test first: at least 12 testers who stay in it for 14 days in a row.
2. **Only the permissions the app needs.** The starter asks for the camera, location, notifications, biometrics and billing, and every build adds `REQUEST_INSTALL_PACKAGES`. Put what the app does not use into `android.blockedPermissions` in `app.json`, and build a new APK. The last one always belongs there, because Google accepts it only in apps that are made to send or install others. It is what lets the app from your link update itself, so people open the link again for the next version.
3. **ExaSpark's signing key.** Google uses one of its own otherwise, and then the app from your link and the one from Google Play cannot replace each other. The owner downloads the key in ExaSpark under **Install & share**, **Advanced**, **Signing key backup**, and gives it to Google in Play App Signing before the first release to open testing or production.
4. **The bundle.** It is made from a release that has an APK, and needs a paid plan. Make it right after that APK: it also puts the functions of its release live again, over newer ones.

   ```sh
   exaspark android build --format aab --release <releaseId>
   exaspark android download <releaseId> --format aab --out ~/Downloads/app.aab
   ```

5. **The listing:** a description, the icon, a 1024 × 500 picture, at least two screenshots, and a privacy policy on the project's website. `exaspark android config --guide <file>` puts the description and the policy's address where the owner copies them in ExaSpark, from a file like `{"description": "…", "privacyUrl": "https://…"}`.
6. **The forms** for the content rating and for data safety. The second one wants the address where people delete their account: `https://builder.exaspark.ai/apps/<application ID>/delete-account`, with the application ID from `exaspark android status --json`. People also need a way inside the app, and the starter's `AccountActions` is one. Both call the function `delete-account` from the starter, so it has to be in the project and published.
7. **Google's own billing** for anything digital that is sold and used in the app. The starter does this with RevenueCat in `lib/iap.ts`. Stripe is for physical goods, for services, and for installs that do not come from Google Play.

## Rules

- ExaSpark sets the package name, the version number and the signing key. Leave the values in `app.json` as they are, and never add a key.
- Add packages with `npx expo install`. Native code of your own goes in `modules/<name>`, with its `android/` folder committed. It runs only in an installed build. Tell the user before they look for it in Expo Go or the browser.
- Everything named `EXPO_PUBLIC_*` can be read by anyone who has the app, and a build passes on only ExaSpark's own ones and the public key of RevenueCat. Write any other public setting into the code. Work that needs a key belongs in an Edge Function.
- A phone has no website behind it, so a path such as `/api/orders` leads nowhere. Call `supabase.functions.invoke("<slug>")`.

## When it fails

| What you see | What to do |
|---|---|
| `wait_timeout` | It is still building. `exaspark ops wait <operationId>` |
| The build failed | `exaspark ops get <operationId> --json` has the log in `events`. Fix the code, push, and build the new version |
| Refused for the app's native module | `modules/<name>/android` was not committed |
| `android_release_required` | An AAB needs a release that has an APK. Build the APK first |
| `android_artifact_exists` | That package is already there. Download it |
| `plan_upgrade_required` | An AAB needs a paid plan. Show the user the address in `next` |
| Works in the browser, fails on the phone | The phone uses the live backend: is the migration published, and the user signed up there? Then look for text outside `<Text>` and for web-only code |
| Google sign-in works in the browser only | Keep the starter's `/auth/callback` and `signInWithProvider`; the phone comes back through the app's own address |

## Without a terminal

`android_get`, `android_update` with the icon as a data URL, `android_build`, `operation_wait` and `android_share_set` do the same, and `checks_run` with `app` checks first. A finished package is downloaded with the command line or by opening the install link. The connection may leave them out: they are in the tool group `mobile`, and `https://builder.exaspark.ai/mcp/all` has every group.

Next: `exaspark-backend` for the tables and functions the app uses, and `exaspark-payments` for what it sells.

Every command of this skill: [references/commands.md](references/commands.md).
