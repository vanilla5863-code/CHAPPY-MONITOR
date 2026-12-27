# CHAPPY MONITOR

Windows 11向けゲーム用PCモニター / PC monitoring overlay for Windows 11.

<!-- CHAPPY-DOWNLOAD-START -->
**v0.1.0 Beta · 2026-12-27 · CHAPPY LAB**

## ⬇️ 最新版のダウンロードはこちら

[![最新版を無料ダウンロード](assets/download-button-bilingual.svg)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.0-beta/CHAPPY_MONITOR_v0.1.0_Beta_win-x64.zip)

**[こちらからダウンロード（無料）](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/download/v0.1.0-beta/CHAPPY_MONITOR_v0.1.0_Beta_win-x64.zip)**

Windows 11 · v0.1.0 Beta · ZIP

上の緑色のボタンをクリックすると、ダウンロードが始まります。

---

[![Downloads](https://img.shields.io/github/downloads/vanilla5863-code/CHAPPY-MONITOR/total?label=Downloads)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases) [![Version](https://img.shields.io/github/v/release/vanilla5863-code/CHAPPY-MONITOR?include_prereleases&label=release)](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases/tag/v0.1.0-beta) ![OS](https://img.shields.io/badge/OS-Windows%2011-0078d4) ![Price](https://img.shields.io/badge/Price-FREE-4c1)

[更新履歴 / Releases](https://github.com/vanilla5863-code/CHAPPY-MONITOR/releases)

<!-- CHAPPY-DOWNLOAD-END -->

## 動作環境
- Windows 11 x64、管理者権限を持つユーザー
- [.NET 8 Desktop Runtime x64](https://dotnet.microsoft.com/download/dotnet/8.0)（SDK不要）
- 一部のハードウェアセンサーには [PawnIO](https://pawnio.eu/) が必要です。ドライバーは同梱しません。

## 導入・更新
ZIPをすべて展開し、既存のCHAPPY MONITORをトレイから終了します。展開先で管理者としてPowerShellを開き、次を実行します。

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install.ps1
```

実行ポリシーの指定はこのプロセスに限定されます。信頼できる公式配布物のみ実行してください。導入先は Program Files\CHAPPY LAB\CHAPPY MONITOR です。同じWindowsユーザーで導入・更新・削除してください。

## 機能
CPU/GPUの温度・使用率・電力、RAM/VRAM、FPS・フレーム時間、時計。表示項目・順序・位置等はトレイの設定から変更できます。FPSはPresentMonのイベントに基づきます。ゲームへのコード注入やゲームメモリ改変は行いません。

## 削除
Windowsのインストールされているアプリ、またはアプリのメニューからアンインストールします。設定の保持・削除を選択できます。更新時の退避ファイルは自動削除されません。

## ベータ版の注意
機器やゲームによって取得できない項目があります。すべてのゲームやアンチチートとの互換性を保証しません。クリーンPC、実ログオン時の自動起動、設定削除経路は未検証です。

## 第三者ライセンス
payload/licenses 内のライセンス・著作権通知・THIRD-PARTY-SOURCES.txt を参照してください。

## 利用条件
© 2026 CHAPPY LAB。個人・法人とも無料。詳細は CHAPPY-MONITOR-LICENSE.txt を参照してください。
