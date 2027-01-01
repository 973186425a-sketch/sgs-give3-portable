GIVE3 / SGS 2v2 自動排位 · 跨電腦安裝

此套件包含程式、v4 模型、畫面辨識資料和錯誤提醒器。每台電腦都要有自己的雷電模擬器與遊戲登入；ZIP 不包含帳號、遊戲安裝檔或舊電腦的排位紀錄。

需要
- Windows 10/11 64 位元。
- 雷電 9，建立一個本機模擬器；名稱、索引和 ADB 序號要與啟動參數一致。
- 模擬器解析度設為橫向 1280×720，安裝並登入《三國殺》，進入 2v2 單人排位頁。
- 64 位元 Python 3.11。
- 只啟動一份 SGS 助手，並確保沒有其他程式控制同一個雷電實例。

安裝
1. 把 ZIP 完整解壓到固定資料夾，例如 C:\SGS-GIVE3；不要直接在 ZIP 裡執行。
2. 開啟 PowerShell，切到解壓後的資料夾。
3. 執行：
   powershell -ExecutionPolicy Bypass -File .\Install-SGS-Dependencies.ps1
   這會建立 .venv 並安裝 requirements.txt 的固定版本，不需要管理員權限。
4. 先開啟雷電。用該資料夾裡的 adb.exe 查本機裝置，例如：
   .\adb.exe devices -l
   預設安裝路徑可能是 C:\LDPlayer\LDPlayer9、D:\LDPlayer\LDPlayer9 或其他位置。

啟動
目前這台電腦的預設值是：雷電路徑 F:\LDPlayer\LDPlayer9、索引 16、模擬器名 sgs、ADB 127.0.0.1:5587。
另一台電腦請把參數換成它自己的實際值：
   powershell -ExecutionPolicy Bypass -File .\SGS-Until-Stop.ps1 -LDHome 'C:\LDPlayer\LDPlayer9' -LDIndex 0 -PlayerName 'sgs' -Serial '127.0.0.1:5555'

Serial 只接受本機 emulator-數字、127.0.0.1:連接埠或 localhost:連接埠。索引和模擬器名稱要看雷電多開器與 vms\config\leidian<索引>.config。啟動前確認遊戲停在「排位賽 → 2v2 → 單人匹配」；此啟動檔不限局數，會持續自動續排。要打完目前局後停止，取消遊戲中的「自動續排」或按助手的「暫停」。

錯誤提醒
第一次啟動助手後，另開 PowerShell 執行：
   powershell -ExecutionPolicy Bypass -File .\Watch-SGS-Alerts.ps1
新錯誤會彈出 Windows 提醒；舊紀錄不會重複提醒。提醒出現時回到 Codex 對話並貼上錯誤內容，讓助手檢查修復。此本機監視器不會定時呼叫模型；它不能直接喚醒 ChatGPT。

重要檔案
- give3.py、trial.py、ranked.py、pilot.py、decision.py、policy.py、device.py、vision_sgs.py：程式。
- model\v4.json、model\layout.json：決策模型。
- vision\rank.npz、vision\glyphs.npz：畫面辨識資料。
- logs\rank50_sgs：這台電腦自己的執行紀錄。ZIP 不包含舊電腦的紀錄，因此新電腦會建立自己的紀錄。

不要只複製 .py 檔；model 和 vision 資料夾也必須保留。不要同時在兩台電腦用同一個遊戲帳號自動排位。
