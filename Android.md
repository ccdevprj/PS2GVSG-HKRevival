# GVSG Mesh 0.5.5 · Android ARM64

**Android 9+**　·　`org.ccdev.gvsgmesh`　·　[下載 · Download](https://github.com/ccdevprj/PS2GVSG-HKRevival/releases/tag/v0.5.5)  
**Translation set 2026.12.30.4**　·　HK hk09 · TW d6 · EN d6

Android 只支援套用補丁及四人房間連線測試。同步對戰及電腦接手功能需要四部電腦。  
Android supports **patching and room checks only**. Synchronized matches and CPU takeover require [four desktops](README.md). iOS and iPadOS are unsupported.

三種語言都可以直接匯入今版譯本。單機請在模擬器重新開機，主選單按 1P **SELECT**。  
All three editions use the same discs as desktop Mesh. To use the offline menu, boot the ISO directly in your emulator and press player 1 **SELECT** at the main menu. Skip old save states.

## 安裝及匯入 · Install and import

1. 先核對發佈頁及 `SHA256SUMS.txt` 的 SHA-256，再按檔名核對 APK。預留至少 5 GB。  
   Check `SHA256SUMS.txt` against the release page, then verify `GVSG-Mesh-0.5.5-android-arm64.apk` before installing. Leave at least 5 GB free.
2. 介面及遊戲語言分開設定。選香港繁中、台灣繁中或英文，再匯入自己備份的日版 SLPS-25419 v1.01 原檔。  
   Choose the interface independently of the game language. Pick HK, TW or English for your game and import your own clean Japanese SLPS-25419 v1.01 ISO.
3. 已製作譯本可選「已翻譯 ISO」。重新匯入會取代程式內的副本。更新、轉語言或核對失敗時，請由日版原檔重新製作。  
   For an exact translated image below choose **Already patched**. Each import replaces the app’s private copy. Keep your original and repatch from it for updates, language changes or failed checks. Some Japanese text remains.

## 建立私人房 · Check a private room

- 四人使用同一個可信任的私人 Wi-Fi 和 GVSG Mesh 0.5.5。電腦版要選「只測試連線」。  
  Use the same trusted private Wi-Fi and GVSG Mesh 0.5.5 on all four devices. Set any desktops to **Room check**.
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
| zh-HK | hk09 | `7EEF7E6B` | `DF32BB2C` | `e80821a1fe0bd252e37244e6c86306326e1dac9424b057b1860f65153ad3c33c` |
| zh-TW | d6 | `7E988DAE` | `8740A804` | `aa2eaa9d2961c9fb975cffb713f7f56d921ab1d7b9bed79d796f7111fafb1784` |
| en | d6 | `ADEB8E36` | `9AC592BA` | `0edac0508435a0945b59ba93fd49bafffeab5b3a249a9dd34d21a2fcd897fb1f` |

[台灣繁中・日本語・完整說明 · Full guide and test limits](README.md)  
© 2026 CC Dev Project · [CC Dev Project Noncommercial License 1.0](LICENSE.md)
