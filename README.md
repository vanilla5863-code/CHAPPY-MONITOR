# CHAPPY MONITOR

**v0.1.13 Beta · CHAPPY LAB**

## 最新版のダウンロード

[![最新版を無料ダウンロード](assets/download-button-bilingual.svg)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.13-beta/CHAPPY_MONITOR_v0.1.13_Beta_win-x64_Setup.exe)

**[セットアップEXE（無料）](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.13-beta/CHAPPY_MONITOR_v0.1.13_Beta_win-x64_Setup.exe)**

[ZIP版](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.13-beta/CHAPPY_MONITOR_v0.1.13_Beta_win-x64.zip) · [SHA256](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.13-beta/SHA256SUMS.txt)

[![Downloads](https://img.shields.io/github/downloads/vanilla5863-code/CHAPPY-MONITOR/total?label=Downloads)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases)
[![Version](https://img.shields.io/github/v/release/vanilla5863-code/CHAPPY-MONITOR?include_prereleases&label=release)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/tag/v0.1.13-beta)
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
3. Releasesから `CHAPPY_MONITOR_v0.1.13_Beta_win-x64_Setup.exe` を取得し、SHA256を確認して実行してください。初回導入・手動セットアップには管理者権限が必要です。固定インストール版は以降の通常起動でUAC確認を求めない設計です。署名がない場合はWindowsの警告が表示されることがあります。出所を確認できないファイルは実行しないでください。
4. 日本語のセットアップ画面でショートカットと自動起動を選択します。ZIP版は展開して Install.exe を実行します。
5. タスクトレイのアイコンを右クリックして設定を開きます。FPSは自動認識または計測対象選択で使用します。

新規導入時は通常表示、画面中央、文字サイズ30、FPS・時計・CPU/GPU各3項目を表示する設計です。更新時は既存設定を保持します。

## 更新間隔
設定画面で0.5・1・2・3・5秒を選択できます。新規設定の初期値は0.5秒です。既存の保存値を優先します。FPS内部管理周期は1秒のままです。

## 表示の自動切替
設定から有効化できます（初期OFF）。FPS N/Aが3秒継続すると2行表示、FPS計測再開で通常表示に戻ります。各形式の保存位置・文字サイズを使用し、N/A表示は維持します。

## アップデート
設定画面またはタスクトレイから手動で更新確認できます。新版があれば内容を確認し、承認後に取得・SHA256照合・セットアップ起動を行う設計です。自動更新はありません。

## 不具合報告
設定画面またはタスクトレイの「診断ログをコピー」を使用し、内容を確認してから症状とともに報告してください。自動送信はありません。

## アンインストール
設定画面またはWindowsのインストール済みアプリからアンインストールし、設定保持・全削除・キャンセルを選択できます。共通依存ソフトは別管理です。

## Betaについて
Windows 11の開発PCでビルド・導入・ゲーム開始終了時の表示切替、位置、文字サイズ、再起動後の設定保持を確認済みです。初期OFFと正確な切替秒数の独立検証、FPS負荷比較、他PC環境、v0.1.4の本番更新は未確認です。更新成功後の一時ファイル自動整理は未実装です。ハードウェアによって取得できないセンサーがあります。

## ライセンス
CHAPPY LAB独自部分は個人・法人・商用利用無料です。無断再配布・販売は禁止し、公式配布リンクの共有は可能です。第三者コンポーネントには各ライセンスが適用されます。詳細は同梱のライセンス文書を参照してください。

## v0.1.6 Beta

### 不具合修正
- 一部のゲームでFPSがN/Aになる問題を修正しました。
- PresentMonの計測オプションを見直しました。
- FPS自動認識と手動操作に関する処理を見直しました。

### 動作確認済み
- Ghost Recon Wildlands
- Aliens: Fireteam Elite
- Hero Siege
- 既存設定・ショートカット・自動起動設定を維持した更新インストール

FPS計測精度・長時間動作・計測負荷は未確認です。
Beta版のため、すべてのゲームでの動作を保証するものではありません。


## v0.1.6 Beta
- 自由ドラッグによる項目配置
- 矢印ボタンで2 DIP移動・長押し連続移動
- 通常表示と2段表示の個別配置保存
- AMDセンサー対応は保留


## v0.1.7 Beta
- 保存して閉じる際に位置調整モードを解除
- 変更可能な移動キー（初期右Alt）と左ドラッグで全体移動
- 移動位置の自動保存、機能ON/OFF
- AMDセンサー対応は保留


## v0.1.8 Beta
- 設定済み移動キー（初期右Alt）＋矢印キーで全体移動
- 5px移動・長押し対応・キー解除時に位置保存
- 従来のマウス移動を維持
- AMDセンサー対応は保留


## v0.1.9 Beta
- AMD CPU package power support
- GPU temperature and power remain N/A when unavailable


## v0.1.11 Beta
- Automatic taskbar overlay recovery
- Optional local diagnostic preview and copy; no automatic transmission


## v0.1.12 Beta

- 3種類の表示設定をプリセットとして保存・呼び出しできます。
- プリセット名を変更できます。
- タスクトレイからプリセットを切り替えられます。
- 再起動・上書き更新後も名前と設定を保持します。

## v0.1.13 Beta

- RAM・VRAMの使用率表示と表示方式の設定を追加。
- ゲーム別の表示位置・表示モード・設定保存に対応。
- 設定画面をコンパクト化。
- 確認ダイアログ付きのデフォルト設定復元を追加。プリセット・ゲーム設定を保持。
- 既存設定を維持する従来の更新方式を継承。
