# HFMR V2.1.2 — Experimental Public Pre-release

**[Download Windows x64 · 下載完整 ZIP](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.1.2-public.1/HFMR_V2.1.2_public_WIN64.zip)** · [SHA-256](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.1.2-public.1/SHA256SUMS.txt) · [Release notes · 發行說明](https://github.com/pellaeonchi-5566/HFMreader/releases/tag/v2.1.2-public.1) · [繁體中文](#繁體中文)

**Build 21 · Windows x64 · English / 繁體中文 · Pellaeon Chi**

Free Windows software for Mercedes-Benz HFM diagnostics and voluntary compatibility research. No automatic uploads.

## What we tested on a car

On 26 December 2026, **V2.1.0 build 18** recorded about 17 minutes on one **Bosch 41/00**. Live logging continued through engine start and warm-up. The connection dropped at shutdown and recovered in about four seconds. After an engine-off clear, both fault banks read empty. There was no simultaneous factory-tool comparison.

### Real-world vehicle recording available for download

We have made our approximately 17-minute real-world diagnostic recording publicly available for reference, research and comparison.

- Vehicle: 1993 Mercedes-Benz W124 300E 2.8
- Engine: M104
- ECU: Bosch HFM 013 545 13 32 (41/00)
- Interface: CH340 KKL
- Software: HFMR V2.1.0 Build 18

The package includes raw communication logs, interactive HTML charts, Excel and CSV exports.

You can explore the recorded data without connecting to a vehicle.

[Download vehicle recording (14.09 MB)](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.1.2-public.1/HFMR_V2.1.0_Bosch_41-00_vehicle_log_20261226.zip) · [SHA-256](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.1.2-public.1/SHA256SUMS_vehicle_log_20261226.txt)

**V2.1.2 build 21 has only been tested offline.** We especially need reports from other 41/00 cars, 45/00, 43/44 and VDO owners. [Share a reviewed log or a short report](https://github.com/pellaeonchi-5566/HFMreader/issues/new?template=vehicle-test.yml) even if everything worked or you could not connect. Reading and logging are enough.

## Changes since V2.1.0

- **Ctrl+W** opens a waveform view. Select up to six signals with the arrow keys and Enter. Choose 30 seconds or five minutes. A large green dot means on and red means off. A stale reading appears as gray text without a dot.
- **F4** refreshes both fault banks while pinned values continue sampling, including during the clear confirmation prompt. Polling rates vary.
- **Important:** The previous RPM block on fault clearing was removed. The app can now accept a clear with the engine running. This behavior has not been vehicle-tested. Do not use it for this study. Clearing changes ECU memory and can erase diagnostic evidence.

## Record the signals you care about

Select a tile before connecting or during a session. Click it or use Tab and Space. A red dot marks a pinned signal. Switch pages and the selected signals keep recording. Press **K** to mark an event, then choose **View records** to compare trends in a local HTML chart, Excel workbook or CSV. Export also works during recording.

- **F1** switches languages. Ctrl+D toggles day/night mode. F12 toggles full screen. The header and larger tiles make ECU names and values easier to read.
- On first use of a profile (except the known Bosch 41/00 identity), HFMR attempts an initial survey including identification, equipment, fault memory and a data round. Bosch 45/00 uses whole groups. Pin all requests all 18 groups. More groups can slow updates.
- The 12 experimental Bosch and VDO profiles do not guarantee compatibility. Earlier vehicle results do not validate this build. Samples are taken at different times. Gaps and unknown fault definitions are intentional. Fault reference text is in English where available.

## Start here

1. Verify SHA-256, extract the entire ZIP to a new writable folder and run CHECK.cmd. Wait for CHECK PASS. This is an offline check. Run START.cmd, press F1 for English if needed, then F7 for synthetic practice. Confirm simulation mode before pressing F2.
2. For a vehicle session, park safely, confirm wiring and power, install the matching CH340/CH341 or FTDI driver and close other diagnostic tools. F5 refreshes ports. Select COM with Tab and press F2. F3 shows live data, PgUp/PgDn changes pages, F4 reads faults and F6 shows raw details. Stop on an unknown ECU or communication failure.
3. No fault clearing is needed for research. Clear only with owner consent, ignition on, engine stopped and stable power. Save the initial codes, follow F8, F9 and F11 once, then verify both banks with F4. Never repeat an uncertain clear.

## Successful and failed sessions both help

Press Esc, wait for recording to stop and exit with F10. Keep the original logs folder. Review a copy of the relevant JSONL files for identifiers, labels and paths, redact personal details and ZIP the reviewed copy. Keep simulated sessions separate. Nothing uploads automatically. Public attachments are visible to everyone.

[Submit test results and logs](https://github.com/pellaeonchi-5566/HFMreader/issues/new?template=vehicle-test.yml) with version, model/year, engine, ECU, adapter, Windows version, selected signals and outcome. A successful trace helps compare sampling across vehicles. Partial reads and failed connections show where communication stopped. If no log exists, describe the last step and error. Sharing is voluntary.

## 繁體中文

**實車紀錄來自 V2.1.0 build 18。** 2026 年 12 月 26 日，一輛 Bosch 41/00 連續測試約 17 分鐘，連線發動到暖車持續記錄。熄火時斷線一次，約 4 秒後自動接回。引擎停止後清碼，兩區讀回皆空。當次未與原廠工具同步比對。

### 實車診斷紀錄開放下載

我們公開提供約 17 分鐘的完整實車診斷紀錄，歡迎下載參考、研究及交叉比對。

- 測試車輛：1993 Mercedes-Benz W124 300E 2.8
- 引擎：M104
- ECU：Bosch HFM 013 545 13 32（41/00）
- 診斷線材：CH340 KKL
- 測試版本：HFMR V2.1.0 Build 18

資料包包含原始通訊紀錄、互動式 HTML 曲線圖、Excel 及 CSV 匯出資料。

即使手邊沒有車輛，也可以直接瀏覽實際的診斷數據與變化趨勢。

[下載實車紀錄（14.09 MB）](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.1.2-public.1/HFMR_V2.1.0_Bosch_41-00_vehicle_log_20261226.zip) · [SHA-256](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.1.2-public.1/SHA256SUMS_vehicle_log_20261226.txt)

**V2.1.2 build 21 已做離線測試，尚未接車。** 歡迎其他 41/00，以及 45/00、43／44 和 VDO 車主[分享測試紀錄](https://github.com/pellaeonchi-5566/HFMreader/issues/new?template=vehicle-test.yml)。成功、部分成功、失敗或連不上都很有幫助。只需讀取與記錄，不必清碼。

- Ctrl+W 開啟波形頁，方向鍵與 Enter 可選最多六項，時間範圍可切換 30 秒或 5 分鐘。大圓點綠色為開、紅色為關。舊值顯示灰字，不顯示圓點。
- F4 自動更新兩區故障碼，等待清碼確認時也會繼續採樣釘選項目。
- **重要變更**　新版移除清碼時的轉速限制，引擎運轉時也可能接受清碼。此行為未經實車驗證，請勿在本次研究中嘗試。清碼會改變 ECU 記憶內容，可能清除診斷證據。

 內含 12 組 Bosch 與 VDO 實驗設定，實際相容性及讀值仍待核對。故障碼採適用範圍有限的英文參考定義，未確認者保留未知標示。

1. 核對 SHA-256，完整解壓到新的可寫入資料夾，執行 CHECK.cmd，確認 CHECK PASS。開啟 START.cmd，F1 切換中英文，Ctrl+D 切換日夜，F12 全螢幕。按 F7 確認為模擬模式後，F2 可離線練習。
2. 連線前或讀取中，點選數值格或用 Tab、空白鍵加入持續記錄。紅點表示換頁後仍會取樣。K 加入標記，「看紀錄」可在記錄中或停止後匯出 HTML 曲線、Excel 和 CSV。新版放大數字並簡化頁首與 ECU 名稱。
3. 接車前停妥，核對供電及接線，安裝 CH340／CH341 或 FTDI 驅動，關閉其他診斷工具。F5 更新，Tab 選 COM，F2 連線。首次使用該 ECU 設定時（已知 Bosch 41/00 身分除外），會嘗試讀取身分、配備、故障碼和一輪資料。F3 即時值，PgUp／PgDn 翻頁，F4 查看兩區故障碼，F6 看原始值。45 全車全選會讀 18 組，更新可能變慢。各欄取樣時間不同，空白不代表零。
4. 未知 ECU 或通訊失敗請停止。回報不需清碼。若確需清碼，須車主同意、引擎停止、點火 ON、供電穩定。先保存故障碼，依畫面 F8、F9、F11 確認一次，F4 核對兩區。結果不明勿重送。
5. Esc 停止並等待結束，F10 關閉。保留 logs 原件，將實車與模擬分開，檢查本次 JSONL 副本的識別資訊、標籤與路徑，移除個資後再壓成 ZIP。程式不自動上傳，公開附件人人可見。
6. **成功、部分成功、失敗或連不上都歡迎[自願回報結果與 LOG](https://github.com/pellaeonchi-5566/HFMreader/issues/new?template=vehicle-test.yml)**。請附版本、車型年份、引擎、ECU、轉接器、Windows 版本、勾選項目及結果。若未產生日誌，提供最後步驟與錯誤訊息也有幫助。

[Previous release · V2.1.0 舊版](https://github.com/pellaeonchi-5566/HFMreader/releases/tag/v2.1.0-public.1)

## Need help getting started?

Extract the **entire ZIP** first. In Claude Code or Codex, open the extracted folder containing START.cmd as your workspace. Keep all subfolders together. You can paste this request in your own language:

> Read the included instructions for this exact HFMreader edition. Explain the controls in my language, check which files and drivers I need, and help me run only the documented offline checks. Explain any errors. Do not open a COM port, start a vehicle session, confirm any prompt, remove a lock or upload logs. Stop and ask me if anything is unclear.

Use a fresh copy without personal logs. You do not need to post the folder online. AI assistance depends on your setup and cannot verify physical wiring or authorize a vehicle test. Keep connection decisions and confirmations in your own hands.

**繁體中文**　完整解壓後，用 Claude Code 或 Codex 開啟含 START.cmd 的整個資料夾，貼上上方提示即可請 AI 用中文說明按鍵、檢查檔案及協助離線測試。請用尚未產生私人 LOG 的乾淨副本，實車接線及確認由本人負責。

---

<details>
<summary>Earlier versions · Lite V2 and 41/45 Extended_d RC1 · 舊版下載與操作說明</summary>

## HFMreader Lite V2 — Experimental Public Test

**繁體中文：請先閱讀 [Lite 中文操作卡](LITE_START_ZH_TW.md)。這次改用較簡單的 ECU 辨識與故障碼工具，邀請車友協助蒐集成功或失敗的紀錄；尚未證實全面跨車相容。**

Free Windows software by **Pellaeon Chi** for voluntary Mercedes-Benz HFM compatibility research. Lite focuses on **ECU identification, fault-memory reading and local logs**. It also retains an explicitly confirmed experimental fault-clear operation. It is not a read-only tool and is not a replacement for a qualified diagnostic system.

## Development update · Bosch 41/00 and 45/00

We are testing a separate Windows build for Bosch **0135451332 (41/00)** and **0165455532 (45/00)**. It checks the ECU identity before collecting fault memory and live data. The new build has passed offline tests with simulated communication. We still need vehicle tests to verify the connection and compare the readings against independent measurements. The purpose of the 45/00 F9 sequence is still under review.

**[Download the 41/45 Extended_d RC1 research preview](https://github.com/pellaeonchi-5566/HFMreader/releases/tag/hfmr-41-45-extended-d-rc1)** · Windows x64, FTDI KKL, Traditional Chinese UI with an English guide. This build has not been tested on a vehicle. Read the F9 and fresh-connection limitations before testing. We welcome reviewed logs from successful, partial and failed attempts. See the release for reporting instructions.

**Lite V2 remains available separately.** The 41/45 candidate is not in the Lite ZIP. If you own either ECU, please [open an issue](https://github.com/pellaeonchi-5566/HFMreader/issues/new/choose) with your model, year, engine, ECU part number and adapter. A text report is enough. Please omit your VIN and adapter serial number.

**繁體中文**　[41/00 與 45/00 的即時讀值候選版](https://github.com/pellaeonchi-5566/HFMreader/releases/tag/hfmr-41-45-extended-d-rc1)已通過離線測試，仍待實車核對。現有 Lite V2 下載包不含此功能。歡迎有這兩款 ECU 的車友透過 Issues 留下車型、年份、引擎、ECU 料號及轉接器型號，請略去車身號碼與轉接器序號。成功或失敗都歡迎附上檢查過的 LOG，公開附件任何人都能下載。

## 2026-11-29: Lite V2

Every fault read or confirmed clear starts a fresh connection and rechecks the complete ECU identity before proceeding. This addresses the identification-to-fault-operation handoff; failed control commands are not automatically replayed. The latest owner-ECU retest completed two full empty fault scans, but sent no erase command. Cross-ECU compatibility remains unproven. See [release notes](RELEASE_NOTES.md).

**Lite V2 is the second Lite edition, not the separate full HFMreader V2 project.** [Previous Lite V1](https://github.com/pellaeonchi-5566/HFMreader/releases/tag/lite-v1-public.1) remains available.

## Why a simpler tool?

I overestimated how far the results from my own ECU could be generalized. Successful ECU identification, or a plausible-looking value, did not prove that another ECU was being read and decoded correctly. I should have made that distinction clearer.

The earlier full V1 releases and V2 development work have not established broad HFM compatibility. Other vehicles exposed initialization failures and incorrect or unverified readings. Rather than claim that these problems are solved, I am asking owners to try this narrower Lite workflow and share evidence. The goal remains software that can work correctly across different HFM ECUs.

## Download one complete Windows ZIP

**[Download HFMreader Lite V2 Public Test](https://github.com/pellaeonchi-5566/HFMreader/releases/download/lite-v2-public.1/HFMreader_Lite_V2_public.1_WIN64.zip)** · [Release and SHA-256](https://github.com/pellaeonchi-5566/HFMreader/releases/tag/lite-v2-public.1)

Extract everything to a writable local folder. Keep **HFMreader_Lite.exe and `_internal` together**. No Python installation is required. Do not use GitHub's automatically generated Source code ZIP as the application.

Run `CHECK_PC.cmd`, then `SIMULATE.cmd` to learn the interface without a car or cable. Simulation does not validate a driver, wiring or ECU. For a vehicle, use `Start_Lite.cmd`. See [QUICK_START.md](QUICK_START.md).

The [older full releases](https://github.com/pellaeonchi-5566/HFMreader/releases/tag/v1.1.2-field.2) remain available as historical experiments. Their live-data displays and adaptation-reset functions are not features of Lite.

## Hardware

- Windows 10/11 x64 and a correctly installed USB KKL 409.1 K-Line interface with a COM port.
- An OBD female-to-banana breakout cable and verified vehicle-specific pinout.
- The owner's purchase record lists the working interface as **CH340T-based**. Chipset labels, identical blue cases and driver names do not establish compatibility; this is part of the research. Do not assume ELM327 or Bluetooth adapters are interchangeable.

PC USB → USB KKL interface → passive breakout cable → vehicle diagnostic sockets.

![KKL interface reference](images/kkl-interface-reference.jpg)
![Banana breakout cable reference](images/banana-breakout-reference.jpg)

These product reference photos were supplied by Pellaeon Chi. Identify each lead by its electrical function and connector pin, not color alone. See [HARDWARE_CONNECTION.md](HARDWARE_CONNECTION.md) before connecting; the documented W124 pinout is not a universal Mercedes-Benz pinout.

## Lite controls and limits

| Key | Action |
| --- | --- |
| F1 | Connect and read ECU identification |
| F2 | Disconnect and package local logs |
| F3 | Read fault memory, retaining raw bytes and current/stored status |
| F4 | Request fault clearing with confirmation, pre-clear archive and readback |
| F6 | Switch Chinese/English interface |
| F7 | Export logs |
| Esc | Close and package logs |

Unknown or suppressed fault bits remain visible. Incomplete communication is not reported as an empty successful scan. Descriptions come from the previously approved independent catalog and retain scope notes; unverified definitions stay explicitly unknown. Codes 121/122 additionally have no verified definition in this catalog. Numbers and raw responses remain available.

Lite has no live-data dashboard, adaptation reset, actuator test or coding UI. Its broader read/clear branches are **controlled-test candidates**, not universally vehicle-qualified procedures. Clear only when you intend to erase fault memory, with ignition on and engine stopped; do not clear simply to submit a report. Failed or ambiguous control operations are not automatically resent. See [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Contribute Your Test Logs

**Successful, Partially Successful, Failed and Connection Failed results are all useful.** Even a completely successful session helps establish which ECU/interface combinations work. Engineers are welcome to analyze the evidence and suggest improvements.

Use **F7**, or disconnect/close, then inspect the generated `HFMreader_V2_*.zip` under `logs/lite`. That filename is inherited from the shared log collector; it does not mean you ran the full V2 application. Keep the entire folder locally, including failures and pre-clear archives. Simulation evidence is separately stored in `logs/lite_simulation`.

Open [Submit Vehicle Test Results & Logs](https://github.com/pellaeonchi-5566/HFMreader/issues/new?template=vehicle-test.yml), enter the vehicle/ECU/interface/software details once, select the outcome and optionally attach your reviewed ZIP. An independent tool's result is helpful if available. See [TEST_REPORTING.md](TEST_REPORTING.md).

Logs are never uploaded automatically. Submitting is voluntary and permits the HFMreader team to analyze ECU compatibility, diagnostic protocols and communication problems. Public attachments can be accessed by others. You may omit them or agree on a private transfer method first. Further team redistribution of original personal logs must remain within your consent.

</details>

## Free use

Freeware with privately retained source code. Personal use and normal workshop diagnostics are free, including ordinary labor charges. Unauthorized software resale/repackaging is prohibited. See [FREE_USE_TERMS.md](FREE_USE_TERMS.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Independent project; not affiliated with Mercedes-Benz, Bosch, VDO or adapter manufacturers. Copyright (c) 2026 **Pellaeon Chi** in original material; third-party rights remain applicable.
