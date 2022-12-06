# その他
## 使用しているもの、ライセンス等
軽く調べただけなので商用利用の可否等はここに書いてある情報を鵜呑みにせずご自身で調査、判断してください。  
個人的見解は一切責任持てません。
|名前|ライセンス・利用規約|超個人的<br>商用利用可否|
|:---:|:---:|:---:|
|Google Apps Script<br>(プラットフォーム、翻訳)|[Google Apps Script 追加利用規約](https://developers.google.com/apps-script/terms)<br>[Googleの利用規約](https://policies.google.com/terms)|Googleのツールなんて仕事で使ってなんぼでしょ|
|Web Speech API|ブラウザによる<br>ChromeならGoogle、EdgeならMicrosoft|これ使った文字起こしソフト売ってたりする。しらんけど。|
|フォント|Google Fontsより、使ってるのはすべて[Open Font License](https://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=OFL)|大丈夫。しらんけど。|
|[sanitize.css](https://github.com/csstools/sanitize.css)<br>(スタイルシート)|[CC0-1.0 license](https://github.com/csstools/sanitize.css/blob/main/LICENSE.md)|CC0-1.0はいかなる権利も保有しないライセンス|
|このプログラム|MITライセンス|ご自由にどうぞ|

## ブラウザの違いについて
* 開発で使ったのはChrome、とりあえず動いたのはEdge、Safari。
* ChromeとEdgeは兄弟みたいなもんだから問題なく動くと思う。Safariはイベントの発火が違うのか1回だけ認識結果出たまま止まった。
* Web Speech APIはあくまで仕様で実装はブラウザのベンダーによって異なる。
* 認識はそれぞれベンダーの用意したサーバーに音声を送って処理するのでそれぞれ結果が異なる。
* Edgeは結果に句読点が挿入される。認識精度はChromeと互角くらい？
* SafariはSiriと同じエンジンだろうし、さぞ素晴らしいかと思ったらそうでもなかった。
こんな感じです。お好みでどうぞ。
