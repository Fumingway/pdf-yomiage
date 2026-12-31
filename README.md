# PDF読み上げ（iPhone版）

スキャンしたPDFの文字を認識し、読み上げるWebアプリです。PDF・文章・音声は、端末の外に送信しません。

## 公開のしかた（GitHub Pages・無料）

このフォルダの中身を、HTTPS のWebサーバーに置くと使えます。置くのはアプリの部品だけで、PDFは含みません。
無料プランでは公開リポジトリが必要なため、部品は誰でも見られる状態になります。

1. https://github.com でアカウントを作り、サインインします。
2. 右上の「+」から「New repository」を選びます。名前は `pdf-yomiage` などにし、「Public」を選んで作成します。
3. 「uploading an existing file」を押し、このフォルダの**中身**をすべてドラッグします（フォルダそのものではなく、中のファイルとフォルダ）。
   送信に失敗する場合は、`lib` フォルダの中身を数回に分けて送ります。その場合も `lib` フォルダの中に入るようにしてください。
4. 「Commit changes」を押し、終わるまで待ちます。
5. 「Settings」→「Pages」を開き、Branch を「main」「/(root)」にして「Save」を押します。
6. 数分後、`https://（ユーザー名）.github.io/pdf-yomiage/` で開けるようになります。

## iPhoneでの準備

1. Safariで上のURLを開き、共有ボタンから「ホーム画面に追加」を選びます。
2. ホーム画面の「PDF読み上げ」を開き、「保存を始める」を押します（約151MB、Wi-Fi推奨）。
3. 終わると、以後は通信なしで使えます。

## 画面を消して聞くとき

「章と音声」で章を選び、「選んだ章を音声にする」を押します。できた音声を再生してから画面を消してください。
その場の読み上げは、画面を消すと数十秒ほどで止まることがあります。
画面を消した再生がうまくいかない場合は、「共有・保存」でファイルに保存し、ほかの再生アプリで聞けます。

## ライセンス

使用しているソフトウェアと条件は、[licenses/index.html](licenses/index.html) と `licenses` フォルダにあります。再配布するときは、このフォルダも一緒に渡してください。

- 文字認識: NDLOCR-Lite（国立国会図書館、CC BY 4.0、改変あり）、DINOv3 License
- 画像と読み順の処理: NDLOCR-Lite Web（橋本雄太氏、CC BY 4.0、改変あり）
- 音声合成: chibi-runtime / chibi-tts / chibi-yomi（Apache-2.0、改変あり）
- PDFの表示: pdf.js（Apache-2.0、改変あり）　文字認識の実行: ONNX Runtime（MIT、改変あり）
- 部品表（SBOM、CycloneDX 1.6）: [licenses/sbom.cdx.json](licenses/sbom.cdx.json)
- MP3出力: lamejs / LAME（LGPL-3.0、改変なし。ソースコードを `licenses` に同梱）

国立国会図書館、および各ソフトウェアの作者が、このアプリを推奨・保証するものではありません。
