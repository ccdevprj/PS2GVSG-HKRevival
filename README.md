# PS2 · Gundam vs. Zeta Gundam

## GVSG Mesh 對戰預覽版 · Battle preview

**[下載 · Download Mac 0.7.2 + Android 0.6.2](https://github.com/ccdevprj/PS2GVSG-HKRevival/releases/tag/v0.7.2-preview)**　·　HK v11 · TW v8 · EN v8

- **香港繁中**　電腦同 Android 可以一齊對戰。兩邊都要更新 Mesh，已經匯入上面版本嘅譯本可以照用。唔同網絡揀「網上對戰」，房主開朋友房，私下傳邀請畀朋友。
- **台灣繁中**　Mac 與 Android 可以一起對戰。請雙方更新 Mesh，已匯入的相同版本譯本可繼續使用。使用不同網路時，請選網際網路對戰，建立好友房間後私下傳送邀請。
- **English**　Update Mesh on both devices. Use PCSX2 2.8.2 on Apple silicon and ARMSX2 3.1 on Android ARM64. On different networks, select **Internet Battle** and share the invitation privately. For the same Wi-Fi, select **LAN**. See the download page for setup and rematches.

## 穩定版 · Stable Mesh 0.5.6

**[下載 · Download GVSG Mesh 0.5.6](https://github.com/ccdevprj/PS2GVSG-HKRevival/releases/tag/v0.5.6)**　·　[Android](Android.md)　·　[台灣繁中 / 日本語](#quick-guides)

| 用途 · Choose a download | 檔案 · Release asset |
| --- | --- |
| 單機翻譯 · Offline patching | `GVSG-Patchers-HK-v11-TW-v8-EN-v8.zip` · macOS 12+ Universal / Windows x64 / Python 3.10+ |
| 四人對戰 · Desktop 2v2 | GVSG Mesh 0.5.6 · macOS ARM64 / Windows x64 / Linux x64 or ARM64 |
| 匯入及連線測試 · Import and room checks | GVSG Mesh 0.5.6 · Android 9+ ARM64 |
| 檔案核對 · Verify downloads | `SHA256SUMS.txt` |

**HK v11 · TW v8 · EN v8**　·　[遊戲畫面 · Gameplay](#gameplay)  
**日版 PS2 · Japanese PS2**　SLPS-25419 v1.01

**每種語言只需一個 ISO · One ISO per language**

- **單機**　直接開啟譯本，喺主選單或者宇宙世紀時間軸等游標可以移動時，用 1P 按 **SELECT** 開秘技選單。↑↓ 揀項目，←→ 改設定，△ 全關，× 返回。請另存進度。
- **連線**　四人更新至同一版電腦 Mesh，各自匯入平時單機用嘅譯本。每人可以用唔同語言。開局同留房再戰都會自動清除七項秘技並鎖住選單。檢查失敗會停止對戰。
- **Offline**　Start the ISO directly. At the main menu or on the idle UC timeline, press **SELECT** on controller 1. Use ↑↓ to choose, ←→ to change, △ to reset all and × to close. Keep a separate save.
- **LAN**　Update all four desktop Mesh clients and choose the same ISO you use offline. Languages can differ. Mesh clears all seven built-in cheats, disables their menu and checks the lock throughout each battle and rematch. A failed check stops play. To play offline again, close Mesh and start the ISO fresh. Skip old save states.

### 今次更新 · What changed

揀「宇宙世紀模式」→「新遊戲」→「奧干」，打完第一戰就會見到新字幕。今次補齊六段過場嘅 48 行字幕，亦翻譯咗「作戰說明」同 □ 鍵嘅 MS 強化提示。入過「各項設定」之後，秘技選項仍然保留。按 × 關閉秘技選單再揀任務。

Start a new AEUG campaign in Universal Century Mode to see the new subtitles after the first battle. All three languages now cover 48 lines across six scenes, the briefing heading and the □ upgrade prompt. Returning from Settings keeps your offline choices. Close the panel with × before selecting a mission.

**更新前 · Before updating**　先備份遊戲存檔，由原裝日版重新製作譯本。請勿讀取舊版即時存檔。  
Back up your memory card, patch a clean Japanese disc and boot the new image directly. Skip old save states. All four players should update Mesh.

輸入機師名時揀「隨機」或 Auto，再按 ○ 換名。仍有部分日文，請自備遊戲、BIOS 同模擬器。  
Choose Auto at pilot name entry and press ○ again to cycle names. Some Japanese remains. Supply your own game, BIOS and emulator.

下載後，用發佈頁的 SHA-256 核對 `SHA256SUMS.txt`，再按檔名核對 ZIP 或 APK。核對失敗請勿使用。  
First check `SHA256SUMS.txt` against the SHA-256 on the release page. Then match your ZIP or APK by filename. If the hashes differ, stop and download again.

<a id="gameplay"></a>

## 遊戲畫面 · Gameplay

PCSX2 2.8.2　·　HK v11 · TW v8 · EN v8　·　[按此下載 · Download](https://github.com/ccdevprj/PS2GVSG-HKRevival/releases/tag/v0.5.6)

| 宇宙世紀模式 · Universal Century | 戰役與對戰 · Missions and combat |
| --- | --- |
| [![Space battle](Space-HK-v11.png)](Space-HK-v11.png)<br>香港繁中 · 宇宙戰 | [![Second sortie](Sortie-EN-v8.png)](Sortie-EN-v8.png)<br>English · Green Noa 1 |
| [![Cantonese story subtitles](Story-HK-v11.png)](Story-HK-v11.png)<br>香港繁中 · 戰後過場 | [![Campaign timeline](Timeline-TW-v8.png)](Timeline-TW-v8.png)<br>台灣繁中 · 任務時間軸 |
| [![Mission briefing](Briefing-TW-v8.png)](Briefing-TW-v8.png)<br>台灣繁中 · 黑色鋼彈 | [![Upgrade prompt](Upgrade-HK-v11.png)](Upgrade-HK-v11.png)<br>香港繁中 · MS 強化 |
| [![Practice menu on the timeline](Practice-EN-v8.png)](Practice-EN-v8.png)<br>English · Offline practice | [![Second mission HUD](Battle-HK-v11.png)](Battle-HK-v11.png)<br>香港繁中 · 黑色高達 |

## 製作翻譯版 · Patch your disc

1. 核對自己備份的**未修改日版 ISO**，預留至少 5 GB。每次更新或轉換語言都要由原檔重新製作。  
   Check your own **clean Japanese SLPS-25419 v1.01** image against the [ISO hashes](#disc-checks). Leave at least 5 GB free per copy. Keep the original. Always repatch from it when updating or switching languages.
2. **製作譯本**　解壓縮翻譯套裝，喺 Apps 揀系統同語言，雙擊光碟圖示，揀原檔另存新檔。亦可以使用下方 Python 3.10+ 指令。  
   **Patch your ISO**　Extract the translation ZIP. Under Apps, pick your platform and language, double-click the disc icon and save a new file. For Linux or command-line use, run this Python 3.10+ example from the extracted folder. On Windows use `py -3` in place of `python3`.

   ```sh
   python3 apply.py "Original.iso" GvZ-zh-HK-v11.bps "GvZ-zh-HK-v11.iso"
   ```

   台灣版及英文版請按下表更換 BPS 檔及輸出檔名。完成核對後，用模擬器開啟新 ISO。  
   For TW or English use the corresponding BPS below and change the output name. Boot the verified new ISO in your emulator.
3. **跟朋友玩**　Mesh 已包括同一套補丁。選擇原碟及翻譯語言，開房或加入時會另存副本。也可以直接選擇下表核對無誤的譯本。  
   **Playing with friends**　Mesh includes the same patches. Select the original and a patch language. Mesh makes a separate copy when you host or join. An imported ISO matching the table keeps its own game language.

<img src="Patcher.png" width="640" alt="GVSG Mesh desktop ISO and patch language controls" />

## 四人對戰 · Desktop LAN 2v2

四位玩家各用一部電腦，在同一個可信任的私人區域網絡使用 **GVSG Mesh 0.5.6**。全房可混用港、台及英文譯本。介面、遊戲、溝通及房間語言可分開選擇。  
Use **four desktops on one trusted LAN**, all with the same game, Mesh version and mode. Each player has their own view. HK, TW and English ISOs work together. You can switch the interface between 香港繁中, 台灣繁中 and English independently of the ISO, spoken language and room preference.

解壓縮整個套裝，開啟程式，保留本機瀏覽器控制頁。  
Extract the whole desktop ZIP and keep the local control page open. On Apple silicon open `GVSG Mesh.app` (ad hoc signature), on Windows x64 run `GVSGMesh.exe` (unsigned), or on Linux start `./gvsgmesh` from the folder for your architecture.

<img src="Mesh-Lobby.png" width="720" alt="GVSG Mesh 香港繁中四人對戰設定" />

<details>
<summary>台灣繁中 · 查看對戰設定</summary>

<img src="Mesh-TW.png" width="720" alt="GVSG Mesh 台灣繁中介面" />

</details>

<details>
<summary>English · View desktop setup</summary>

<img src="Mesh-EN.png" width="720" alt="GVSG Mesh desktop setup in English" />

</details>

### 建立私人房 · Invite your friends

| 步驟 | 香港繁中 | English |
| --- | --- | --- |
| 1 | 選擇網絡、ISO 和「四人對戰」，填入 PCSX2 2.8.2 及自備 4 MiB BIOS 的完整路徑。請先關閉其他模擬器視窗。 | Close other emulator sessions. Choose your LAN address, ISO and **Desktop 2v2**. Pick a non-portable PCSX2 2.8.2 executable (the app on Mac) and your own 4 MiB BIOS, or paste their full paths. |
| 2 | 房主建立私人房，只將完整的 `gvp://` 邀請私下傳給三位朋友。 | Host an **Invite only** room. Share the full `gvp://` invitation privately with your three friends. Private rooms stay off the LAN list. |
| 3 | 其餘三人貼上邀請，測速加入。六條連線都要通過。 | Guests paste the invitation and join. All six links must pass. |
| 4 | 投票選場，再選機體及適用武器，按「確認出擊」。選場及選機各限三分鐘。 | Preview the roster, vote for a stage, then choose a unit and any available weapon. Select **Lock in**. Each phase lasts up to three minutes. |
| 5 | 等四人確認及遊戲自動啟動，進入戰場後才操作。1P、2P 對 3P、4P。 | Wait until all four confirm and PCSX2 starts automatically. Players 1 and 2 face 3 and 4. Wait for the battlefield before touching controls. |

**百式 / 高渣古**　兩者都可選武器。想用高渣古改，先選「高渣古」，再選「高渣古改 · 鐳射發射器」。  
**Hyaku Shiki / Hizack**　Both have weapon choices. For **Hizack Custom**, pick **Hizack** and then **Hizack Custom · Beam Launcher**.

票數最多的戰場勝出。平票時首局由 1P 起計，往後每局順延一位，取首個投給平票戰場的選擇。  
The most votes win. For a tie, read the votes in seat order and use the first vote for a tied stage. Start at seat 1 in round one, seat 2 in round two and so on, wrapping after seat 4.

**操作**　切換到 PCSX2，用方向鍵及 I、J、K、L，或第一個手掣的十字掣及面掣。連線設定停用秘技和記憶卡。請勿暫停或讀取即時存檔。  
**Controls**　Focus PCSX2. Use the first SDL controller’s D-pad and face buttons, or the arrow keys with **I** △, **J** □, **K** × and **L** ○. Mesh uses a temporary profile with cheats and memory cards disabled. The kit contains unified translations only. Mesh rejects unsupported images, including cheat editions. Avoid pausing or loading a save state.

**語音及再戰**　在瀏覽器加入語音，可靜音或按住 V 發言，對戰時亦可按住 R3。四人完成一局後，核對結果碼，兩分鐘內全數同意便可留房再戰。  
**Voice and rematch**　Join voice in the browser. You can listen, mute or hold **V** to talk. During battle you can also hold **R3**. If all four finish, compare result codes and vote within two minutes to play again in the same room.

> **電腦版全房語音 · Desktop room chat**  
> 房內所有人都聽到你講嘢。Everyone in the room can hear you when you speak.

### 一人斷線，電腦接手 · Mesh CPU takeover

只限電腦版對戰進行中。一人斷線（包括房主），餘下三人仍然同步，電腦就可以接手。再有一人斷線、紀錄不符或逾時，對戰即告結束。電腦接手打完一局後，請重新開四人房。

During active desktop combat, if one player drops out, even the host, a CPU can take over if the other three players stay in sync. Finish the round as **2v1 + CPU**. A second loss, mismatch or timeout ends the battle. Stay connected during setup and results. **Create a new four-player room after a CPU finish.** The translation patch alone cannot take over a seat.

### 連線貼士 · Connection tips

- 找不到房間時，核對版本、網絡、模式及邀請。避免使用會隔離裝置的訪客 Wi-Fi。  
  Check the version, LAN, mode and invitation. Avoid guest Wi-Fi that isolates devices. If the check fails, pause other downloads and try again.
- 快速配對只搜尋區域網絡內的公開房，優先選人數多、延遲低的房間。沒有合適房間時會建立公開房。  
  **Quick match** prefers compatible public LAN rooms with more players, then lower latency. If none pass, it creates a public LAN room. There is no internet matchmaking.
- 玩家編號及封鎖名單儲存在本機，請勿分享個人設定。  
  Your random player ID and block list are local. Keep your profile private. You can block recent players after leaving.
- 只測試連線時，所有電腦都要選取相同模式。Android 只可匯入、套用補丁及測試房間。  
  Select **Room check** on every desktop to check your connection without starting PCSX2. [Android](Android.md) supports patching and room checks only. iOS and iPadOS are unsupported.

<details>
<summary>機體及戰場 · 66 selectable units and variants · 40 stages</summary>

**Units and variants** · Gundam, Guncannon, GM, Zaku I, Zaku II, Char's Zaku, Gouf, Dom, Rick Dom, Gelgoog, Char's Gelgoog, Gyan, Gogg, Acguy, Z'Gok, Char's Z'Gok, Zock, Guntank, Zeong, Gundam Ground, GM Ground, Gundam Mk-II, GM II, Rick Dias, Hyaku Shiki, Nemo, Z Gundam, Methuss, Dijeh, Hizack, Galbaldy Beta, Marasai, Messala, Asshimar, Gaplant, Psycho Gundam, Gabthley, Hambrabi, Palace Athene, Barzam, Psycho Gundam Mk-II, Byarlant, Baund Doc, Bolinoak Sammahn, The O, Gaza C, Qubeley, Baund Doc (B), Rick Dias (B), Hizack (B), Super Gundam, ZZ Gundam, Qubeley Mk-II, ZZ Gundam (B), Elmeth, Ball, Braw Bro, Grublo, Zakrello, Bigro, Big Zam, Adzam, G-Fighter, G-Bull, G-Sky, G-Defenser

**Stages** · Green Noa 1, Jaburo, Hong Kong City, Kilimanjaro Base, Moon, Inside Colony Laser, Orbit, Side 2 Area, Green Noa Sector, Zedan Gate Sector, Gryps Sector, Kennedy Port, Dakar, Jaburo Depths, Odessa, Belfast, Seattle, Grand Canyon, Pacific, Von Braun, Axis Sector, Jaburo 2, Black Sea Forest, Zedan Gate 2, Axis Surface, Side 7, New Yark, Atlantic, Taklamakan, Himalayas, Texas Colony, Luna II, Solomon, A Baoa Qu Ext., A Baoa Qu Int., Orbit 2, Side 6 Sector, Solomon Sector, A Baoa Qu Sector, Hong Kong City 2

| Battle environment | Available units | Stages |
| --- | --- | --- |
| Ground | 58 | Green Noa 1, Jaburo, Hong Kong City, Kilimanjaro Base, Kennedy Port, Dakar, Odessa, Seattle, Grand Canyon, Black Sea Forest, Side 7, New Yark, Taklamakan, Himalayas, Texas Colony, Hong Kong City 2 |
| Space | 52 | Moon, Inside Colony Laser, Von Braun, Axis Surface, Luna II, Solomon, A Baoa Qu Ext. |
| Space | 51 | Orbit, Side 2 Area, Green Noa Sector, Zedan Gate Sector, Gryps Sector, Axis Sector, Zedan Gate 2, Orbit 2, Side 6 Sector, Solomon Sector, A Baoa Qu Sector |
| Ground | 54 | Jaburo Depths |
| Ground | 59 | Belfast, Pacific, Jaburo 2, Atlantic |
| Space | 45 | A Baoa Qu Int. |

Ground and space use different rosters. Gouf and Dom are ground units. Rick Dom and Zeong require space. Some venues further restrict large units or underwater craft. The stage preview lists each valid choice. A (B) suffix distinguishes a second in-game variant with the same translated name. Mesh cancels the launch if the actual lineup differs. Rematch opens a new selection. All peers must stay connected during setup and at the results screen.

</details>

<a id="quick-guides"></a>

## 台灣繁中 · 日本語

**台灣繁中**　宇宙世紀模式新增六段過場字幕、作戰說明標題與機體強化提示。離開設定後，秘技選項會保留。等時間軸可以操作後按 SELECT，再按 × 關閉。請用自己的日版原始 ISO 重新套用補丁。連線時，四人都要使用同一版 Mesh。

**日本語**　宇宙世紀モードのイベント字幕、作戦説明の見出し、機体強化の案内を各言語に翻訳しました。設定画面から戻ってもオフライン用の設定が保持されます。日本版の未変更の ISO にパッチを適用し、古いステートを読み込まずに起動してください。通信対戦では全員が同じバージョンの Mesh を使用してください。

<a id="disc-checks"></a>

## 光碟核對 · ISO and patch checks

PCSX2 的 CRC 只用來識別遊戲執行檔。匯入譯本時，Mesh 會核對整個 ISO 的 SHA-256。核對失敗時，請從日版原檔重做，切勿疊加補丁。  
PCSX2 CRC identifies the game executable. Mesh checks the whole ISO by SHA-256. If it differs, start again from the original Japanese ISO. Never stack patches.

**SLPS-25419 v1.01** · 日版原碟 / Original Japanese ISO  
SHA-256 `ad66c7954982d37930b151de61aea12527b81e9dd7f64b8bc81de5079dc11c0b`  
CRC-32 `20DBFDC4`

| 譯本 · Language | 修訂 · Revision | PCSX2 CRC | ISO CRC-32 | 翻譯版 · Translated ISO SHA-256 |
| --- | --- | --- | --- | --- |
| zh-HK | v11 | `5AD97A88` | `05800A09` | `e73b14bc905d839e6fc1cee0abb7b8ef446e1fa510ba4e0381fa11740b0e7379` |
| zh-TW | v8 | `5AF3244C` | `5C1BF89A` | `4fb86d137c663b6a1cc533428a9f4672e76901ada0abdabff8fcfda4c79472ae` |
| en | v8 | `893FE65B` | `D9501003` | `727eb015f7d988a8dec347a693f8ab271404938777d4519b3bbfb90dc8efa3ec` |

| 補丁 · Patch | BPS SHA-256 |
| --- | --- |
| `GvZ-zh-HK-v11.bps` | `0d88cf25fb4ff609b14124dc55e0e70b96ab58b964a47e81119cce3211f7794d` |
| `GvZ-zh-TW-v8.bps` | `9b637894dfb5fd2f7dceec79889e6994b146d056b4348172544b3e0e3a3f4e50` |
| `GvZ-en-v8.bps` | `4344269ce12f0ec13f97d0da17e260f6513f8dc3fdb8059c160fc6da9dac8134` |

## 翻譯與授權 · Translations and licensing

**[支持我們 · Support CC Dev Project](https://ko-fi.com/ccdevprj)**

鍾意《GVSG》嘅翻譯？歡迎留低少少心意，請我哋飲杯咖啡，或者請貓貓食零食。多謝你支持翻譯校對同四人連線測試！贊助全屬自願，補丁同 Mesh 都可以免費使用。

Enjoying the GVSG translation? Leave a tip, buy us a coffee or treat the cats. Your support helps us review translations and test four-player matches. The patches and Mesh are free for everyone.

[![Leave a tip, buy us a coffee or treat the cats on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ccdevprj)

**© 2026 CC Dev Project** · [CC Dev Project Noncommercial License 1.0](LICENSE.md)

歡迎為本授權涵蓋的作品建立分支、翻譯及免費分享。請保留署名和授權條款，註明修改內容。**禁止商業銷售本授權涵蓋的全部或任何部分。**

You may fork and translate the covered work and share your changes for free. Credit CC Dev Project, identify changes, label unofficial versions and keep the license and applicable third-party notices. Share your changes under the same terms. **Commercial sale of any covered part is prohibited**, including paid downloads, subscriptions, bundles and preinstalled copies.

翻訳やフォークを歓迎します。クレジットとライセンスを残し、変更点を明記したうえで無料で配布してください。**対象物の全部または一部の商業販売は禁止です。**

Independent fan project. The terms cover CC Dev Project’s original contributions to this revision. Earlier grants remain valid. Third-party components, fonts, game content and trademarks remain subject to their owners’ rights.
