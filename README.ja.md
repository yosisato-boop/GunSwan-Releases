# GunSwan — developed by さっち

[English](README.md) · **日本語**

Copyright © 2026 さっち。個人開発のWindows x64向けWonderSwan / WonderSwan Color / SwanCrystalエミュレーターです。

## 主な特徴

GunSwanは、ゲームを動かすだけでなく、**実機らしい表示**と**プレイの記録・再現**を重視したWonderSwanエミュレーターです。

- **WonderSwan / WonderSwan Color / SwanCrystal対応** — 3機種のゲームを対象としています。全タイトルの動作を保証するものではありません。
- **LCDシミュレーション** — `Raw / WS / WSC / Crystal` の表示モードを切り替えられます。`LCD Lab` ではカスタム調整も可能です。実機の液晶表現を目指した近似フィルターであり、全個体の測定値を完全再現したものではありません。
- **プレイの中断・再開** — ステート保存・復元、クイックセーブ／ロード、巻き戻しに対応しています。
- **セッションの記録・再生** — 記録したセッションを `Session Viewer` で読み取り専用再生できます。再生速度やLCD表示も切り替えられます。記録・再現の仕組みをデバッグだけでなく、プレイの振り返りにも活用しています。
- **プレイ動画の生成** — ROMと記録した入力データ（Keylog）を使ってプレイを再現し、MP4動画を作成できます。動画生成には別途 **FFmpeg** が必要です。
- **オリジナルデモゲーム「GunPuzzle」同梱** — Codexを活用して制作したWonderSwan Color用ゲームで、別途市販ゲームのROMを用意せずに動作を試せます。

開発にはChatGPTをディレクター、Codexを実装者として活用し、Rustでフルスクラッチ実装しました。

機能の操作方法は[導入・操作](INSTALL.md)、制約事項は[既知の制約](KNOWN_ISSUES.md)を参照してください。

## 開発記

**[バイブコーディングからAI開発組織へ ― ワンダースワンエミュレーター「GunSwan」の開発を通じて ―](DEVELOPMENT.md)**

AIによる開発体制の構築、リグレッションテスト、実機検証、液晶再現の取り組みを、具体的なデータと図表で紹介しています。

## 紹介動画

