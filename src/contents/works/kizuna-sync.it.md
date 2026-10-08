---
title: Kizuna Sync
eyebrow: Sync offline-first per Supabase
role: Founder, prodotto e systems architecture
summary: Kizuna Sync dà a un’app Supabase un database SQLite locale e una outbox durevole su ogni dispositivo, e installa un pacchetto SQL leggibile nel progetto che hai già, così le schermate continuano a leggere e scrivere offline mentre Postgres e la row-level security giudicano ancora ogni scrittura in coda quando il dispositivo torna online.
seoTitle: Kizuna Sync, sync offline-first per Supabase
seoDescription: Kizuna Sync tiene in SQLite locale una copia delle righe che ogni utente può scaricare, mette in coda le scritture offline e le invia al tuo progetto Supabase, dove Postgres e la row-level security decidono ciascuna. Nessun servizio di Kizuna sta sul percorso dei dati.
highlights:
  - Un solo motore Rust lavora dietro i client per browser, Node, Bun, Expo, React Native, Swift e Kotlin, raggiunto tramite WebAssembly, N-API e UniFFI.
  - La CLI installa uno schema kizunasync, cinque RPC e due trigger per ogni tabella sincronizzata. Le tue righe tengono le loro colonne e le policy restano quelle che hai scritto tu.
  - Pubblicato il 7 ottobre 2026 in alpha. Motore, client e CLI sono Apache-2.0, il pacchetto SQL è PolyForm Shield 1.0.0.
---

[Kizuna Sync](https://kizunasync.com/) permette a un’app Supabase di funzionare anche senza rete. Ogni dispositivo tiene un database SQLite locale con una copia delle righe che il suo utente può scaricare, ogni schermata legge da quella copia, e ogni insert, update o delete viene confermato in locale insieme a un record nella outbox, così la modifica compare subito e aspetta nella outbox finché il dispositivo non raggiunge di nuovo il progetto. Lì una RPC di push riapplica le mutazioni in coda con la sessione dell’utente, e Postgres risponde a ciascuna con un verdetto, applicata o rifiutata, che l’app può mostrare.

La metà server è un pacchetto SQL che `npx kizunasync init` installa nel progetto Supabase che hai già, con uno schema `kizunasync` per il change log e i registri, cinque RPC pubbliche e due trigger su ogni tabella che registri. Le tue righe tengono le loro colonne, le policy di row-level security restano quelle che hai scritto tu, e il pacchetto non ha mai bisogno della chiave service-role. Le modifiche vengono numerate quando la loro transazione fa commit, quindi un pull non supera mai una scrittura ancora in corso, e i conflitti si risolvono per colonna, quindi due dispositivi che modificano campi diversi della stessa riga tengono entrambe le modifiche. I file viaggiano su una coda separata attraverso Supabase Storage, e i caricamenti oltre i 6 MiB riprendono a blocchi da 6 MiB.

Dietro ogni client c’è un solo motore Rust. Il browser lo esegue come WebAssembly in un worker, Node e Bun lo caricano tramite N-API, e React Native, Swift e Kotlin lo raggiungono tramite UniFFI, con pacchetti su npm, Swift Package Manager e Maven Central. Il progetto è in alpha, e la sua pagina di stato elenca dodici limiti ancora aperti, tra cui un sottoinsieme di query locali che non ricade sulla rete e prove incomplete sui dispositivi fisici.

Sorgente: [github.com/kizunasync/kizunasync](https://github.com/kizunasync/kizunasync).
