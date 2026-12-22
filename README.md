# DuckDB-Wasm Lab

[デモを開く](https://shinyanakashima.github.io/duckdb-wasm-httpfs/)

ファイルと列を選択すると、ブラウザー内で DuckDB-Wasm が集計します。値別の件数は欠損を含む上位10件、異なる値の数と数値統計は欠損を除いた結果です。棒の長さは全行に対する割合を示します。集計 SQL・分布の JSON・先頭10行も確認できます。

|ファイル|内容|行数|
|---|---|---:|
|titanic.parquet|[Titanic](https://www.timestored.com/data/sample/titanic.parquet) の乗客。生存342人、死亡549人|891|
|samples.parquet|WebRTC 統計の公開用抜粋。接続やセッションの識別子、IP、証明書を除外し、時刻を先頭からの経過ミリ秒に変換。通信量や遅延などを rtc_data から展開|904|
|table.parquet|数値、文字列、真偽値、日時、欠損値のサンプル|3|

WebRTC の各行は統計の観測記録です。行数は利用者数ではありません。累積カウンターの合計は通信総量を表しません。

## 実行

python -m http.server 8000 --bind 127.0.0.1 を実行し http://127.0.0.1:8000/httpfs.html を開きます。
CDN から DuckDB-Wasm を取得するためネット接続が必要です。選択したファイルを全体取得し、メモリ上で読み込みます。

main への push で GitHub Actions が HTML と上記3ファイルを GitHub Pages に公開します。
