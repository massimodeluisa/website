---
title: "Kizuna Sync: offline-first sync for Supabase"
date: 2026-10-07
category: tech
excerpt: On 7 October I published Kizuna Sync, an open-source alpha that gives a Supabase app a local SQLite database on every device and installs a readable SQL pack in the project you already own, so screens keep working offline while Postgres and row-level security still judge every queued write.
readingTime: 13
cover: /journal/2026-10-07/kizuna-sync-og.webp
coverAlt: Kizuna Sync diagram with three devices, one of them offline, syncing through Kizuna Sync into a Supabase project
---

On 7 October I published [Kizuna Sync](https://kizunasync.com/) as an open-source alpha, a library that gives a Supabase app a local SQLite database on every device and installs a readable SQL pack in the Supabase project you already own, so that screens keep reading and writing while the network is gone and every write queued in the meantime still has to get past Postgres and row-level security once the device reconnects.

I built it because offline is the feature the Supabase apps I work on keep asking for and Supabase does not provide, since its client libraries send every query over HTTP to the project and have nothing to answer from once the connection drops, while the projects that fill the gap either run a sync service of their own between the app and the database or leave the server half of the protocol for you to write. Kizuna Sync takes a third route, in which the whole server side is SQL that lives in your project and runs under your policies, and no service operated by me or by anyone else sits in the path of your data, a constraint I wrote down in June, before any of the engine existed.

The engine, the clients and the CLI are on [GitHub](https://github.com/kizunasync/kizunasync) under Apache-2.0, the SQL pack is under PolyForm Shield 1.0.0, and the packages are on npm, Swift Package Manager and Maven Central. If you would rather watch it before reading any further, the [demo](https://demo.kizunasync.com) runs two browser panes side by side, each with its own local database, and shows offline queueing, a conflict on the same column and row-level security turning a write away.

## Where Supabase stops when the network does

A Supabase app talks to its project through supabase-js or one of the other official clients, which turn every `select`, `insert` or `update` into an HTTP request to PostgREST, and that request needs a network. Realtime can push changes to a client while it is connected, and its replay, which only private channels get, returns at most 25 messages at a time from a table that keeps them for three days, so it helps a page that reloads and was never meant to bring a device up to date after a day offline. The request to use Supabase offline, [#357](https://github.com/orgs/supabase/discussions/357), has been open in Supabase's GitHub discussions since December 2020 and is one of the most upvoted there, and the team's latest answer in it, written in June 2023, says that Supabase still has to work out how such an approach would fit with row-level security and recommends tools such as Legend-State, WatermelonDB, RxDB, PowerSync and ElectricSQL in the meantime.

On the platforms I work on, the gap has shown up in two shapes. A native iPad app for artists keeps its drawings in Apple's CloudKit, first through Core Data and later through SwiftData, while its accounts and catalog moved to Supabase in March 2024, so the same app has been talking to two backends with two permission models ever since. An Expo app for iOS, Android and the web gained offline reads in February 2026 by persisting its TanStack Query cache, and its plan lists offline writes and two-way sync as non-goals, so every change still waits for the network. In September that persisted cache, stored as one AsyncStorage row, grew past the roughly 2 MB that Android's SQLite CursorWindow can read back in a single row, and we had to keep the gallery and message queries in memory only.

Neither of those is a sync engine, and both were the reasonable thing to do at the time, because building a correct one means solving cursors, deletes, conflicts, retries and authorization at once, and each of those has its own way of losing data quietly.

## What I compared before building it

In June, before writing any code, I ran a feasibility study, and its first hard constraint was that nothing of mine would sit in the data path, so that every server-side piece would be provisioned into the customer's own Supabase project and the cost of sync would ride on the plan they already had, free tier included. The study compared sixteen engines against seven edge cases (schema changes while clients are offline, deletes, very long offline periods, network partitions, partial sync, conflicts and datasets past 100,000 rows), and its verdict was to build.

[PowerSync](https://docs.powersync.com/architecture/architecture-overview) came out ahead on the technical side. It runs a service, cloud-hosted or self-hosted, that replicates the source database and streams the selected data into SQLite on the client through Sync Streams, while writes go up through an `uploadData` handler that you implement against your own backend, and in my comparison it scored solid on six of the seven edge cases, with conflicts as the only partial one. What kept it out of the platforms I had in mind was the service itself, because it is one more system to pay for or to operate next to the Supabase project, and it stayed in the plan as the fallback in case Kizuna did not work out.

The rest of the field splits along the same line between a service you run and a server half you write, since [Electric](https://github.com/electric-sql/electric/blob/main/README.md) describes itself as a sync engine for the Postgres read path, running as a service in front of a database with logical replication enabled, so the write path is yours to design. [WatermelonDB](https://watermelondb.dev/docs/Sync/Intro) is a local database whose sync adapter calls `pullChanges` and `pushChanges` endpoints that you write, and it has a well-specified protocol for them. The [RxDB Supabase plugin](https://rxdb.info/replication-supabase.html) pulls and pushes through PostgREST and relies on modified and deleted columns on your rows, while its production storage for React Native is a paid plugin. [TinyBase](https://tinybase.org/api/persister-supabase/functions/creation/createsupabasepersister/) stores a whole in-memory store as one JSON row through the Supabase client. Zero rejects writes while the client is disconnected, by design, and Realm Device Sync, which handled most of these cases inside a service that MongoDB ran, was deprecated in September 2024 and reached its end of life in September 2025.

Those services exist for a good reason, because streaming changes in commit order means reading Postgres logical replication, and a replication slot needs a consumer that never stops, since an unread slot keeps write-ahead log on the database's disk, and a Supabase project gives you no always-on process of your own to run that consumer in. Kizuna Sync gives up on streaming and makes the protocol correct under plain polling instead, using Realtime only to say that something changed.

## SQLite on every device

Kizuna Sync keeps the device's copy in [SQLite](https://sqlite.org/), because it runs on every client the project targets, from an iPhone and an Android tablet to a browser tab, with the same file format and the same SQL everywhere. D. Richard Hipp started SQLite in 2000 and dedicated it to the public domain, and he still leads its development at Hwaci, the company that employs all of its developers. WAL mode, in which readers and the writer stop blocking each other, arrived in 2010, and the official WebAssembly build can keep its database in the browser's Origin Private File System. The engine bundles SQLite through [rusqlite](https://github.com/rusqlite/rusqlite) and sets the WAL journal mode itself, so a driver on any platform only has to name the file.

## How a write travels

A screen reads and writes through a query builder shaped like the offline-safe part of supabase-js, and the answers come from the local database, never from PostgREST. An insert, update or delete changes the local rows and records a mutation in an outbox in the same local transaction, so the change is on screen at once and survives closing the app or losing the connection, while the outbox is processed in the order the mutations were issued.

![A todo written on Sarah's phone goes into local SQLite and the outbox, is pushed to kizunasync.push and comes back applied, and a pull then moves the checkpoint](/journal/2026-10-07/kizuna-sync-loop.webp)

When the device reaches the project, the client sends the queued mutations in batches to the `kizunasync.push` RPC. That function is `SECURITY DEFINER`, so the bookkeeping tables stay private, but it hands every operation on your rows to a helper owned by a role called `kizunasync_rls`, which cannot bypass row-level security and runs under the caller's JWT, so your policies, constraints and preconditions judge a queued write exactly as they would judge an online one. Each mutation comes back with a verdict, either applied or rejected with one of six reasons (`RLS_DENIED`, `COLUMN_DENIED`, `PRECONDITION`, `CONSTRAINT`, `SUPERSEDED` or `DELETE_WINS`), and each one carries an idempotency key, so a batch that is sent twice after a timeout has its effect once, which the docs describe as "exactly-once effect rather than exactly-once transport".

Pulling is the subtle half, because a naive cursor on `updated_at` or on a sequence can skip a row whose transaction started early and committed late, because a later pull has already moved past its number, so Kizuna numbers each change when its transaction commits, under one advisory lock, and a pull can then advance its cursor to the highest number it saw, knowing that anything still open will commit above it. The price is that transactions which touch synced tables commit one at a time, including the flush of the write-ahead log, which puts a ceiling on synced-write commits per second that depends on the disk, while transactions that touch no synced table are not affected.

When a pull completes, the engine commits the incoming checkpoint and replays the pending mutations over it in the same local transaction, so your own unsent edits stay visible without hiding anything that changed on the server. A Realtime broadcast on `kizunasync:<table>` works as a doorbell, since the client throws its payload away and pulls through the normal protocol, and without it the scheduler polls every 15 seconds with some jitter and backs off to at most 30 seconds after failures, so a missed wake-up costs latency and never correctness.

## Conflicts, column by column

Two devices that edit different columns of the same row both keep their edits, and when they edit the same column, the default mode keeps the value that reached the server last. Kizuna never reads a device's clock in that mode, so a phone set to next year cannot make its value unbeatable, and the cost is that the order in which writes arrive can differ from the order in which people made them. A table can opt into a hybrid logical clock instead, which follows the order the edits were made and clamps a clock that runs too far ahead to server time plus five seconds.

![Two devices edit the same todo row, and the conflict is resolved per column on the Supabase side](/journal/2026-10-07/kizuna-sync-conflicts.webp)

Deletes leave tombstones, kept for 30 days by default, so an old offline edit cannot bring a deleted row back, and a device that stays away longer than that gets `CHECKPOINT_EXPIRED` and downloads its copy again. Counters and membership lists can use `increment`, `arrayUnion` and `arrayRemove`, which work like Firestore's field transforms and are not CRDTs, and for rich text the docs suggest keeping a Yjs or Loro document in an insert-only child table, because row sync cannot merge two people typing in the same paragraph, and the project's governance file rules out describing Kizuna as a CRDT.

## What goes into your project

You run `npx kizunasync init` inside your own Supabase app, and it reads your policies to propose the tables to sync, refusing any table without row-level security unless you pass `--allow-no-rls`. Against a local stack it writes migrations for the Supabase CLI to apply, and against a hosted project it goes through the Management API with a personal access token, never with the service-role key. In a terminal it shows the plan and asks before it writes anything, and `--dry-run` prints the generated SQL instead of applying it.

![The kizunasync schema next to your tables: two triggers per synced table, five public RPCs, the bookkeeping tables and three retention jobs](/journal/2026-10-07/kizuna-sync-pack.webp)

The pack is one migration, `0001_kizuna_init.sql`, which creates a `kizunasync` schema with fourteen tables for the change log, tombstones, verdicts and client state, the five public RPCs (`pull`, `push`, `attachment_confirm`, `attachment_metadata` and `attachment_vacuum`) and three pg_cron jobs that reap tombstones, compact the change log and prune clients that have not been seen for 90 days. Outside its own schema it adds one policy on `realtime.messages` for the wake-ups and two triggers on each table you register, and it leaves the rest alone, since it adds no sync columns to your rows, replaces none of your policies and changes no publication.

## Files on their own queue

Files travel on a separate durable queue through Supabase Storage, because large binaries have no place in the JSON of a pull or a push. A file of at most 6 MiB goes up as a standard Storage upload, and a larger one uses a resumable TUS session in 6 MiB chunks, whose upload URL is saved before the first chunk so that an interrupted transfer can ask for its offset and carry on. Downloads are checked against the integrity metadata before the file counts as ready, each transfer has a retry budget (five by default) before it stops in a terminal state that the app can retry or cancel, and Storage policies stay yours, since Kizuna neither writes nor relaxes them.

## One engine behind every client

There is one Rust engine, and every language reaches the same code through a bridge, with the browser running it as WebAssembly in a dedicated worker, Node and Bun loading it through N-API, and React Native, Swift and Kotlin calling it through UniFFI. In the browser the worker keeps the database in the Origin Private File System, falls back to IndexedDB where it has to, and lets the tabs open on one database elect a leader, which owns the worker while the other tabs send their calls to it. When the compiled engine for a runtime cannot load, the first call fails with `ENGINE_UNAVAILABLE` and names what to install, because the project's rule is that a missing artifact is an error and never a quiet fallback to a second implementation.

The `kizunasync` npm package covers vanilla JavaScript, React, Vue, the browser and Expo, where it needs a development build because Expo Go cannot load the engine, while Swift apps use the `KizunaSync` package and Kotlin apps use `com.kizunasync:kizunasync` from Maven Central. Five example apps in the repository cover Expo, React, Vue, iOS and Android, each built around the same todo list.

## What it costs, and what is still missing

The trade-offs are written into the docs, and the biggest ones follow from the design itself. Commits on synced tables are serialized, wake-ups are a hint that can be missed, so a change can wait for the next poll, and offline writes are optimistic, which means a write the app showed as done can still come back rejected, so the interface has to be ready to show a refusal. Anything that has to hold while every device is offline, such as the last seat in a room or a balance that cannot go negative, can only be checked when the write reaches the server, and the docs call Kizuna the wrong tool for character-level collaborative editors, realtime game loops and write paths that commit synced transactions at a high sustained rate.

As an alpha it also lists twelve open limitations on its status page. The local query API is a subset of supabase-js, and an operator it does not implement throws `LOCAL_UNSUPPORTED` instead of quietly asking the server, evidence from physical devices is still incomplete, since CI covers hosts, simulators and Android builds, and a few corners of the protocol corpus are still uncovered. That corpus has 50 cases, 49 of which run, next to six TLA+ models and a live SQL gate where 45 of 46 families pass, and I have not published any benchmarks yet. The SQL pack is under PolyForm Shield 1.0.0, which allows any use except offering a product that competes with Kizuna, while everything that runs on the device is Apache-2.0, and the clients contain no telemetry.

## Trying it

The [demo](https://demo.kizunasync.com) needs nothing installed, and in a project of your own you run `npx kizunasync init` from the app's repository, then `doctor`, which runs twenty-one checks against the project, and `status`. The [docs](https://kizunasync.com/docs) cover the React, Vue, Expo, Swift and Kotlin setups, the [compare page](https://kizunasync.com/compare) sets Kizuna next to PowerSync, WatermelonDB, RxDB, Electric and TinyBase on architecture rather than price, and questions and design feedback go to [GitHub Discussions](https://github.com/kizunasync/kizunasync/discussions).

## References

1. Kizuna Sync, *Introduction*, *How Kizuna works* and *Design trade-offs*. [kizunasync.com/docs](https://kizunasync.com/docs)
2. Kizuna Sync source and SQL pack. [github.com/kizunasync/kizunasync](https://github.com/kizunasync/kizunasync)
3. Supabase, *Using Supabase offline*, feature request #357. [github.com/orgs/supabase/discussions/357](https://github.com/orgs/supabase/discussions/357)
4. PowerSync, *Architecture overview*. [docs.powersync.com/architecture/architecture-overview](https://docs.powersync.com/architecture/architecture-overview)
5. Electric, repository overview. [github.com/electric-sql/electric](https://github.com/electric-sql/electric/blob/main/README.md)
6. WatermelonDB, *Sync*. [watermelondb.dev/docs/Sync/Intro](https://watermelondb.dev/docs/Sync/Intro)
7. RxDB, *Supabase replication plugin*. [rxdb.info/replication-supabase.html](https://rxdb.info/replication-supabase.html)
8. SQLite, *Write-Ahead Logging* and *WebAssembly and JavaScript*. [sqlite.org/wal.html](https://sqlite.org/wal.html), [sqlite.org/wasm](https://sqlite.org/wasm)
