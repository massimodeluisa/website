---
title: Kizuna Search
eyebrow: Supabase のための、タイプミスに強い検索
role: Founder, product and systems architecture
summary: Kizuna Search は、PGroonga のインデックスと検索関数を Supabase プロジェクトの Postgres データベースに直接書き込み、タイプミスに強い検索を追加します。インデックスは対象の行と同じ書き込みで更新され、誰が何を見つけられるかは引き続き行レベルセキュリティが決めます。
seoTitle: Kizuna Search、Supabase の中で動くタイプミスに強い検索
seoDescription: Kizuna Search は Supabase プロジェクトに PGroonga のインデックスと検索関数を書き込みます。検索はタイプミスを許容し、インデックスは書き込みごとに更新され、誰が何を見つけられるかは行レベルセキュリティが決めます。
highlights:
  - Studio または CLI が SQL マイグレーションを書き、実行する前にその内容を読めます。アプリは今使っている Supabase クライアントで関数を呼び出します。
  - 関数は呼び出した人の権限で動くので、すべての検索に行レベルセキュリティが効き、同期させる検索サーバーもありません。
  - 2026年12月12日に Apache-2.0 で公開しました。マッチングは、須藤功平さんの PostgreSQL 拡張 PGroonga によるものです。
---

[Kizuna Search](https://search.kizunasync.com/) は、Supabase プロジェクトの中に検索を置きます。[Studio](https://search.kizunasync.com/studio) または `npx kizunasearch` でテーブルと列を選ぶと、[PGroonga](https://pgroonga.github.io/) のインデックスと二つの Postgres 関数を含むマイグレーションができます。一つは検索ボックス向けに順位付きの結果を最大20件返し、もう一つは結果ページ向けにカーソル、グループ、ファセットの件数を加えます。

各列にはチェックボックスが二つあります。Search はその値で行がヒットするかを決め、In results はアプリが受け取る内容を決めます。そのため、商品名は検索対象にしながら、価格は結果と一緒に返すだけにできます。マッチングは文字の抜けや余分な文字を許容し、入力中は最後の単語を前方一致として扱います。オプションの部分語パスを使うと、`wispeker` で Wireless Speaker が見つかるように、省略したラベルも拾えます。PostGIS はメートル単位の半径を、pgvector は埋め込みを用意したときのセマンティック検索とハイブリッド検索の順位付けを加えます。

アプリは Supabase の RPC、または React、Vue、Svelte、Expo、Swift、Kotlin、Flutter、Python、C# 向けのアダプターから関数を呼び出します。Postgres は行と同じ書き込みでインデックスを更新するので同期ジョブは要らず、関数は呼び出した人として動くので行レベルセキュリティもそのまま効きます。検索はデータベースと CPU やディスクを共有するため、レビュー画面では本番の前にステージング用のプロジェクトでマイグレーションを一度実行するよう求めています。

ソースは [github.com/kizunasync/kizunasearch](https://github.com/kizunasync/kizunasearch) です。
