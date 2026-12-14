---
title: Kizuna Search
eyebrow: Typo-tolerant search for Supabase
role: Founder, product and systems architecture
summary: Kizuna Search adds typo-tolerant search to a Supabase project by writing PGroonga indexes and a search function straight into its Postgres database, so the index changes in the same write as the row it describes and row-level security still decides what each person can find.
seoTitle: Kizuna Search, typo-tolerant search inside Supabase
seoDescription: Kizuna Search writes PGroonga indexes and a search function into your Supabase project. Searches forgive typos, the index changes with every write, and row-level security still decides what each person can find.
highlights:
  - Studio or the CLI writes a SQL migration that you read before it runs. Your app calls the function with the Supabase client it already has.
  - The function runs with the caller's permissions, so row-level security applies to every search and there is no search server to keep in sync.
  - Published on 12 December 2026 under Apache-2.0. The matching comes from PGroonga, the PostgreSQL extension by Kouhei Sutou.
---

[Kizuna Search](https://search.kizunasync.com/) puts search inside a Supabase project. You pick a table and its columns in [Studio](https://search.kizunasync.com/studio) or with `npx kizunasearch`, and it writes a migration with [PGroonga](https://pgroonga.github.io/) indexes and two Postgres functions. One returns up to twenty ranked hits for a search box, and the other adds a cursor, groups and facet counts for a results page.

Each column has two checkboxes. Search decides whether a value can make a row match, and In results decides what the app receives, so a product name can be searchable while its price only comes back with the hit. Matching forgives a missing or extra letter and treats the last word as a prefix while someone is still typing. An optional partial-words pass finds shortened labels, such as `wispeker` for Wireless Speaker. PostGIS adds a radius in metres, and pgvector adds semantic and hybrid ranking when you supply embeddings.

The app calls the function through Supabase RPC or through the adapters for React, Vue, Svelte, Expo, Swift, Kotlin, Flutter, Python and C#. Postgres updates the index in the same write as the row, so there is no sync job, and the function runs as the caller, so row-level security still applies. Search shares the database's CPU and disk, which is why the review screen asks you to run the migration in a staging project before production.

Source: [github.com/kizunasync/kizunasearch](https://github.com/kizunasync/kizunasearch).
