# XTRIO MOVIES

Starter project for a Firebase-backed movie catalogue with user and admin pages. RapidAPI integration is prepared as a secure Cloud Functions proxy, but the provider-specific endpoints and response mapping must be configured from your subscribed API documentation.

## Important limitations
- This ZIP is a starter implementation, not a deployed production streaming service.
- RapidAPI provider, endpoint paths, query parameter names, response fields, and playback rights are unknown until you provide the API documentation.
- A RapidAPI subscription does not automatically grant rights to stream every title.
- The browser player supports only compatible, authorized sources. HLS/DASH or DRM may require a provider-specific player and authorization flow.
- Premium payment verification is not implemented; do not manually trust a client-side membership field in production.

## 1. Firebase setup
1. Create/open your Firebase project.
2. Enable Email/Password Authentication.
3. Create Firestore.
4. Register a Web App and copy its config into `js/firebase-config.js`.
5. Install Firebase CLI and run `firebase login`.
6. Run `firebase use --add` and select your project.
7. Publish rules: `firebase deploy --only firestore:rules,storage`.
8. Deploy hosting and functions after configuring secrets.

## 2. Configure RapidAPI securely
From your RapidAPI subscribed API page, collect the API host and exact documented endpoints. Do not put the API key in frontend files.

From the project root:
```bash
firebase functions:secrets:set RAPIDAPI_KEY
```
Paste the key when prompted. Then configure the non-secret endpoint values in `functions/.env.YOUR_PROJECT_ID`:
```env
RAPIDAPI_HOST=your-api-host.p.rapidapi.com
RAPIDAPI_SEARCH_PATH=/documented/search/path
RAPIDAPI_STREAM_PATH=/documented/stream/path
```
Use the actual host and paths shown by your provider. The example values above are placeholders. The current functions send `query` for search and `id` for streaming lookup; adapt those parameters and the response mapping to the provider's docs before use.

Install and deploy:
```bash
cd functions
npm install
cd ..
firebase deploy --only functions
```
If Firebase prompts for billing/Blaze plan, review Firebase pricing before enabling it.

## 3. Create the first administrator
The admin page requires a Firebase custom claim `admin: true`. Do not add a public "make me admin" button.
Use a trusted one-time administrative process, such as a secured local Admin SDK script run by the project owner, to set the initial custom claim. Never expose service-account credentials in this website or GitHub.
After setting the claim, sign out and sign in again, then refresh the ID token.

Example trusted server-side Admin SDK operation (run only in a secure owner-controlled environment):
```js
await admin.auth().setCustomUserClaims("TARGET_FIREBASE_UID", { admin: true });
```

## 4. Run locally
Serve the project using a local static server (not by opening the HTML file directly), for example:
```bash
python -m http.server 8000
```
Open http://localhost:8000. Configure Firebase Authentication authorized domains to include localhost for local testing.

## 5. GitHub
Do not commit `.env` files, RapidAPI keys, service-account JSON, or other secrets. Commit the source code and rules only.

## 6. Before production
- Adapt RapidAPI request and response schema to actual provider documentation.
- Verify the provider has rights to distribute the specific video content.
- Implement signed playback URLs/tokens if required by provider.
- Implement server-verified subscription entitlements and payment webhooks.
- Add App Check, rate limits, logging, monitoring, and security review.
- Test all Firestore rules with the Firebase Emulator Suite.


## YouTube138 RapidAPI endpoint configured
The supplied request identifies:
- Host: `youtube138.p.rapidapi.com`
- Method: `POST`
- Path: `/channel/videos/`
- Function: `getChannelVideos` (Firebase callable function)

The function accepts:
```json
{
  "id": "YOUR_YOUTUBE_CHANNEL_ID",
  "filter": "videos_latest",
  "cursor": "",
  "hl": "en",
  "gl": "US"
}
```
The channel ID must be a real channel ID. Supported filters in this starter are `videos_latest`, `videos_popular`, and `videos_oldest`; confirm the exact accepted values against your RapidAPI endpoint documentation.

Set the new, rotated RapidAPI key as a Firebase secret:
```bash
firebase functions:secrets:set RAPIDAPI_KEY
```
Then deploy:
```bash
cd functions
npm install
cd ..
firebase deploy --only functions
```

Example client call after Firebase is initialized:
```js
import { getFunctions, httpsCallable } from
  "https://www.gstatic.com/firebasejs/10.14.1/firebase-functions.js";

const functions = getFunctions();
const getChannelVideos = httpsCallable(functions, "getChannelVideos");
const result = await getChannelVideos({
  id: "YOUR_YOUTUBE_CHANNEL_ID",
  filter: "videos_latest",
  cursor: "",
  hl: "en",
  gl: "US"
});
console.log(result.data);
```

This endpoint returns channel video information. It does not establish ownership, licensing, or a direct movie playback URL. Only use videos you are authorized to distribute, and do not treat YouTube watch-page URLs as direct video streams.
