# CHAPPY MONITOR

**v0.1.3 Beta · CHAPPY LAB**

## 最新版のダウンロード

[![最新版を無料ダウンロード](assets/download-button-bilingual.svg)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.3-beta/CHAPPY_MONITOR_v0.1.3_Beta_win-x64_Setup.exe)

**[セットアップEXE（無料）](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.3-beta/CHAPPY_MONITOR_v0.1.3_Beta_win-x64_Setup.exe)**

[ZIP版](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.3-beta/CHAPPY_MONITOR_v0.1.3_Beta_win-x64.zip) · [SHA256](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.3-beta/SHA256SUMS.txt)

[![Downloads](https://img.shields.io/github/downloads/vanilla5863-code/CHAPPY-MONITOR/total?label=Downloads)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases)
[![Version](https://img.shields.io/github/v/release/vanilla5863-code/CHAPPY-MONITOR?include_prereleases&label=release)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/tag/v0.1.3-beta)
![OS](https://img.shields.io/badge/OS-Windows%2011-0078d4)
![Price](https://img.shields.io/badge/Price-FREE-4c1)

[更新履歴 / Releases](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases)

旧版 v0.1.0 Beta より最新版の利用を推奨します。

---


Windows 11向けの軽量なPC・FPSモニタリングツールです。

## 主な機能
CPU・GPUの温度、使用率、消費電力、RAM・VRAM、FPS（現在・平均・最小・最大）、フレーム時間、時計を表示します。表示項目、順序、色、文字サイズ、位置、縦表示・2行表示を設定できます。

## 動作環境・導入方法
1. Windows 11 x64 と [.NET 8 Desktop Runtime x64](https://dotnet.microsoft.com/download/dotnet/8.0) を用意してください。
2. ハードウェア計測に必要な場合は [PawnIO](https://pawnio.eu/) を公式サイトから導入してください。
3. Releasesから `CHAPPY_MONITOR_v0.1.3_Beta_win-x64_Setup.exe` を取得し、SHA256を確認して実行してください。初回導入・手動セットアップには管理者権限が必要です。固定インストール版は以降の通常起動でUAC確認を求めない設計です。署名がない場合はWindowsの警告が表示されることがあります。出所を確認できないファイルは実行しないでください。
4. 日本語のセットアップ画面でショートカットと自動起動を選択します。ZIP版は展開して Install.exe を実行します。
5. タスクトレイのアイコンを右クリックして設定を開きます。FPSは自動認識または計測対象選択で使用します。

新規導入時は通常表示、画面中央、文字サイズ30、FPS・時計・CPU/GPU各3項目を表示する設計です。更新時は既存設定を保持します。

## 更新間隔
設定画面で0.5・1・2・3・5秒を選択できます。新規設定の初期値は0.5秒です。既存の保存値を優先します。FPS内部管理周期は1秒のままです。

## アップデート
設定画面またはタスクトレイから手動で更新確認できます。新版があれば内容を確認し、承認後に取得・SHA256照合・セットアップ起動を行う設計です。自動更新はありません。

## 不具合報告
設定画面またはタスクトレイの「診断ログをコピー」を使用し、内容を確認してから症状とともに報告してください。自動送信はありません。

## アンインストール
設定画面またはWindowsのインストール済みアプリからアンインストールし、設定保持・全削除・キャンセルを選択できます。共通依存ソフトは別管理です。

## Betaについて
Windows 11の開発PCで更新間隔の変更・保存（R1）、最終版の上書き導入・正常表示を確認済みです。最終版の新規導入時初期値、FPS負荷比較、FPS計測中の診断、他PC環境、本番経由の新版取得・導入は未確認です。更新成功後の一時ファイル自動整理は未実装です。ハードウェアによって取得できないセンサーがあります。

## ライセンス
CHAPPY LAB独自部分は個人・法人・商用利用無料です。無断再配布・販売は禁止し、公式配布リンクの共有は可能です。第三者コンポーネントには各ライセンスが適用されます。詳細は同梱のライセンス文書を参照してください。
