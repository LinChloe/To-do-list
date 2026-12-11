# 主題
私下side project研究方向

## 必備描述
專案背景：為什麼選擇這個專案
Spec 文件：完整的規格定義
開發過程：詳細的實作步驟
AI 協作紀錄：關鍵的 Prompt 和對話
踩坑經驗：遇到的問題和解決方案
成果展示：最終產品和原始碼連結
經驗總結：可複用的模式和技巧

>  搞東西、研究自己遇到的問題

## 想嘗試的技能
* 單元測試。設置一個 CI/CD
* 嵌入式系統
* 我們同樣以 Web Application 領域來說，有些基礎練習是得依賴重造輪子來達成的。例子：實作一個 MVC 或 MVP 或 MVVM 或 MV Whatever 的 Framework。你怎麼去設計 route，或你去分析既有框架的 route 還有 template engine 來組裝出你自己的 Framework。
* 學習 AWS / k8s 這類工具
  
## 想完成的事物
* 旅遊app(參考鹿人)
* 遊戲插件
1. 防禦與藍隊（Blue Team / SecOps）

• 居家或個人網路流量監控儀表板：用 Raspberry Pi 或舊電腦抓封包（Suricata / Zeek / tcpdump），搭配 Grafana 視覺化異常連線、DNS 查詢或連往可疑 IP 的狀況。
• 自動化日誌分析與告警機器人：串接 Auth log、Nginx log 或雲端稽核日誌，偵測暴力破解或異常登入後，自動推播摘要到 Discord / Telegram / Slack。
• 個人密碼或憑證外洩檢查工具：利用 Have I Been Pwned 的 k-Anonymity API，寫一個本機 CLI 或小工具幫自己或親友批次檢查常用帳號／密碼是否曾外洩（注意全程在本地比對明文／雜湊，不外傳）。

2. 紅隊、滲透與漏洞研究（Red Team / AppSec）

• 針對特定框架的自動化漏洞／設定檢測腳本：挑一個你熟的語言或框架（例如 Next.js、FastAPI、Docker 設定），寫小工具檢查常見 misconfiguration（如開放 CORS、弱密碼、敏感檔案洩漏）。
• Web 漏洞靶場與修補對照站：自己做一個故意留有 SQLi、XSS、SSRF 或 IDOR 的小網站，並把「漏洞版」與「修補版」放在一起，寫清楚攻擊原理與防禦寫法，面試時很有說服力。
• 惡意連結／釣魚網頁特徵分析器：輸入可疑網址，自動檢查網域註冊天數、重新導向鏈、表單欄位、常見品牌關鍵字與可疑 JS 行為，給出風險分數。

3. 資安維運與開發者工具（DevSecOps / Tooling）

• Git Commit 敏感資訊 Pre-commit 檢查器：在 commit 前掃描 API Key、私鑰、Token 或高熵字串，避免不小心推上 GitHub。
• SBOM 與開源套件弱點追蹤小幫手：針對自己平時寫的專案，定期跑套件漏洞掃描並整理成易讀的待修清單。
