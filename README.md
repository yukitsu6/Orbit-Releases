# Orbit · Windows 11 x64

[English](README.en.md) · [日本語マニュアル](manual.ja.md) · [リリースノート](RELEASE-NOTES.md)

Orbit は、ChatGPT と Codex の公式 Web サイトをプロジェクト別に整理できる Windows 用の非公式ブラウザです。OpenAI との提携・公認関係はありません。このリポジトリは配布専用です。ソースコードは非公開です。

## 主な機能

- タブに名前を付け、プロジェクト別に整理。独立ウィンドウや分割表示でも作業名を確認できます。
- アプリと Web ページの倍率を個別に調整。配色と表示言語（日英）を変更できます。
- メモリ使用量を表示し、非表示タブのメモリ削減を要求します。実行中や承認待ちの状態は手動で指定してください。自動休止や自動承認は行いません。

## 導入方法

Windows 11 x64、インターネット接続、次のランタイムが必要です。

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/download/dotnet/10.0) · [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

1. [Releases](https://github.com/grimoire1520-code/Orbit-Releases/releases) で公開済みの Orbit-v0.2.1-win-x64.zip と同名の .sha256 を取得します。公開前はダウンロードできません。GitHub が生成する Source code には資料だけが入っています。
2. ダウンロード先の PowerShell で `Get-FileHash .\Orbit-v0.2.1-win-x64.zip -Algorithm SHA256` を実行し、Hash が .sha256 の先頭の値と一致することを確認します。不一致なら起動しないでください。
3. 旧版を終了し、新しいフォルダーに展開します。[利用許諾](LICENSE.txt)を確認し、Orbit.exe を起動します。
4. 公式ページでご自身のアカウントにログインします。設定 → マニュアルから操作方法を確認できます。

## 既知の制約

実行ファイルは未署名です。Windows の保護機能は無効にしないでください。Google の埋め込み認証は非対応です。登録済みの認証方法が使えない場合は通常のブラウザをご利用ください。認証の継続、実際の画像送信と AI 認識は未検証です。終了時に下書きや添付を失う場合があります。省メモリ効果は利用環境によって異なります。

## 利用許諾

Orbit は無償利用可、改変・再配布不可です。[第三者の権利表示](THIRD-PARTY.md)と[原文](licenses/)もご確認ください。外部サービスの利用条件・料金・利用制限は別途適用されます。
