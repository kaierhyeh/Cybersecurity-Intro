# Cybersecurity Intro：雲端安全與零信任核心路徑（繁體中文）

本儲存庫為開源雲端安全、零信任架構（Zero Trust）與 DevSecOps 教學專案 [ChiefGyk3D/Clouds-Against-Humanity](https://github.com/ChiefGyk3D/Clouds-Against-Humanity) 中 **Core Path（核心路徑，共 21 篇）** 的繁體中文翻譯學習版（保留英文關鍵字與技術指令）。

- **分支與目錄結構**：
  - `zh-tw-core-path`（預設閱讀分支）：繁體中文譯本位於 [`docs/wiki-zh/`](docs/wiki-zh/)，原版英文 Wiki 完整保留於 [`docs/wiki/`](docs/wiki/)。
  - `main` 分支：維持原版英文狀態，方便隨時透過 GitHub Sync fork 與上游同步而不產生衝突。
- **圖表與連結說明**：文章中 22 張架構與流程圖皆已直接渲染為**繁體中文 Mermaid 圖表**，原版英文 PNG 折疊收納於各圖下方供對照；核心路徑 21 篇彼此之間的連結皆留在中文版，延伸主題則標註「（英文）」並連往 [`docs/wiki/`](docs/wiki/) 原文。
- **專有名詞對照**：閱讀前建議先瀏覽 [核心路徑專有名詞對照表（Glossary）](docs/wiki-zh/Glossary-Core-Path.md)；原版完整英文術語表見 [英文 Glossary](docs/wiki/Glossary.md)。
- **授權聲明**：原專案採 **Apache License 2.0** 授權（見 [`LICENSE`](LICENSE) 與 [`NOTICE`](NOTICE)），本儲存庫為其衍生繁體中文翻譯版本。

---

## 依序閱讀清單（共 21 篇）

> 原版預估總閱讀時間約 **3 小時 15 分鐘**。以下分為 4 個階段，建議由上往下依序閱讀並用檢查點自我檢核。

### 第一階段：基礎觀念 Primers（第 1～5 篇）

| 步驟 | 繁體中文頁面 | 對應原文 | 核心重點 |
|---:|---|---|---|
| 1 | [新手從這裡開始](docs/wiki-zh/Start-Here-If-You-Are-New.md) | [Start-Here-If-You-Are-New.md](docs/wiki/Start-Here-If-You-Are-New.md) | 將 Homelab 經驗對應到雲端名詞，建立零起點心智模型 |
| 2 | [什麼是雲端](docs/wiki-zh/What-Is-the-Cloud.md) | [What-Is-the-Cloud.md](docs/wiki/What-Is-the-Cloud.md) | 虛擬機／物件儲存／Serverless、公網暴露風險與共同責任模型 |
| 3 | [本專案必備的網路基礎](docs/wiki-zh/Networking-Basics-for-This-Project.md) | [Networking-Basics-for-This-Project.md](docs/wiki/Networking-Basics-for-This-Project.md) | 公／私網 IP、CIDR、連接埠、狀態式防火牆與零入站原理 |
| 4 | [身分、機密與零信任基礎](docs/wiki-zh/Identity-Secrets-and-Zero-Trust-Basics.md) | [Identity-Secrets-and-Zero-Trust-Basics.md](docs/wiki/Identity-Secrets-and-Zero-Trust-Basics.md) | Authentication vs Authorization、SSH 金鑰、機密外洩與 Zero Trust |
| 5 | [什麼是基礎設施即程式碼](docs/wiki-zh/What-Is-Infrastructure-as-Code.md) | [What-Is-Infrastructure-as-Code.md](docs/wiki/What-Is-Infrastructure-as-Code.md) | 告別 ClickOps，理解 OpenTofu 的 Provider、Plan/Apply、State 與 Drift |

### 第二階段：工具、成本與工程文化 Primers（第 6～9 篇）

| 步驟 | 繁體中文頁面 | 對應原文 | 核心重點 |
|---:|---|---|---|
| 6 | [Git、GitHub 與 Pull Requests](docs/wiki-zh/Git-GitHub-and-Pull-Requests.md) | [Git-GitHub-and-Pull-Requests.md](docs/wiki/Git-GitHub-and-Pull-Requests.md) | PR 審查流程、CI 自動把關、Commit SHA 鎖定與供應鏈防護 |
| 7 | [容器與 Docker 基礎（選讀）](docs/wiki-zh/Containers-and-Docker-Basics.md) | [Containers-and-Docker-Basics.md](docs/wiki/Containers-and-Docker-Basics.md) | 容器與 VM 差異、Docker Daemon 權限風險與無狀態化思維 |
| 8 | [雲端計費如何運作](docs/wiki-zh/How-Money-Works-in-the-Cloud.md) | [How-Money-Works-in-the-Cloud.md](docs/wiki/How-Money-Works-in-the-Cloud.md) | 雲端帳單失控原因與六道防線（帳單警示、上限與成本閘道） |
| 9 | [企業工程習慣](docs/wiki-zh/Enterprise-Engineering-Habits.md) | [Enterprise-Engineering-Habits.md](docs/wiki/Enterprise-Engineering-Habits.md) | 職責分離、預設拒絕、Runbooks 與不究責檢討（**檢查點 1**） |

> **檢查點 1（讀完第 9 篇）**：你能用自己的話解釋為什麼本專案零開放連接埠、什麼是 Plan，以及成本閘道會攔截哪些變更。

### 第三階段：核心架構與存取安全（第 10～14 篇）

| 步驟 | 繁體中文頁面 | 對應原文 | 核心重點 |
|---:|---|---|---|
| 10 | [架構概覽](docs/wiki-zh/Architecture-Overview.md) | [Architecture-Overview.md](docs/wiki/Architecture-Overview.md) | 資料平面（Data Plane）與控制平面（Control Plane）全景圖 |
| 11 | [為什麼選 ZTNA 而非 VPN](docs/wiki-zh/Why-ZTNA-Not-a-VPN.md) | [Why-ZTNA-Not-a-VPN.md](docs/wiki/Why-ZTNA-Not-a-VPN.md) | 傳統 VPN 漏洞實例、NIST SP 800-207 對照與 ZTNA 的真實取捨 |
| 12 | [Twingate](docs/wiki-zh/Twingate.md) | [Twingate.md](docs/wiki/Twingate.md) | 四大元件、雙 Connector 錯開維護、逐主機逐連接埠資源與 Token 輪換 |
| 13 | [DigitalOcean 網路與防火牆](docs/wiki-zh/DigitalOcean-Network-and-Firewalls.md) | [DigitalOcean-Network-and-Firewalls.md](docs/wiki/DigitalOcean-Network-and-Firewalls.md) | 依標籤疊加雙層雲端防火牆、VPC 東西向過濾與關閉 IPv6 |
| 14 | [Droplet 系統強化](docs/wiki-zh/Droplet-Hardening.md) | [Droplet-Hardening.md](docs/wiki/Droplet-Hardening.md) | 首次開機 `cloud-init` 強化、`sshd`/sysctl、metadata 鎖定與外網零埠實測（**檢查點 2**） |

> **檢查點 2（讀完第 14 篇）**：你能說出進入主機的唯一通道，以及讓 Droplet 維持私密的兩道防線。

### 第四階段：自動化管線、威脅模型與演進（第 15～21 篇）

| 步驟 | 繁體中文頁面 | 對應原文 | 核心重點 |
|---:|---|---|---|
| 15 | [OpenTofu、Stacks 與 Modules](docs/wiki-zh/OpenTofu-Stacks-and-Modules.md) | [OpenTofu-Stacks-and-Modules.md](docs/wiki/OpenTofu-Stacks-and-Modules.md) | 分層 Stack 控制爆炸半徑、邊界驗證與免雲端帳號模擬測試 |
| 16 | [Spacelift](docs/wiki-zh/Spacelift.md) | [Spacelift.md](docs/wiki/Spacelift.md) | 執行生命週期、Push/Plan Policy、關閉 Autodeploy 與真正的信任邊界 |
| 17 | [Doppler 與機密管理](docs/wiki-zh/Doppler-and-Secrets.md) | [Doppler-and-Secrets.md](docs/wiki/Doppler-and-Secrets.md) | 單一唯讀 Token、`doppler-env.sh` 遮罩與 90 天輪換實務 |
| 18 | [CI、測試與成本閘道](docs/wiki-zh/CI-Tests-and-Cost-Gate.md) | [CI-Tests-and-Cost-Gate.md](docs/wiki/CI-Tests-and-Cost-Gate.md) | 共用工作流、`CI green` 總閘道、成本閘道與雲端識別碼掃描（**檢查點 3**） |
| 19 | [威脅模型（Threat Model）](docs/wiki-zh/Threat-Model.md) | [Threat-Model.md](docs/wiki/Threat-Model.md) | 核心資產、信任邊界、T1～T14 控制措施與刻意接受的風險（**檢查點 4**） |
| 20 | [踩坑與經驗教訓](docs/wiki-zh/Lessons-Learned.md) | [Lessons-Learned.md](docs/wiki/Lessons-Learned.md) | 10 個真實建置翻車案例、根因與避坑指南 |
| 21 | [開發藍圖（Roadmap）](docs/wiki-zh/Roadmap.md) | [Roadmap.md](docs/wiki/Roadmap.md) | Stage 0～4 進度、各階段預算表與暫不導入項目的取捨（**檢查點 5**） |

> **檢查點 3（第 18 篇）**：你能說出在 PR、Merge、Plan、Apply 每個階段各由哪一道閘門擋下壞變更。
> **檢查點 4（第 19 篇）**：你能指出至少一項刻意接受的風險並說明原因。
> **檢查點 5（第 21 篇）**：你能分清目前哪些階段已套用（Stage 0、1）、哪些已寫碼但未套用（Stage 2 雲端側）以及哪些仍在規劃中。
