# 未出荷樽カウンター（アプリ版）

冷蔵庫にある未出荷の樽（銘柄×容量）を、スマホで数えて EC CUBE の在庫と突合するためのページです（PWA。原料棚卸カウンターのアプリ版と同じ作り）。

- 公開先: https://narabrewing2018.github.io/brew-board/taru/ （このフォルダ）
- データ: Google Apps Script「未出荷樽カウンター（アプリ版の通信先）」の Web アプリ経由。
  記録はスプレッドシート「未出荷樽カウンター（スマホ用）」の受付シートに入り、PCの claude.ai「未出荷樽カウンター」が開いたときに取り込む。合言葉なし。
- 画面は claude.ai の「未出荷樽カウンター」の gen/build.py で作る（このフォルダの index.html を直接直さない）。

## ファイル
- `index.html` … 画面本体（build.py の出力 phone.html）
- `version.json` … 版。変わると開いている画面に「新しいバージョンがあります」
- `manifest.webmanifest` / `sw.js` / `icons/`
