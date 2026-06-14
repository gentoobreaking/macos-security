# csrutil 是 macOS 用於管理系統完整保護 (SIP) 的終端機命令列工具

- 確認狀態：csrutil status
- 關閉 SIP：csrutil disable
- 開啟 SIP：csrutil enable

### 基於安全考量，變更 SIP 設定必須在 macOS 復原模式 (Recovery Mode) 下進行，具體步驟如下：

1. 關機
2. 進入復原模式
   長按電源鍵直到看見「啟動選項」，點擊「選項」並繼續。
3. 開啟終端機
   輸入 csrutil disable (關閉) 或 csrutil enable (開啟) 

