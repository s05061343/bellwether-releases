# Bellwether

[下載安裝程式與查看版本紀錄](https://github.com/s05061343/bellwether-releases/releases)

在要安裝的版本下展開 **Assets**，依作業系統與處理器選擇一個檔案。預覽版標有 Pre-release。

| 平台 | 安裝檔 |
| --- | --- |
| Windows x64 | `Bellwether-Setup.exe` |
| Windows ARM64 | `Bellwether-Setup-arm64.exe` |
| macOS Apple Silicon | `Bellwether-arm64.dmg` |
| macOS Intel | `Bellwether-amd64.dmg` |
| Ubuntu 24.04 x64 | `bellwether-amd64.deb` |
| Linux RPM x64 | `bellwether-x86_64.rpm` |
| Linux AppImage x64 | `Bellwether-x86_64.AppImage` |

## 升級與驗證

從 0.4.0 升級請先儲存工作、備份資料並完全退出 Bellwether，再手動執行對應安裝程式。Windows 若已啟用常駐，請從系統匣退出。

0.4.1 起可在「設定 → 更新」免登入檢查公開版本。若要接收預覽版，更新通道請選「包含預覽版」。切換通道只會檢查版本。

內建更新使用 `update.json` 的 Ed25519 簽章及檔案 SHA-256 驗證下載。手動安裝時可將雜湊與同一版的 `SHA256SUMS.txt` 比對。在 Windows 下載資料夾開啟 PowerShell，以 x64 為例執行 `Get-FileHash .\Bellwether-Setup.exe -Algorithm SHA256`。

本倉庫僅供發行使用。GitHub 自動產生的 Source code 壓縮檔沒有應用程式。更新清單簽章與 Windows 程式碼簽章、macOS 公證各自獨立。
