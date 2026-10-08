---
title: Kizuna Sync
eyebrow: Offline-first sync for Supabase
role: Founder, product and systems architecture
summary: Kizuna Sync gives a Supabase app a local SQLite database and a durable outbox on each device, and installs a readable SQL pack in the project you already own, so screens keep reading and writing offline while Postgres and row-level security still judge every queued write once the device reconnects.
seoTitle: Kizuna Sync, offline-first sync for Supabase
seoDescription: Kizuna Sync keeps a local SQLite copy of the rows each user may pull, queues writes offline and pushes them to your own Supabase project, where Postgres and row-level security decide each one. No Kizuna service sits in the data path.
highlights:
  - One Rust engine runs behind the browser, Node, Bun, Expo, React Native, Swift and Kotlin clients, reached through WebAssembly, N-API and UniFFI.
  - The CLI installs a kizunasync schema, five RPCs and two triggers per synced table. Your rows keep their columns and your policies stay the ones you wrote.
  - Published on 7 October 2026 as an alpha. The engine, clients and CLI are Apache-2.0, and the SQL pack is PolyForm Shield 1.0.0.
---

[Kizuna Sync](https://kizunasync.com/) keeps a Supabase app usable without a network. Each device holds a local SQLite database with a copy of the rows its user is allowed to pull, every screen reads from that copy, and every insert, update or delete commits locally together with an outbox record, so the change is on screen at once and waits in the outbox until the device reaches the project again. There a push RPC replays the queued mutations under the user's own session, and Postgres answers each one with a verdict, applied or rejected, which the app can show.

The server half is a SQL pack that `npx kizunasync init` installs into the Supabase project you already own, with a `kizunasync` schema for the change log and ledgers, five public RPCs and two triggers on each table you register. Your rows keep their columns, your row-level security policies stay the ones you wrote, and the pack never needs the service-role key. Changes are numbered when their transaction commits, so a pull never moves past a write that is still in flight, and conflicts resolve per column, so two devices that edit different fields of the same row both keep their edits. Files travel on a separate queue through Supabase Storage, and uploads above 6 MiB resume in 6 MiB chunks.

One Rust engine sits behind every client. The browser runs it as WebAssembly in a worker, Node and Bun load it through N-API, and React Native, Swift and Kotlin reach it through UniFFI, with packages on npm, Swift Package Manager and Maven Central. The project is in alpha, and its status page lists twelve open limitations, among them a local query subset that does not fall back to the network and incomplete evidence on physical devices.

Source: [github.com/kizunasync/kizunasync](https://github.com/kizunasync/kizunasync).
