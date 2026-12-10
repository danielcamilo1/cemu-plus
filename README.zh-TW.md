[English](README.md) | **台灣繁體中文**

# Cemu Plus（Android 版 Wii U 模擬器）

[![Build](https://github.com/danielcamilo1/cemu-plus/actions/workflows/android_release.yml/badge.svg)](https://github.com/danielcamilo1/cemu-plus/actions/workflows/android_release.yml)
[![Latest release](https://img.shields.io/github/v/release/danielcamilo1/cemu-plus?include_prereleases)](https://github.com/danielcamilo1/cemu-plus/releases)
[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/danielcamilo)

Cemu Plus 是專為掌機（特別是像 AYN Thor 這類雙螢幕裝置）打造的 [Cemu Android 移植版](https://github.com/SapphireRhodonite/Cemu)分支。在保留原移植版所有功能的基礎上，新增了以下特色功能。由於 Android 移植版仍處於早期實驗階段，穩定性與效能恕無法保證。

## 此分支的新增功能

### 用工具列取代黑邊空間

當第二螢幕的長寬比與 Wii U GamePad 不同時，空白區域會改為顯示 Wii U 風格的工具列：包含 FPS 與效能數據、著色器編譯進度，以及影格生成、暫停、快捷選單與設定等快速按鈕。

<img src="docs/images/toolbar-fills-black-bars.jpg" alt="GamePad 螢幕黑邊改為顯示 Cemu Plus 工具列" width="720">

### 依遊戲個別設定 GamePad 畫面裁切

針對主要資訊集中在中央區域的遊戲，可裁切 GamePad 畫面邊緣，使其填滿整個第二螢幕而不留黑邊。可在個別遊戲設定中即時預覽並調整，也能於遊戲中快捷選單直接切換。

<img src="docs/images/gamepad-screen-crop.jpg" alt="裁切前後的 GamePad 第二螢幕顯示對比" width="720">

### 影格生成（補幀）

在 Cemu 的 Vulkan 渲染器中整合 Lossless Scaling 影格生成：支援 2x、3x、4x 或 60/90/120 FPS 目標幀率，並可於遊戲中透過快捷選單或工具列即時切換。

<img src="docs/images/frame-generation.jpg" alt="遊戲中快捷選單內的影格生成設定" width="480">

### 於第二螢幕顯示遊戲設定

在 Wii U 風格的遊戲庫中點選遊戲後，該遊戲的設定會直接顯示於第二螢幕上，在啟動遊戲前即可透過觸控快速調整。

<img src="docs/images/game-settings-second-screen.jpg" alt="主螢幕顯示遊戲庫、第二螢幕顯示所選遊戲的設定" width="480">

### 初次啟動設定精靈

Wii U 風格的引導精靈，帶你依序完成遊戲資料夾選取、控制器設定（GamePad 會自動分配至第二螢幕，且可一鍵自動對應所有按鍵）、影格生成與工具列配置。每個步驟皆可略過，日後也能從「設定」隨時重新開啟。

<img src="docs/images/setup-wizard.jpg" alt="Cemu Plus 設定精靈歡迎畫面" width="480">

## 功能特色

- **Lossless Scaling 影格生成**（2x、3x、4x 或 60/90/120 FPS 目標幀率）：於 Cemu 的 Vulkan 渲染器中運作，使用你自己的 `Lossless.dll`，靈感來自 [Eden Duo](https://github.com/igawa6/eden-duo)
- **雙螢幕支援**：於第二螢幕顯示 GamePad，支援螢幕交換、旋轉與頂部／置中／底部對齊
- **依遊戲裁切 GamePad 畫面**：裁切 GamePad 邊緣讓中央內容填滿非 16:9 的第二螢幕，支援設定檔即時預覽、遊戲中快捷切換與隱藏該遊戲的工具列
- **自動設定控制器快捷鍵**：「設定全部輸入」會一併設定 `Select + Start` 離開遊戲與 `Select + X` 開啟快捷選單
- **GamePad 黑邊工具列**：可個別開關效能監控項目（FPS、CPU/GPU 使用率與時脈、溫度、電池、記憶體）以及影格生成、暫停、快捷選單與設定按鈕
- **初次啟動設定精靈**：可隨時從「設定」重新開啟
- **Wii U HOME 選單風格遊戲中快捷選單**：頂部提供返回遊戲、設定與離開，下方可切換螢幕、工具列、GamePad 位置與裁切、影格生成及控制設定，並支援控制器操作
- **AMD FSR 1 與 Snapdragon GSR** 升頻濾鏡，附帶銳利度滑桿
- 可與原版 Cemu Android 共存安裝（套件名稱 `info.cemu.cemuplus`）

## 下載

請至 [Releases 頁面](https://github.com/danielcamilo1/cemu-plus/releases) 下載最新 APK。

## 設定影格生成

1. 從你合法購買的 [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/) 複製 `Lossless.dll` 到你的裝置上。在 Windows 中位於 Lossless Scaling 安裝資料夾（Steam：對遊戲點右鍵 →「管理」→「瀏覽本機檔案」）。
2. 開啟 **設定 → 圖形設定 → 影格生成（Lossless Scaling）**，點擊 **選擇 Lossless.dll**。Cemu Plus 會檢查該 DLL 是否包含影格生成著色器，並將其複製到資料夾中（DLL 僅讀取，不會執行）。
3. 在該設定頁面開啟影格生成，或於遊玩時透過遊戲中選單（返回鍵／選單快捷鍵）啟用。

提示：

- 啟用影格生成時會強制開啟垂直同步（FIFO 呈現），因為需要靠螢幕更新率來平均分配生成的畫面，請選擇螢幕實際支援的倍率或目標幀率。
- 30 FPS 遊戲在 60 Hz 螢幕上建議使用 2x；在 120 Hz 螢幕上可嘗試 4x 或 120 FPS 目標幀率。
- 若瓶頸在 GPU，請先調降動態估算解析度。
- 影格生成套用於 TV 畫面，需要支援 Vulkan memory model、float16 與 null descriptors 的 GPU 驅動程式；設定頁面與遊戲中選單皆會顯示目前支援狀態。

## 建置

APK 由 GitHub Actions（[工作流程](.github/workflows/android_release.yml)）自動建置。推送 `v<版本號>` 標籤（Tag）即會發布正式版；含 `-` 的標籤（例如 `v0.1.0-beta.1`）則會發布為預覽版（Pre-release）。若要在本地建置，請參閱 [BUILD.md](BUILD.md) 並在 `src/android` 目錄執行 `./gradlew assembleRelease`。

## 贊助支持

Cemu Plus 免費且開源，未來也會持續如此。如果影格生成讓你的遊戲體驗更流暢而想表達支持，歡迎請我喝杯咖啡，這會是我持續更新的動力 ☕

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/danielcamilo)

## 致謝

此為非官方分支，與 Cemu 團隊、Lossless Scaling 或以下任何專案皆無關聯、亦未獲其背書或支援。

- [Cemu](https://github.com/cemu-project/Cemu)，Wii U 模擬器
- [SSimco](https://github.com/SSimco/Cemu) 與 [SapphireRhodonite](https://github.com/SapphireRhodonite/Cemu) 的 Android 移植版
- [Eden Duo](https://github.com/igawa6/eden-duo) / [Eden](https://git.eden-emu.dev/eden-emu/eden)，本專案的 Lossless Scaling 影格生成實作移植自該專案
- [lsfg-vk](https://github.com/PancakeTAS/lsfg-vk)，Lossless Scaling 影格生成管線的原始 Vulkan 實作
- [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/)（作者 THS）。Cemu Plus 不會隨附影格生成著色器，你必須使用自己購買的應用程式檔案。

## 授權條款

Cemu 採用 [Mozilla Public License 2.0](/LICENSE.txt) 授權。`dependencies` 目錄下的所有檔案（各自適用原程式碼授權）以及 `src` 資料夾中檔頭另有聲明的個別檔案除外。

`src/Cafe/HW/Latte/Renderer/Vulkan/FrameGen` 中的影格生成程式碼移植自 Eden 與 lsfg-vk，依各檔案檔頭聲明採用 GNU General Public License v3.0 或更新版本授權。由於 APK 會將其與 Cemu 其餘程式碼結合，因此 Cemu Plus 的二進位發布版本依 GPL-3.0 條款散佈（MPL-2.0 允許作為次要授權）。
