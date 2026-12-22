# DuckDB-Wasm + httpfs

[公開ページ](https://shinyanakashima.github.io/duckdb-wasm-httpfs/) はブラウザーで同じディレクトリの titanic.parquet を読み、生存区分別に人数を集計します。
[元データ](https://www.timestored.com/data/sample/titanic.parquet) と公開サーバーのファイルは同一です。

## 動作確認

このディレクトリで python -m http.server 8000 --bind 127.0.0.1 を実行し、http://127.0.0.1:8000/httpfs.html を開きます。
DuckDB-Wasm と拡張の取得にはインターネット接続が必要です。期待値は死亡（0）が549人、生存（1）が342人です。

## 修正の経緯

旧版は CDN の dist/duckdb.js が HTTP 404 を返し、初期化前に停止しました。
バージョンを固定した ES モジュールと Blob 経由の Worker に変更しました。
SQL の未定義変数を修正し、外部サイトの CORS 設定に依存しない相対 URL を使います。
生存区分の列名を明示し、件数を JSON に変換できる数値にしています。

## 公開

GitHub への push と本番反映は別操作です。公開先は zksdx.org の /Lab/DuckDB/ です。
HTML 更新時は旧版を公開ディレクトリ外に保存し、httpfs.html を転送後、公開ページの集計結果を確認します。

## GitHub Pages

[デモを開く](https://shinyanakashima.github.io/duckdb-wasm-httpfs/)。main ブランチのルートを公開します。ConoHa への反映は別操作です。
## ??

main ?? push ? GitHub Actions ? HTML ? Parquet ? GitHub Pages ???????HTTP ???????????????????????????????????????????
