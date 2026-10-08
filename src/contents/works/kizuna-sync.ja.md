---
title: Kizuna Sync
eyebrow: Supabase のためのオフラインファースト同期
role: Founder, product and systems architecture
summary: Kizuna Sync は、Supabase アプリの各端末にローカルの SQLite データベースと永続的なアウトボックスを持たせ、読みやすい SQL パックをすでにお持ちのプロジェクトにインストールします。画面はオフラインでも読み書きを続けられ、端末が再接続したときには、キューに入ったすべての書き込みを Postgres と行レベルセキュリティが引き続き判定します。
seoTitle: Kizuna Sync、Supabase のためのオフラインファースト同期
seoDescription: Kizuna Sync は、各ユーザーが取得できる行のコピーをローカルの SQLite に保持し、オフライン中の書き込みをキューに入れて自分の Supabase プロジェクトへ送ります。どの書き込みも Postgres と行レベルセキュリティが判定し、データの経路に Kizuna のサービスは入りません。
highlights:
  - ブラウザ、Node、Bun、Expo、React Native、Swift、Kotlin の各クライアントの裏では一つの Rust エンジンが動き、WebAssembly、N-API、UniFFI を通じて呼び出されます。
  - CLI は kizunasync スキーマ、五つの RPC、同期するテーブルごとに二つのトリガーをインストールします。行の列はそのままで、ポリシーもご自身で書いたものが使われます。
  - 2026年10月7日にアルファ版として公開しました。エンジン、クライアント、CLI は Apache-2.0、SQL パックは PolyForm Shield 1.0.0 です。
---

[Kizuna Sync](https://kizunasync.com/) は、ネットワークがなくても Supabase アプリを使える状態に保ちます。各端末はローカルの SQLite データベースに、そのユーザーが取得を許された行のコピーを持ち、すべての画面はそのコピーから読み込みます。insert、update、delete はどれもアウトボックスの記録と一緒にローカルでコミットされるので、変更はすぐ画面に反映され、端末がプロジェクトに再び届くまでアウトボックスで待ちます。届いた先では push の RPC がキューの変更をユーザー自身のセッションで再実行し、Postgres がそれぞれに「適用」か「拒否」の判定を返し、アプリはそれを表示できます。

サーバー側は、`npx kizunasync init` がすでにお持ちの Supabase プロジェクトにインストールする SQL パックです。変更ログと台帳のための `kizunasync` スキーマ、五つの公開 RPC、登録した各テーブルに二つのトリガーが入ります。行の列はそのまま、行レベルセキュリティのポリシーもご自身で書いたもののままで、パックが service-role キーを必要とすることはありません。変更にはトランザクションのコミット時に番号が振られるため、pull がまだ書き込み中の変更を追い越すことはなく、競合は列ごとに解決されるため、同じ行の別々の項目を編集した二台の端末はどちらも編集を残せます。ファイルは Supabase Storage を通る別のキューで運ばれ、6 MiB を超えるアップロードは 6 MiB 単位で再開できます。

すべてのクライアントの裏には一つの Rust エンジンがあります。ブラウザはワーカー内の WebAssembly として実行し、Node と Bun は N-API で読み込み、React Native、Swift、Kotlin は UniFFI を通じて呼び出します。パッケージは npm、Swift Package Manager、Maven Central にあります。プロジェクトはアルファ版で、ステータスページには未解決の制限が十二項目あり、その中にはネットワークにフォールバックしないローカルクエリのサブセットや、実機での検証がまだ不十分であることが含まれます。

ソースは [github.com/kizunasync/kizunasync](https://github.com/kizunasync/kizunasync) です。
