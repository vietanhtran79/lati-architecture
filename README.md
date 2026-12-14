# LATI — from idea to App Store, solo

![architecture](lati-architecture.svg)
*Public version. No endpoints, secrets, user data or unreleased strategy.*

## Problem
Organising a casual sports game means group chats, no-shows and no way to find players nearby.

## Vision
"Swipe sports, not faces": find a nearby game and join in one tap; build trust through reliability, not profiles.

## My role
Founder, product designer and engineer. I wrote the product spec, designed the UX, and built the iOS app, backend and web apps, using AI coding agents (Claude) with my own review. ~9% of commits in the repo are Claude-co-authored.

## Architecture (public level)
- iOS: SwiftUI (~78k lines, 209 files).
- Android: native Kotlin (Jetpack Compose) app on Google Play, same backend.
- Backend: Cloudflare Workers (TypeScript) + D1 (SQLite) with 223 versioned migrations.
- Realtime: Durable Objects per user hub and per geographic zone; WebSockets; Cloudflare Realtime SFU for voice calls.
- Web: Next.js admin dashboard, venue platform, landing site.
- Delivery: Turborepo/pnpm monorepo; GitHub Actions (staging/prod deploys, dependency scan, secret rotation); Sentry.
See `lati-architecture.svg`.

## Key decisions
1. Edge-first: Workers + D1 keep latency low and ops near zero for one engineer.
2. One Durable Object per user as the realtime hub (hibernation keeps idle cost down) instead of one per conversation — simpler fan-out for chat, typing, reads, game updates and calls.
3. Geo-sharded zones for pickup broadcast so busy cities don't share one hot object.
4. Trust-based reputation to reduce no-shows rather than profile browsing.

## Challenges
Real-time consistency across devices; App Store review; keeping a 200k-line codebase coherent while moving fast with AI agents — answered with tests (~215 backend test files), typechecks, CI and staged deploys.

## Outcomes (verified)
Live on the App Store since 2026-08-17 (v1.0.2 on 08-18) with regular updates, and on Google Play (https://play.google.com/store/apps/details?id=com.getlati.app); 3 web properties live (getlati.com, business.getlati.com). **No user or revenue numbers are published here because none are verified.**

## Lessons
Using the product myself (running real games in Melbourne) found more bugs than any spec: invite links, calling, voice memos, check-in and event photos all came from those runs.

## Next
Vietnam launch in 2027; venue/business platform.
