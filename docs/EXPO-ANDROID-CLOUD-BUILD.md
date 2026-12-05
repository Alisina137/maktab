# MaktabLink Android cloud APK setup

The **mobile app** lives in `apps/mobile`. It is separate from the Next.js Netlify deployment and uses the same HTTPS Fastify API running on Render.

## Build profiles

- `preview`: internally distributed Android `.apk` for school-role device testing.
- `production`: Android `.aab` for a later reviewed Google Play release; **not** automatic publication.
- Keep `apps/mobile/eas.json` inside the mobile directory because this is a pnpm monorepo.
- Expo account owner is `alisina137`; **`expo.extra.eas.projectId` is not created yet**. Do not fabricate one.

## One-time project initialization (cloud-hosted terminal)

1. In GitHub's **Code → Codespaces**, create a codespace from `main` after merging this setup. This executes on GitHub's cloud machine, not your laptop. Usage/quotas may apply.
2. In the Codespaces terminal, from repository root:

   ```bash
   npm install -g pnpm@12.5.1
   pnpm install --frozen-lockfile
   cd apps/mobile
   npx eas-cli@latest login
   npx eas-cli@latest init
   ```

   Sign in to the **alisina137** Expo account. `eas init` creates/links the project and writes its **real ID** into `apps/mobile/app.json` (`expo.extra.eas.projectId`).
3. Commit the resulting `app.json` update and push to GitHub `main` (or create a PR). Do not commit access tokens or secret environment variables.
4. In Expo project **Environment variables**, create for **preview**:

   - `EXPO_PUBLIC_API_URL=https://YOUR-REAL-RENDER-API.onrender.com` (no trailing slash)

   Use the actual live Render URL; verify `/health` and `/ready`. This value is *public*: never put Neon passwords or provisioning keys in `EXPO_PUBLIC_*`.
5. First signed test build, from `apps/mobile` in the Codespace:

   ```bash
   npx eas-cli@latest build --platform android --profile preview
   ```

   Follow the Android signing credential prompts, allowing EAS to generate and securely manage the keystore if this is the first build. Use the generated Expo build page to download/install the APK on a physical Android device.

## Subsequent builds directly from GitHub

After the **first successful Android EAS build**, connect your GitHub account/repo in the Expo project's GitHub settings. Set **Base directory** to `apps/mobile` (not the monorepo root). Under **Builds → Build from GitHub**, choose `main`, `Android`, `preview`. This is the documented supported GitHub build flow; the first setup/build still requires a terminal.

## Readiness boundary

Verify teacher, student and parent authentication; session isolation; account switching/sign-out; language/RTL; attendance writes; homework/results; network recovery and cache; real-device permissions and push. Remote push additionally requires correct EAS project ID and Android FCM credentials. A successful APK build does **not** establish unrestricted production readiness. Never test with real student records before pilot access/safety acceptance.

References: https://docs.expo.dev/build/building-from-github/ and https://docs.expo.dev/build-reference/build-with-monorepos/