[![GunSwanの紹介動画のサムネイル](https://i.ytimg.com/vi/t9818Fn01jc/hqdefault.jpg)](https://youtu.be/t9818Fn01jc)

[YouTubeでGunSwanの紹介動画を見る](https://youtu.be/t9818Fn01jc)

## ダウンロード — Windows v1.2.0

[Windows x64 ZIP](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.2.0/GunSwan-1.2.0-license-r1-windows-x64.zip) / [SHA-256 ファイル](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.2.0/GunSwan-1.2.0-license-r1-windows-x64.zip.sha256) / [正式リリース](https://github.com/yosisato-boop/GunSwan-Releases/releases/tag/v1.2.0)

ZIP SHA-256 `2a24e0d6110d731e990d92931489c97927a018d1b4d983a05db69a0f3220469a`

CPUの割り込み処理と旧Stateからの再開を改善しました。Sessionから続行すると、正常終了時にROM横の .sav を更新します。動作確認サンプル「GunPuzzle for WSC - GunSwan Demo -」を同梱しています。ZIPを新しいフォルダーに展開し、`gunswan-launcher.exe` を起動してください。

[更新内容](GUNSWAN_V1_2_0_RELEASE_NOTES_JA.md) / [English](GUNSWAN_V1_2_0_RELEASE_NOTES_EN.md) / [利用条件](GUNSWAN_V1_2_0_BINARY_LICENSE_JA.md) / [ビルド出自](GUNSWAN_V1_2_0_BUILD_PROVENANCE.json) / [導入・操作](INSTALL.md)

## 過去の版 — Windows v1.1.1

[Windows x64 ZIP](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.1.1/GunSwan-1.1.1-license-r1-windows-x64.zip) / [SHA-256 ファイル](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.1.1/GunSwan-1.1.1-license-r1-windows-x64.zip.sha256) / [正式リリース](https://github.com/yosisato-boop/GunSwan-Releases/releases/tag/v1.1.1)

ZIP SHA-256 `791729a486a7dbeab21c516adde0019cd61b6b0022c4889c80b86e1110be16e9`

標準カートリッジの8 KiB SRAM宣言に対応しました。動作確認サンプル「GunPuzzle for WSC - GunSwan Demo -」を同梱しています。ZIPを新しいフォルダーに展開し、`gunswan-launcher.exe` を起動してください。

[更新内容](GUNSWAN_V1_1_1_RELEASE_NOTES_JA.md) / [English](GUNSWAN_V1_1_1_RELEASE_NOTES_EN.md) / [利用条件](GUNSWAN_V1_1_1_BINARY_LICENSE_JA.md) / [ビルド出自](GUNSWAN_V1_1_1_BUILD_PROVENANCE.json) / [導入・操作](INSTALL.md)

## 過去の版 — Windows v1.1.0

**[Windows x64 ZIP](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.1.0/GunSwan-1.1.0-license-r1-windows-x64.zip)** / [SHA-256 ファイル](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.1.0/GunSwan-1.1.0-license-r1-windows-x64.zip.sha256) / [正式リリース](https://github.com/yosisato-boop/GunSwan-Releases/releases/tag/v1.1.0)

ZIP SHA-256: `28e52c0402cfff4913a5b376ba64d0f3b59e1100712ab75b014b1ced113c5d54`

動作確認サンプル「GunPuzzle for WSC - GunSwan Demo -」を同梱しています。更新時は新しいフォルダーにZIPを展開し、`gunswan-launcher.exe` を起動してください。保存先が共通設定に登録済みであれば、既存のライブラリとSessionを引き続き開けます。初めて引き継ぐ場合は、Launcherの設定で既存のユーザーデータフォルダーを指定してください。

[変更点・既知の制限](GUNSWAN_V1_1_0_RELEASE_NOTES_JA.md) / [導入・操作](INSTALL.md)

## 過去の版 — Windows v1.0.1

**[GunSwan v1.0.1 Windows x64 ZIP](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.0.1/GunSwan-1.0.1-license-r1-windows-x64.zip)**

- [正式Release・公開日時](https://github.com/yosisato-boop/GunSwan-Releases/releases/tag/v1.0.1) / [SHA-256と導入](DOWNLOAD.md)
- [変更点・1.0.1正式日本語LICENSE](GUNSWAN_V1_0_1_RELEASE_NOTES_JA.md)
- ZIP SHA-256: `73ce80cef6bd3995a7863a846c12bdba81abada27b99bb0755e115a50df77e00`

Finallyの文字変形表示とRaster Paletteの汎用描画、クロノアのセーブ一覧文字欠落を修正しました。検証対象をOwned52へ拡張しました。Tare Pandaの分類低下、旧SessionのStrict NonExact、物理Palette fetch位相などの制限を維持します。全タイトルの完全互換性は保証しません。

利用条件はZIP内LICENSE.txtと[同一の日本語正文](GUNSWAN_V1_0_1_RELEASE_NOTES_JA.md#license)です。公開名義はさっち。正式一般配布開始日はReleaseの実際の公開日時によります。v1.0.0のtag・Release・ZIPは保持します。

## 過去の版 — Windows v1.0.0

**[GunSwan v1.0.0 をダウンロード（Windows x64 ZIP）](https://github.com/yosisato-boop/GunSwan-Releases/releases/download/v1.0.0/GunSwan-1.0.0-license-r1-windows-x64.zip)**

- [正式リリースページ（更新内容・配布記録）](https://github.com/yosisato-boop/GunSwan-Releases/releases/tag/v1.0.0)
- [SHA-256の確認方法・必要環境・導入手順](DOWNLOAD.md)

正式公開：2026年10月17日 22:05:56（日本時間）。配布ファイル：`GunSwan-1.0.0-license-r1-windows-x64.zip`。
GitHubの「Source code (zip / tar.gz)」は案内文書のみです。実行ファイルは上記の配布ZIPを取得してください。

### はじめて使う方へ

Windows x64とMicrosoft Visual C++ v14 Redistributable x64が必要です。
最小対応Windows版は未確定です。Windows 11開発環境と別PCでの機能確認があり、全環境の動作保証はありません。
Runtimeの入手先と詳しい操作は[導入・操作](INSTALL.md)、制約は[既知の制約](KNOWN_ISSUES.md)を参照してください。

1. 配布ZIPをダウンロードし、[SHA-256を確認](DOWNLOAD.md#sha-256の確認方法)します。
2. ZIPを展開し、GunSwanフォルダー内のファイルをまとめて保持します。
3. `gunswan-launcher.exe`を起動し、自身で用意した `.ws` / `.wsc` ROMを指定して「START GUNSWAN」を選びます。

v1.1.0には動作確認用のGunPuzzleを同梱しています。通常プレイにFFmpegは不要です。Movie出力には別途FFmpegが必要です。

## 利用条件・関連文書

無料の個人・家庭・教育研究・企業内通常利用、必要コピー・backup、限定ローカル解析を認める正式条件を所有者承認済み。
第三者再配布・ミラー・本体販売・商用組込みは個別許可制です。詳細は日本語正文に従います。
このリポジトリは公開案内文書専用で、製品ソース・開発Git履歴を含みません。
GitHub自動Source code archiveはこの案内文書だけです。公開用tagと開発v1.0.0タグは別履歴です。

- [ダウンロードとSHA](DOWNLOAD.md) / [利用条件](USAGE_POLICY.md) / [v1.0.1日本語LICENSE](GUNSWAN_V1_0_1_RELEASE_NOTES_JA.md#license)
- [導入・操作](INSTALL.md) / [最新Release notes](GUNSWAN_V1_2_0_RELEASE_NOTES_JA.md) / [既知制約](KNOWN_ISSUES.md)
- [第三者条件](THIRD_PARTY.md) / [文書条件](LICENSE.md) / [セキュリティ](SECURITY.md)

一般問い合わせ・不具合・互換性・利用質問・要望・文書不備はGitHub Issues、日本語中心で英語も受け付けます。
個人メールや本名は要求しません。ROM/BOOT/私的Session/State/Keylog/秘密を添付しないでください。
非公開脆弱性報告はPrivate Vulnerability Reportingを採用し、公開前に入口と管理者通知を確認します。
非公開報告の入口が表示されない場合、秘密を含まない一般的な窓口確認だけをIssuesへ記載し、詳細は非公開経路の確認後に送ってください。
