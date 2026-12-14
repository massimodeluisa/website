---
title: Kizuna Search
eyebrow: Ricerca che perdona i refusi, per Supabase
role: Founder, prodotto e systems architecture
summary: Kizuna Search aggiunge a un progetto Supabase una ricerca che perdona i refusi, scrivendo gli indici PGroonga e una funzione di ricerca direttamente nel suo database Postgres, così l’indice cambia nella stessa scrittura della riga che descrive e la row-level security decide ancora cosa può trovare ciascuno.
seoTitle: Kizuna Search, ricerca che perdona i refusi dentro Supabase
seoDescription: Kizuna Search scrive gli indici PGroonga e una funzione di ricerca nel tuo progetto Supabase. Le ricerche perdonano i refusi, l’indice cambia a ogni scrittura e la row-level security decide ancora cosa può trovare ciascuno.
highlights:
  - Studio o la CLI scrivono una migrazione SQL che leggi prima di eseguirla. La tua app chiama la funzione con il client Supabase che usa già.
  - La funzione gira con i permessi di chi la chiama, quindi la row-level security vale per ogni ricerca e non c’è un server di ricerca da tenere sincronizzato.
  - Pubblicato il 12 dicembre 2026 con licenza Apache-2.0. Il matching viene da PGroonga, l’estensione PostgreSQL di Kouhei Sutou.
---

[Kizuna Search](https://search.kizunasync.com/) porta la ricerca dentro un progetto Supabase. Scegli una tabella e le sue colonne in [Studio](https://search.kizunasync.com/studio) o con `npx kizunasearch`, e ottieni una migrazione con gli indici [PGroonga](https://pgroonga.github.io/) e due funzioni Postgres. La prima restituisce fino a venti risultati ordinati per una casella di ricerca, la seconda aggiunge un cursore, i gruppi e i conteggi dei facet per una pagina di risultati.

Ogni colonna ha due caselle. Search decide se un valore può far trovare una riga, In results decide cosa riceve l’app, così il nome di un prodotto può essere cercabile mentre il prezzo torna solo insieme al risultato. La ricerca perdona una lettera mancante o in più e tratta l’ultima parola come un prefisso mentre qualcuno sta ancora scrivendo. Un passaggio opzionale sulle parole parziali trova le etichette abbreviate, come `wispeker` per Wireless Speaker. PostGIS aggiunge un raggio in metri, e pgvector aggiunge il ranking semantico e ibrido quando fornisci gli embedding.

L’app chiama la funzione con una RPC di Supabase o con gli adapter per React, Vue, Svelte, Expo, Swift, Kotlin, Flutter, Python e C#. Postgres aggiorna l’indice nella stessa scrittura della riga, quindi non serve un job di sincronizzazione, e la funzione gira con i permessi di chi la chiama, quindi la row-level security resta valida. La ricerca condivide CPU e disco con il database, ed è per questo che la schermata di revisione chiede di eseguire la migrazione in un progetto di staging prima della produzione.

Sorgente: [github.com/kizunasync/kizunasearch](https://github.com/kizunasync/kizunasearch).
