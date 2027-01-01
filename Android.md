# GVSG Mesh · Android ARM64

## GVSG Mesh 對戰預覽版 · Battle preview

**[下載 · Download Mac 0.7.2 + Android 0.6.2](https://github.com/ccdevprj/PS2GVSG-HKRevival/releases/tag/v0.7.2-preview)**　·　HK v11 · TW v8 · EN v8

- **香港繁中**　電腦同 Android 可以一齊對戰。兩邊都要更新 Mesh，已經匯入上面版本嘅譯本可以照用。唔同網絡揀「網上對戰」，房主開朋友房，私下傳邀請畀朋友。
- **台灣繁中**　Mac 與 Android 可以一起對戰。請雙方更新 Mesh，已匯入的相同版本譯本可繼續使用。使用不同網路時，請選網際網路對戰，建立好友房間後私下傳送邀請。
- **English**　Update Mesh on both devices. Use PCSX2 2.8.2 on Apple silicon and ARMSX2 3.1 on Android ARM64. On different networks, select **Internet Battle** and share the invitation privately. For the same Wi-Fi, select **LAN**. See the download page for setup and rematches.

## 穩定版 · Stable Mesh 0.5.6

**Android 9+**　·　`org.ccdev.gvsgmesh`　·　[下載 · Download](https://github.com/ccdevprj/PS2GVSG-HKRevival/releases/tag/v0.5.6)  
**HK v11 · TW v8 · EN v8**

Android 只支援套用補丁及四人房間連線測試。同步對戰及電腦接手功能需要四部電腦。  
Android supports **patching and room checks only**. Synchronized matches and CPU takeover require [four desktops](README.md). iOS and iPadOS are unsupported.

三種語言都可以直接匯入今版譯本。單機請在模擬器重新開機，在主選單或宇宙世紀時間軸可操作時按 1P **SELECT**。  
All three editions use the same discs as desktop Mesh. To use the offline menu, boot the ISO directly in your emulator and press player 1 **SELECT** at the main menu or while the UC timeline is idle. Skip old save states.

## 安裝及匯入 · Install and import

1. 先核對發佈頁及 `SHA256SUMS.txt` 的 SHA-256，再按檔名核對 APK。預留至少 5 GB。  
   Check `SHA256SUMS.txt` against the release page, then verify `GVSG-Mesh-0.5.6-android-arm64.apk` before installing. Leave at least 5 GB free.
2. 介面及遊戲語言分開設定。選香港繁中、台灣繁中或英文，再匯入自己備份的日版 SLPS-25419 v1.01 原檔。  
   Choose the interface independently of the game language. Pick HK, TW or English for your game and import your own clean Japanese SLPS-25419 v1.01 ISO.
3. 已製作譯本可選「已翻譯 ISO」。重新匯入會取代程式內的副本。更新、轉語言或核對失敗時，請由日版原檔重新製作。  
   For an exact translated image below choose **Already patched**. Each import replaces the app’s private copy. Keep your original and repatch from it for updates, language changes or failed checks. Some Japanese text remains.

## 建立私人房 · Check a private room

- 四人使用同一個可信任的私人 Wi-Fi 和 GVSG Mesh 0.5.6。電腦版要選「只測試連線」。  
  Use the same trusted private Wi-Fi and GVSG Mesh 0.5.6 on all four devices. Set any desktops to **Room check**.
- 房主只把私人房的完整 `gvp://` 邀請傳給三位朋友。其餘三人貼上邀請，測速後加入。  
  Host a private room and send the full `gvp://` invitation only to your three friends. Guests paste it, check the connection and join.
- 保持程式開啟。成功後四人可於兩分鐘內選擇再測試。清除程式資料會移除本機玩家編號、封鎖名單及匯入的副本。  
  Keep the app open. All four can vote to repeat a successful test within two minutes. Stop ends the session. Clearing app data removes the local player ID, block list and imported copy.

測試房可選用按鍵發言，發言時需要咪高峰權限。AetherSX2 檢查只會在可用時讀取本機遊戲識別資料，無法同步對戰。  
During a room check you can also try push-to-talk with microphone permission. The optional AetherSX2 check only reads local game identifiers if available. It cannot start or sync a match.

## 光碟核對 · Disc checks

**SLPS-25419 v1.01** · 日版原碟 / Original Japanese ISO  
SHA-256 `ad66c7954982d37930b151de61aea12527b81e9dd7f64b8bc81de5079dc11c0b`  
CRC-32 `20DBFDC4`

| 譯本 · Language | 修訂 · Revision | PCSX2 CRC | ISO CRC-32 | 翻譯版 · Translated ISO SHA-256 |
| --- | --- | --- | --- | --- |
| zh-HK | v11 | `5AD97A88` | `05800A09` | `e73b14bc905d839e6fc1cee0abb7b8ef446e1fa510ba4e0381fa11740b0e7379` |
| zh-TW | v8 | `5AF3244C` | `5C1BF89A` | `4fb86d137c663b6a1cc533428a9f4672e76901ada0abdabff8fcfda4c79472ae` |
| en | v8 | `893FE65B` | `D9501003` | `727eb015f7d988a8dec347a693f8ab271404938777d4519b3bbfb90dc8efa3ec` |

[台灣繁中・日本語・完整說明 · Full guide and test limits](README.md)  
© 2026 CC Dev Project · [CC Dev Project Noncommercial License 1.0](LICENSE.md)
