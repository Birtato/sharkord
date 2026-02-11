# Mobile App — Server Integration Plan

This document outlines the changes needed to build a mobile app that connects to Sharkord servers, covering both server-side modifications and the mobile client architecture.

---

## Server-Side Changes

### 1. Token Refresh Endpoint

The current JWT expires after 24 hours (`apps/server/src/http/login.ts:126`). Mobile apps need longer-lived sessions without forcing re-authentication.

- Add `POST /refresh` HTTP endpoint
- Accept a valid (non-expired) JWT in the request body or `Authorization` header
- Return a new JWT with a fresh 24h expiry
- Optionally support a longer-lived refresh token stored per-device

### 2. Push Notification Support

Mobile users need to receive notifications when the app is backgrounded or closed.

- Add a `deviceTokens` table to the database schema (`apps/server/src/db/schema.ts`):
  - `id`, `userId`, `token`, `platform` (apns | fcm), `createdAt`, `updatedAt`
- Add `POST /register-device` HTTP endpoint to register APNs/FCM tokens
- Add `DELETE /register-device` endpoint to unregister on logout
- Hook into the pubsub system (`apps/server/src/utils/pubsub.ts`) to send push notifications on:
  - New messages in channels the user has access to
  - Direct mentions
  - User kicked/banned
  - Voice channel activity (optional)
- Add a notification preferences table or column so users can mute specific channels

### 3. CORS and HTTP Header Handling

The HTTP server (`apps/server/src/http/index.ts`) only sets CORS headers on `OPTIONS` requests.

- Add `Access-Control-Allow-Origin` headers to all HTTP responses (not just `OPTIONS`)
- Support a configurable allowed-origins list in `config.ini` for mobile web-view or Capacitor-based clients
- Ensure `Content-Type` and `Authorization` are included in `Access-Control-Allow-Headers`

### 4. Message Pagination Optimization

Verify and improve the `messages.get` tRPC router for mobile scroll performance.

- Confirm cursor-based pagination is supported (not just offset-based)
- Add a `before` / `after` cursor parameter if not already present
- Limit default page size to a mobile-friendly value (e.g., 30 messages)
- Return a `hasMore` flag to support infinite scroll

### 5. Connection State Recovery

Mobile connections drop frequently (network switches, backgrounding, etc.).

- Add session resumption support to the WebSocket handler (`apps/server/src/utils/wss.ts`):
  - Assign a `sessionId` on `joinServer`
  - On reconnection with a valid `sessionId`, skip the full state re-fetch
  - Send only events that were missed since disconnection (or since a timestamp)
- Add a `lastEventTimestamp` field to track where the client left off
- Fallback to full `joinServer` re-fetch if the session has expired or too many events were missed

### 6. Server Info Endpoint Enhancement

The `GET /info` endpoint (`apps/server/src/http/info.ts`) should return additional metadata useful for mobile clients.

- Add `maxFileSize`, `allowedFileTypes`, and `storageUploadEnabled` to the `/info` response
- Include `webrtcEnabled` flag so the mobile app knows whether to show voice UI
- Include `minClientVersion` field for enforcing mobile app update requirements

### 7. File Upload Improvements

The current upload handler (`apps/server/src/http/upload.ts`) streams raw body data.

- Add support for `multipart/form-data` uploads (standard on mobile)
- Add image thumbnail generation for photo attachments
- Return `width` and `height` metadata for image files so the mobile client can pre-size image containers
- Add upload progress support via chunked transfer or tus protocol (optional)

---

## Mobile Client Architecture (React Native)

### 8. Project Scaffolding

- Create `apps/mobile/` in the monorepo using React Native (Expo or bare workflow)
- Configure the workspace in the root `package.json` to include `apps/mobile`
- Set up path aliases to import from `@sharkord/shared`

### 9. tRPC Client Setup

Replicate the WebSocket tRPC client from `apps/client/src/lib/trpc.ts` for React Native.

- Use `@trpc/client` with `wsLink` (same as web)
- Store the JWT token in secure storage (`expo-secure-store` or `react-native-keychain`) instead of `sessionStorage`
- Handle WebSocket reconnection with exponential backoff for mobile network conditions
- Pass the token via `connectionParams` on the WebSocket handshake

### 10. Shared State Management

Reuse Redux slices from the web client.

- Extract Redux feature slices from `apps/client/src/features/` into a shared package (`packages/client-state/`) or import directly
- Slices to share: `server`, `app`, `dialogs`
- Adapt UI-specific slices (e.g., `server-screens`) for mobile navigation patterns

### 11. Core Screens

Build the following screens for the initial release:

- **Connect Screen** — Server address input, login form (identity/password/invite)
- **Server List Screen** — List of saved servers with connection status
- **Channel List Screen** — Sidebar/drawer with text and voice channels grouped by category
- **Message Screen** — Message list with infinite scroll, send bar, file attachments, reactions
- **Voice Channel Screen** — Join/leave, mute/unmute, speaker list, WebRTC controls
- **User Profile Screen** — Avatar, bio, roles, ban/kick actions (if permitted)
- **Settings Screen** — Server settings, user settings, notification preferences

### 12. Voice/Video (WebRTC)

Integrate mediasoup for voice and video communication.

- Use `react-native-webrtc` as the WebRTC provider
- Use `mediasoup-client` with the RN WebRTC adapter
- Implement the full voice flow:
  1. `voice.join(channelId)` — get router RTP capabilities
  2. `voice.createProducerTransport()` — set up send transport
  3. `voice.connectProducerTransport(dtlsParameters)` — DTLS handshake
  4. `voice.produce(transportId, kind, rtpParameters)` — start sending audio/video
  5. Subscribe to `VOICE_NEW_PRODUCER` events to consume other users' streams
- Handle background audio (keep voice alive when app is backgrounded)
- Implement call-kit integration on iOS for incoming voice activity (optional)

### 13. Push Notification Client

- Register for push notifications on app startup (APNs on iOS, FCM on Android)
- Send the device token to the server via `POST /register-device`
- Handle notification tap to deep-link into the correct channel/message
- Unregister the token on logout via `DELETE /register-device`

### 14. Offline Support and Caching

- Cache the last-fetched channel list, user list, and recent messages locally
- Use SQLite or MMKV for local persistence
- On reconnection, fetch only new/changed data (depends on server-side session recovery from item 5)
- Show cached messages immediately while fetching updates in the background

### 15. Mobile-Specific UX

- Swipe gestures for channel sidebar (drawer navigation)
- Long-press context menus for messages (edit, delete, react, copy)
- Haptic feedback on send/react
- Adaptive image loading (thumbnails first, full resolution on tap)
- Keyboard-aware message input that adjusts for on-screen keyboards
- Pull-to-refresh for channel and message lists

---

## Implementation Order

| Phase | Items | Goal |
|-------|-------|------|
| **Phase 1** | 1, 3, 6, 8, 9 | Server prep + mobile project scaffold with auth |
| **Phase 2** | 4, 10, 11 | Core messaging (channels, messages, state) |
| **Phase 3** | 7, 14, 15 | File handling, caching, mobile UX polish |
| **Phase 4** | 2, 13 | Push notifications |
| **Phase 5** | 5, 12 | Voice/video + connection recovery |
