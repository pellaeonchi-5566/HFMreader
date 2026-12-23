# HFMR V2.0.2 — Experimental Public Pre-release

**[Download for Windows x64 · 下載完整 ZIP](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.0.2-public.1/HFMR_V2.0.2_public_WIN64.zip)** · [SHA-256](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.0.2-public.1/SHA256SUMS.txt) · [Release notes · 發行說明](https://github.com/pellaeonchi-5566/HFMreader/releases/tag/v2.0.2-public.1)

Build 13 · Free Mercedes-Benz HFM diagnostic research tool by **Pellaeon Chi** · [繁體中文](#繁體中文)

**This build is awaiting vehicle testing.** It includes 12 experimental Bosch and VDO ECU profiles. A listed profile does not guarantee that your car will connect or that every reading is accurate.

## What's new

- HFMR now limits how much leftover data it handles during wake-up and checks where each exchange begins and ends.
- For the known Bosch 41/00 profile, interrupted reads can recover only after the ECU returns the same complete identity. Recovery attempts are limited. An uncertain fault-clear command is never repeated automatically.
- The English fault reference includes 128 definitions with limited applicability. Unverified definitions stay marked as unknown. Fault numbers and raw bits are preserved.

## First run

Verify the ZIP checksum, extract everything to a new folder and run `CHECK.cmd`. Wait for **CHECK PASS**. This checks the software offline. Run `START.cmd` and press **F7** for simulated practice without a car or cable.

For a vehicle test, install the appropriate CH340/CH341 or FTDI driver, verify wiring and power, and close other diagnostic tools. Use F5 to refresh ports, Tab to select COM and F2 to connect. F3 shows live data, F4 fault codes and F6 raw values. Stop if the ECU is unknown or communication fails. See `操作卡.txt` in the ZIP.

## Please share your test logs, even when everything works

We have access to only a few cars. Successful logs help us compare ECU and adapter combinations. Partial reads and failed connections show us where communication stops. **You do not need to clear faults to help.**

1. Press Esc to stop and F10 to exit. Keep the original `logs` folder. In V2.0.2, F7 selects simulation. Keep practice sessions separate from vehicle results.
2. Review a copy of the relevant session, remove personal details and ZIP the reviewed files. Nothing uploads automatically. Public attachments are visible to everyone.
3. [Submit vehicle results and logs](https://github.com/pellaeonchi-5566/HFMreader/issues/new?template=vehicle-test.yml). Include V2.0.2 build 13, model, year, engine, ECU part number, adapter, Windows version and outcome. Attach the ZIP if comfortable. If no log was created, tell us the last step and any error message.

## 繁體中文

**[下載 HFMR V2.0.2 完整 ZIP](https://github.com/pellaeonchi-5566/HFMreader/releases/download/v2.0.2-public.1/HFMR_V2.0.2_public_WIN64.zip) · 本版仍待實車驗證。** 內含 12 組 Bosch、VDO 實驗性 ECU 設定，列入設定仍不代表一定能連線或每項讀值都正確。

這次加強喚醒時的殘留資料處理，並檢查每筆通訊的起點與結尾。已知 Bosch 41/00 讀取中斷時，可有限次重新連線，完整 ECU 身分必須一致才能繼續。清碼結果不明時，程式不會自動重送。另提供 128 筆有適用範圍限制的英文故障定義，未確認的項目保留未知標示、編號及原始位元。

核對 SHA-256 後完整解壓到新資料夾，執行 `CHECK.cmd`，確認 **CHECK PASS**。這只代表離線檢查通過。開啟 `START.cmd` 後按 **F7**，沒有車和線也能練習。接車前請閱讀包內的 `操作卡.txt`，安裝對應的 CH340/CH341 或 FTDI 驅動，確認接線、供電及 COM，並關閉其他診斷工具。遇到未知 ECU 或通訊失敗請停止。

### 成功、部分成功、讀取失敗或完全連不上，都歡迎回傳 LOG

我們能接觸的實車有限。成功紀錄能協助比對不同 ECU 和轉接器，失敗紀錄則能幫忙找出通訊中斷的位置。**不需要為了回報而清碼。**

1. 按 Esc 停止、F10 離開，保留原始 `logs` 資料夾。請將模擬與實車紀錄分開。
2. 複製這次測試的紀錄，檢查並移除個資後再壓成 ZIP。程式不會自動上傳，公開附件任何人都能下載。
3. [填寫測試結果並自願附上 LOG](https://github.com/pellaeonchi-5566/HFMreader/issues/new?template=vehicle-test.yml)。請註明 V2.0.2 build 13、車型、年份、引擎、ECU 料號、轉接器、Windows 版本與結果。若沒有產生 LOG，留下最後操作步驟和錯誤訊息也很有幫助。

## Need help getting started?

Extract the **entire ZIP** first. In Claude Code or Codex, open the extracted folder containing START.cmd as your workspace. Keep all subfolders together. You can paste this request in your own language:

> Read the included instructions for this exact HFMreader edition. Explain the controls in my language, check which files and drivers I need, and help me run only the documented offline checks. Explain any errors. Do not open a COM port, start a vehicle session, confirm any prompt, remove a lock or upload logs. Stop and ask me if anything is unclear.

Use a fresh copy without personal logs. You do not need to post the folder online. AI assistance depends on your setup and cannot verify physical wiring or authorize a vehicle test. Keep connection decisions and confirmations in your own hands.

**繁體中文**　完整解壓後，用 Claude Code 或 Codex 開啟含 EXE 的整個資料夾，貼上上方提示即可請 AI 用中文說明按鍵、檢查檔案及協助離線測試。請用尚未產生私人 LOG 的乾淨副本，實車接線及確認由本人負責。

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
