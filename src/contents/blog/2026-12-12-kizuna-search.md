---
title: "Kizuna Search: typo-tolerant search inside Supabase"
date: 2026-12-12
category: tech
excerpt: On 12 December I published Kizuna Search, an open-source alpha that builds typo-tolerant search inside a Supabase project on top of PGroonga, so the platforms I build no longer need a Typesense server and a sync pipeline running beside the database, and row-level security keeps deciding what each person can find.
readingTime: 14
cover: /journal/2026-12-12/kizuna-search-og.webp
coverAlt: Kizuna Search search results for a misspelled query, with the matching letters highlighted
---

On 12 December I published [Kizuna Search](https://search.kizunasync.com/), an open-source tool, still in alpha, that gives a Supabase project typo-tolerant search by writing [PGroonga](https://pgroonga.github.io/) indexes and a search function straight into the project's own Postgres database, so that the index changes in the same write as the row it describes and row-level security goes on deciding what each person is allowed to find.

I built it because search is the one part of the Supabase platforms I have worked on since 2023 that never fitted inside Supabase. The full-text search that comes with Postgres matches whole words, so a single wrong letter in a surname finds nobody, and every project left me with the same two options: run a dedicated search engine next to the database and keep the two in sync, which is what we did with [Typesense](https://typesense.org/) on two client platforms, or stay inside Postgres and wire the missing pieces together by hand, which is what we did on a third.

Both options work, and I went back and tested both of them for this post. The Typesense one answers in a median of 5 milliseconds across 121,588 customers, typos included, but in exchange it needs a sync pipeline, a second copy of every access rule and a replication slot that somebody has to keep an eye on, while the hand-wired one costs nothing extra to run and came back empty when I typed `bainchi` instead of `bianchi` into its candidate search. Kizuna Search is my attempt at getting the first kind of result without running a second system, and most of what makes that possible is PGroonga, the PostgreSQL extension that Kouhei Sutou has been building since 2015, while the part I wrote is the layer that turns a Supabase table into a working search box.

The code is on [GitHub](https://github.com/kizunasync/kizunasearch) under Apache-2.0, and if you would rather see it work before reading any further, the [playground](https://search.kizunasync.com/examples/playground) runs it in the browser without connecting anything.

## Where the built-in search stops

Postgres search works on lexemes, the normalized words that `to_tsvector('english', …)` extracts from a column and that a GIN index stores, and a query built with `websearch_to_tsquery` then finds the rows whose lexemes match the words someone typed, using a function that the [Postgres manual](https://www.postgresql.org/docs/current/textsearch-controls.html) says "will never raise syntax errors", so you can pass raw input from a search box straight into it. Supabase's [full-text search guide](https://supabase.com/docs/guides/database/full-text-search) builds the whole setup with a generated column and one index, and for filtering a single column, where people type quoted phrases or put a minus sign in front of a word they want to leave out, it is still where I would start.

The trouble starts with typos, because a misspelled word reduces to a lexeme that no row contains and the result is simply empty, and the usual workaround, [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html), compares three-letter fragments against a default similarity threshold of 0.3, which works but means a second index and a second kind of query whose results somebody has to merge with the full-text ones by hand. Ranking has a limit of its own, since in the manual's words "the ranking functions do not use any global information", so `ts_rank` cannot tell a rare word from a common one, and `ts_headline`, which builds the highlighted snippet, reads the original document again, something the manual says "can be slow and should be used with care". Languages are the last gap, because Chinese, Japanese and Korean do not separate words with spaces, Postgres ships no stemmer for any of them, and Supabase's own [PGroonga page](https://supabase.com/docs/guides/database/extensions/pgroonga) says native search "is limited to alphabet and digit based languages".

What Postgres gives you, then, is a set of primitives, and a search box that forgives typos, ranks a name above a description, highlights what matched and counts results per category turns into several of those primitives wired together in SQL, once for every table you want to search.

The third platform shows what that wiring looks like after more than a year of work, since it is a recruiting back office that we started in September 2025 and kept entirely inside Supabase, where each list (candidates, job orders, interviews and job ads) has its own search function that first tries `to_tsquery('italian', …)` with a prefix operator, so that a half-typed word still matches, and falls back to `websearch_to_tsquery` when the input is not valid query syntax. Candidates carry a precomputed weighted `tsvector` with a GIN index, which triggers on eight related tables rebuild whenever an experience, a qualification or an interview changes, while job orders, interviews and job ads build their weighted vector inside the query from five or six columns across joined tables, where no index can help.

Names, company names and email addresses go through `ILIKE '%…%'` in the smaller lookups, and the highlighting happens in the browser, in a TypeScript helper whose own comment describes its output as "Typesense/Algolia style", which says a lot about what we were imitating. None of it forgives a typo, though: when I typed `bainchi` and `ferarri` into the candidate search for this post, both came back empty, and so did `impiegta` (*impiegata* is Italian for an office clerk), while the correct spellings filled the first page of ten.

## Typesense in the same Compose file

Typesense does all of that wiring for you, and it does it well, because by default it forgives up to two typos per word, counting two swapped neighbouring letters as a single typo, and it puts facets, geosearch, synonyms and vector search behind one API. It answers quickly because the whole index lives in memory, which is also where the bill comes from, since the [system requirements](https://typesense.org/docs/guide/system-requirements.html) ask for two to three times the size of the searchable fields in RAM and high availability under Raft starts at three nodes, and the Kizuna Search plan still names Typesense as the quality benchmark it measures itself against.

On the first of our two Typesense platforms, Typesense has run next to self-hosted Supabase since August 2023 with a sync that is about as plain as a sync can be, because a pg_cron job calls our API every minute and the API copies every row whose `updated_at` has moved into the search collections, from a migration that still carries a TODO to slow the job down to every five minutes. When we planned a new admin app for the same platform in February 2026, we went with Supabase full-text search and pg_trgm and left Typesense out of it.

The second is a back office we built for a client, and it runs the same pattern at a larger scale, with self-hosted Supabase, Typesense and a reverse proxy sharing one Docker Compose stack on the client's own virtual machine, where a cron job polled for changes every minute from July 2024 until May 2026, when we replaced it with [Sequin](https://sequinstream.com/), which reads the Postgres write-ahead log instead of polling.

Its customer list is the best argument for all that machinery, because the back office keeps 121,588 customers in one Typesense collection, searched across nine fields that run from first and last name to tax codes, VAT numbers, company names and internal reference numbers. When I typed fourteen queries into that list for this post, Typesense reported a median of 5 milliseconds over the 114 searches they triggered, with 105 of them at 15 milliseconds or less. The slowest were `srl`, the abbreviation for an Italian limited company, which matched 28,654 customers and took between 49 and 78 milliseconds, and the full list sorted by creation date, at 56 to 68.

Typos made no difference you could notice, since `costruzoni` returned the same 462 customers as `costruzioni`, `trasproti` found 362 against 360 for `trasporti`, and `bainchi` found 156 where `bianchi` found 152, all of them in single-digit milliseconds. My browser waited about 370 milliseconds for each answer, but only around 5 of those went on the search itself, and the rest was the network trip between my laptop and the client's server plus the proxy in front of Typesense.

## What the sync took

Sequin is a change data capture tool, which means it reads the write-ahead log through a publication and a logical replication slot, runs each change through a transform and writes the result to a sink, Typesense in our case, and self-hosting it means running the Sequin container plus the Postgres and Redis it keeps for its own state. Riccardo Busetti, who led the work on Supabase's replication engine, puts the difficulty plainly in his [notes on building Supabase Pipelines](https://riccardobusetti.me/posts/what-i-learned-building-supabase-pipelines) when he writes that "Postgres logical replication is complex before you add any of your own code", and since Pipelines streams to BigQuery, ClickHouse, DuckLake and Snowflake, none of which is a search engine, for search you still bring your own pipe.

Our source config ended up with eleven Typesense sinks over eight tables, a publication covering fifteen tables and an enrichment query plus a small transform for every sink, and most of the work still happened outside that config. Typesense does not change a field's type once a collection exists, so every type change meant dropping the collection, creating it again and running a backfill, and if the first document of a backfill happened to carry a whole number in a decimal field, Typesense registered the field as `int64` and rejected every later document that had decimals.

Sequin's backfill only upserts, which means a row deleted before Sequin was in place, or while its slot was paused, left its document behind in the index, so we wrote a sweep that compared each collection with the database, and the first version of that sweep read only the first 1,000 rows, because PostgREST caps a response there, and then deleted every live document that came after them. When a parent row changed, the documents built from its children went stale, so thirty-one trigger functions now bump `updated_at` on related rows for the sole purpose of making Sequin enrich them again, and a full resync every Sunday night sits on top of everything as a safety net for leftover deletes, schema drift and writes the log never shows.

Permissions needed a copy of their own, because in Supabase row-level security decides what a user can read, Typesense never sees those policies, and the replication role needs `BYPASSRLS` anyway (without it, the backfill reads zero rows). Every policy therefore had to be rewritten as SQL inside the Sequin enrichment, which precomputes an `accessible_to_user_ids` array on each document, and our API then signs a [scoped search key](https://typesense.org/docs/guide/data-access-control.html) for each user, with an embedded `filter_by` on that array that the user cannot override and a validity of one hour at most, which works, although it is a second copy of the access rules and only as fresh as the last change Sequin delivered.

The database takes on a risk of its own as well, because a replication slot keeps WAL until its consumer confirms it, and the [Postgres manual](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html) warns that slots "will prevent removal of required resources even when there is no connection", which means that if Sequin stops reading, the disk that fills up is the database's. Sequin's own situation is worth knowing too, because [Sequin Cloud closed on 23 October 2025](https://sequinstream.com/docs/cloud-shutdown) after the company was acquired, the open-source project moved to maintenance mode, which covers security patches and critical bug fixes, and the v0.14.6 image in our Compose file, from February 2026, is still the latest release.

## PGroonga and Kouhei Sutou

PGroonga is a PostgreSQL extension that adds an index access method built on [Groonga](https://groonga.org/), a full-text search engine and column store, so the same statement that writes a row also writes its index entry, and its homepage calls it a "fast full text search platform for all languages with zero ETL", which is exactly the part I had been paying for in servers and sync jobs. It handles Japanese and Chinese, it matches close spellings through `pgroonga_condition` and a fuzzy distance ratio, and it reports where in a value a match landed, and because Supabase ships it as an extension, turning it on takes a single statement, `create extension pgroonga with schema extensions;`.

PGroonga is the work of [Kouhei Sutou](https://x.com/ktou) (須藤功平), who released the first version, 0.2.0, on 29 January 2015, and the project is still moving, with version 4.1.1 out on 10 December 2026, two days before Kizuna Search, and packages for PostgreSQL 19. On GitHub he has 2,500 contributions to PGroonga, against 245 for the next person, and 15,675 to Groonga, against 2,485, and he is the president of [ClearCode](https://www.clear-code.com/), a Japanese company he named after programmers who write clear code and whose stated aim is to balance free software and business.

PGroonga is only one entry in a long list, because he was Vice President of Apache Arrow in 2022 and is still on its PMC, he founded Red Data Tools, and he maintains several libraries that ship with Ruby, among them csv, rexml and strscan. He also wrote Rabbit, a presentation tool, and when he was a final nominee for the Ruby Prize in 2025, Matz's comment singled out Rabbit, "the presentation tool that I (Matz) love to use", as the part of his work that mattered most, and on top of all that he wrote the commentary for the Japanese edition of *The Art of Readable Code*.

Kizuna Search is a thin layer over that work, because the typo tolerance is `pgroonga_condition`, the highlight positions come from PGroonga's match-position functions and the ranking is `pgroonga_score`, so what I wrote is the part between a Supabase table and a working search box, and most of the search underneath it is his.

## What Kizuna Search adds on top

PGroonga gives you operators and functions, and somebody still has to connect them, because a fuzzy query can find a row for a misspelled word while the highlighter needs the word that actually matched, and the function around both has to respect row-level security, field weights, filters and paging. Kizuna Search writes that function for you and shows it to you as a migration before anything in the database changes.

![Kizuna Search Studio: choosing which product columns people can search and which ones the app receives](/journal/2026-12-12/studio-columns.webp)

You pick the columns in [Studio](https://search.kizunasync.com/studio), in the browser, or with the CLI, and each column has two checkboxes, where Search decides whether a value can make a row match and In results decides what your app receives, so you can search a product name and still show its price without indexing the price. For a `products` table, the migration creates a PGroonga index on each search field and two functions, `kizunasearch_products`, which returns up to twenty ranked hits for a search box or a command palette, and `kizunasearch_products_page`, which adds a cursor, groups and facet counts for a results page, and by default only signed-in users can call either of them. The terminal produces the same migration:

```sh
npx kizunasearch plan --table products --key id \
  --search name --return name,brand \
  --fragments --out search.sql
```

The app then calls it with the same Supabase client that already signs people in:

```js
const { data: hits, error } = await supabase.rpc('kizunasearch_products', {
  q: 'headpones',
})
```

Each hit carries the fields you chose, a score and the positions of the matching letters for each field, and the app decides how to draw the highlight, with adapters for React, Vue, Svelte, Expo, Swift, Kotlin, Flutter, Python and C#, while plain RPC works from any Supabase client. For coding agents there is a skill, an MCP server and a CLI with JSON output, and the suggested prompt asks the agent to show the SQL, the permissions and the index cost and then to wait for approval before it changes the database.

![The café map example: a semantic search for "late night jazz" within 1,000 metres](/journal/2026-12-12/places.webp){.img-right}

Most of the matching comes down to two settings, since Kizuna Search passes a fuzzy distance ratio of 0.25 to `pgroonga_condition`, a little stricter than the 0.34 the PGroonga docs recommend, and treats the last word as a prefix, so a word that is still being typed already finds its rows. An optional partial-words pass handles shortened labels, such as `wispeker` for Wireless Speaker, and because it looks at the first 256 characters of a field and can scan rows, it is meant for short names and worth measuring before it goes on a busy table. Location search uses PostGIS with a radius in metres, hybrid search combines the keyword rank with a pgvector rank when you supply embeddings, and the café map on the right runs a semantic query inside a radius.

## Sixteen queries on both paths

The [comparison page](https://search.kizunasync.com/compare) records sixteen queries against the same 128 public products, searching only the name field, with Supabase on English web search and Kizuna Search run once with partial words off and once with them on. For `headpones` and for `heapones`, Supabase found nothing and Kizuna Search found all four headphones in both runs, while for `head phones` and `hdpones` Kizuna Search needed the partial-words pass, which found four products where the other two runs found none, and `wispeker` found Wireless Speaker only with that pass, whereas both paths returned the same twelve products for `headphones OR speaker`.

Two rows go the other way, and the page says so, because for `wireless -headphones` Supabase understood the exclusion and found two products while Kizuna Search, which escapes that punctuation, found none, and the quoted phrase `"wireless headphones"` behaved the same way, with one result against zero. The `headph` row needs a footnote too, since web search found nothing there and Kizuna Search found four, but a hand-written tsquery with the prefix operator, `headph:*`, also finds all four. These are recorded calls on one catalog, made with Kizuna Search 0.1.1-alpha.1, Supabase JS 2.120.0 and PostgREST 14.18, so query time and relevance on your own data still need measuring, and the Typesense numbers above are the ones I intend to hold it to.

## What it costs

Moving search into Postgres moves its load there too, because searches, writes and index builds share the project's CPU and disk, each index takes space and adds work to every write, and building one can block writes, which is why Studio's review screen asks you to run the migration once in a staging project before production. Search also stops scaling on its own, and if you need that, or one index across several databases, the Kizuna Search docs themselves point you to a dedicated search service.

There are smaller caveats as well, starting with highlights, because a match found through a correction can come back without one when none of the typed words occurs literally in the text, and in the comparison `headpones` found its four products with no highlight ranges at all, while only the partial-words pass added ranges for `Headp` and `ones`. The generated SQL needs Postgres 16 or later, and the [PGroonga overview](https://pgroonga.github.io/overview/) is direct about crashes when it says "PGroonga isn't crash safe. If your PostgreSQL process is crashed while updating, your PGroonga indexes may be broken", with `REINDEX` as the fix, although that failure stays inside one index and the table it is rebuilt from is still there, which is a very different problem from a replication slot filling the database disk.

## Trying it

The quickest way in is the [playground](https://search.kizunasync.com/examples/playground), where you can type `headpones` with its missing h, then `wispeker` for Wireless Speaker, and look at which letters get marked. Studio has a sample project if you want to read the SQL before connecting anything, and the terminal route is `npx kizunasearch`. Kizuna Search sits next to [Kizuna Sync](https://kizunasync.com/), which keeps Supabase data on the device for offline use, while search itself still runs on the server, in the same database as the rows it searches, and the source and the issue tracker are on [GitHub](https://github.com/kizunasync/kizunasearch).

## References

1. PostgreSQL documentation, *Controlling Text Search* and *pg_trgm*. [postgresql.org/docs/current/textsearch-controls.html](https://www.postgresql.org/docs/current/textsearch-controls.html), [postgresql.org/docs/current/pgtrgm.html](https://www.postgresql.org/docs/current/pgtrgm.html)
2. PostgreSQL documentation, *Logical Decoding Concepts*. [postgresql.org/docs/current/logicaldecoding-explanation.html](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)
3. Supabase, *Full Text Search* and *PGroonga: Multilingual Full Text Search*. [supabase.com/docs/guides/database/full-text-search](https://supabase.com/docs/guides/database/full-text-search), [supabase.com/docs/guides/database/extensions/pgroonga](https://supabase.com/docs/guides/database/extensions/pgroonga)
4. Typesense, *System Requirements* and *Data Access Control*. [typesense.org/docs/guide/system-requirements.html](https://typesense.org/docs/guide/system-requirements.html), [typesense.org/docs/guide/data-access-control.html](https://typesense.org/docs/guide/data-access-control.html)
5. Sequin, *Typesense sink* and *Sequin Cloud shutdown*. [sequinstream.com/docs/reference/sinks/typesense](https://sequinstream.com/docs/reference/sinks/typesense), [sequinstream.com/docs/cloud-shutdown](https://sequinstream.com/docs/cloud-shutdown)
6. Riccardo Busetti, *What I Learned Building Supabase Pipelines*, 21 July 2026. [riccardobusetti.me/posts/what-i-learned-building-supabase-pipelines](https://riccardobusetti.me/posts/what-i-learned-building-supabase-pipelines)
7. PGroonga, *Overview*, *pgroonga_condition* and *News*. [pgroonga.github.io/overview](https://pgroonga.github.io/overview/), [pgroonga.github.io/reference/functions/pgroonga-condition.html](https://pgroonga.github.io/reference/functions/pgroonga-condition.html), [pgroonga.github.io/news](https://pgroonga.github.io/news/)
8. Kizuna Search, *Supabase full-text search vs. Kizuna Search*. [search.kizunasync.com/compare](https://search.kizunasync.com/compare)
