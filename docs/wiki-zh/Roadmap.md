# 開發藍圖（Roadmap）

> 原文：[Roadmap.md](../wiki/Roadmap.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 先備條件：[架構概覽](Architecture-Overview.md) 與 [雲端計費如何運作](How-Money-Works-in-the-Cloud.md)，因為這裡的每一個階段同時都是一項成本決策。

整套環境以「一次一個階段」的方式成長。每個階段在花掉任何一毛錢之前，都必須先有設計文件、成本核准與操作指南。當前階段的月預算上限為 **\$30**；每個階段在 `docs/stages/approved.json` 中皆記有獨立上限、理由與決定日期，後續階段只有在明確審查下才會調高上限（見下方[各階段費用表](#各階段費用表)）。

```mermaid
flowchart LR
    s0["Stage 0<br/>基礎建設（Foundation）<br/>$0<br/>已建置（BUILT）"]:::done
    s1["Stage 1<br/>存取層：2 台 Twingate connectors<br/>$12<br/>已建置（BUILT）"]:::done
    s2["Stage 2<br/>日誌送回地端 SIEM、<br/>雲端連回家中網路<br/>進行中，尚未套用"]:::wip
    s3["Stage 3<br/>工作負載主機：Portainer、<br/>五個 daemons、<br/>Spaces 儲存桶、Functions<br/>預估 $17<br/>規劃中（PLANNED）"]:::plan
    s4["Stage 4<br/>Grafana（跑在地端）<br/>規劃中（PLANNED）"]:::plan
    s0 --> s1 --> s2 --> s3 --> s4

    classDef done fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef wip fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
    classDef plan fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
```

<details>
<summary>原版英文圖示（PNG）</summary>

![圖示：專案演進藍圖——Stage 0 基礎建設（$0，已建置）→ Stage 1 存取層雙 Twingate connectors（$12，已建置）→ Stage 2 日誌回傳地端 SIEM（進行中，未套用）→ Stage 3 工作負載主機與 Spaces/Functions（預估 $17，規劃中）→ Stage 4 地端 Grafana（規劃中）](../wiki/images/roadmap-diagram-1.png)

</details>

## 開發排程（Schedule）

專案以雙週 Sprint（S1 至 S8，2026-10-20 至 2027-02-08）推進，看板位於 [GitHub Project 4](https://github.com/users/ChiefGyk3D/projects/4)（定義檔為 `board.yaml`，規劃方式見 [本專案如何規劃](../wiki/How-This-Project-Is-Planned.md)（英文））。自動化／代理協助撰寫的設計、預設關閉的程式碼與模擬測試會提前合入，而所有實際 `apply` 一律由維護者親自把關。以下狀態截至 2026-10-30（S2 之後日期為暫定）：

| Sprint | 日期 | 規劃內容與當前狀態 |
|---|---|---|
| S1 | 2026-10-20 至 2026-11-02 | 維護者待辦：AWS 整合確認（#76）、解鎖 stack 並審閱首份 plan（#77）、機密到期日曆（#78），截至 2026-10-30 皆仍開啟；2026-11-02 進行檢視（#134）。已完成：核准 Stage 2 維持 \$30 上限並設為當前階段（#319）、於 Spacelift 掛載 push policy 與 plan policy、依「更新→基線→強化」順序重建 connector Droplets 並加入 auditd `-a` 規則（#235、#305）。 |
| S2 | 2026-11-03 至 2026-11-16 | 審閱 Twingate 5.x plan（#93，開啟中）、逐站台遙測帳號（已完成，#104）、撰寫 Edge／Honeypot／PeerTube 設計（#118、#120、#121，待決策）、Stage 2 指南驗證（#106）。新增：`cah-20-telemetry` stack（鎖定中，#98）、逐台導入 connector 遙測（#100）、更新成長圖表（#328）。 |
| S3 | 2026-11-17 至 2026-11-30 | Stage 2 雲端連回家路徑：家用 VLAN 與白名單（#97）、透過 headless client 抓取 Prometheus 指標（#101）、Wazuh agents 回傳日誌（#102）、Droplet 稽核日誌（#95）、端對端驗證（#105）。啟動 Stage 3（Spaces 儲存桶與狀態後端、跨站台儀表板、stack factory、Stage 3 成本核准）。新增課程：Hugo vs WordPress（#317）。 |
| S4 | 2026-12-01 至 2026-12-14 | 工作負載 stack（預設關閉）、Portainer 強化、headless client。新增需 Stage 2 運行的課程：攻擊面分析（#318）、基礎 Wazuh SIEM 與資料管線（#321）、Grafana 基礎與資料庫連線（#322）。 |
| S5 | 2026-12-15 至 2026-12-28 | 雲端最佳化 daemon 安裝、定時任務改用 Functions、拋棄式 AWS 測試帳號。新增修補管理與自動安全更新課程（#325）。 |
| S6 | 2026-12-29 至 2027-01-11 | DMZ stack（預設關閉）、招募雲端審查者。原排於此的 Spacelift push policy 已提前上線。新增課程：DMZ 與對外主機強化（#324）。 |
| S7 | 2027-01-12 至 2027-01-25 | Azure 與 AWS Lambda、Twingate apt 金鑰輪換、多雲課程。新增獨立 \$20 上限的 staging stack（#310，待維護者建帳號後啟用）。 |
| S8 | 2027-01-26 至 2027-02-08 | GCP 模組與模擬測試、緩衝與回顧。新增環境與晉升課程（#313）。 |

Staging 的 \$20 上限為維護者於 2026-10-30 所作決策，尚未寫入 `docs/stages/approved.json`（建資源前必須先補進核准檔與成本閘道）。

## 各階段費用表

成本閘道目前執行的上限為當前階段（`stage-3`，\$30）。其餘列為各階段設計提案，成為當前階段前皆未核准。價目來源：`docs/cost-prices.json`（DigitalOcean，2026-10-10 擷取；Spaces 為 2026-10-31）、`docs/cost-prices/aws.json`（2026-10-16）與 `docs/cost.md`。

| 階段 ID | 狀態 | 月上限 | 參考環境花費與算式 | 選配額外項目 |
|---|---|---|---|---|
| `stage-0` | 已完成（done） | \$30 | \$0 | 無 |
| `stage-1` | 已完成（done） | \$30 | 兩台 `s-1vcpu-1gb` connectors：\$6 + \$6 = \$12 | 無 |
| `stage-2` | 已完成（done） | \$30 | 新增 \$0（日誌送回地端 SIEM，維持 \$12） | 無 |
| `stage-3` | 當前（current） | \$30 | \$12 connectors + \$12 `s-1vcpu-2gb` Droplet + \$5 儲存桶 = \$29（餘 \$1） | 較大規格 Droplet 或不買儲存桶：\$30～\$41（見 [docs/cost.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/cost.md#stage-3-estimate-not-approved)） |
| `stage-4` | 規劃中（planned） | \$30 | 新增 \$0（Grafana 跑在地端，維持 \$29） | 無 |
| `aws-twin` | 規劃中（planned） | \$30 | 兩台 `t4g.micro`：2 × (730h × \$0.0084 + 730h × \$0.005 + 8 GiB × \$0.08) = \$20.84（僅於拆除 DigitalOcean connectors 時套用） | 無 |
| `edge` | 規劃中（planned） | \$35 | 暫估底線：\$29 + 一台 \$6 Droplet = \$35 | 佔位數值，待設計定案 |
| `second-site` | 規劃中（planned） | \$41 | \$29 + 第二站台兩台 connectors（\$12）= \$41 | 第二個 AWS 或 DigitalOcean 站台 |
| `learner-soc` | 規劃中（planned） | \$53 | 參考環境維持 \$29 | 學習者自建雲端迷你 SOC：\$29 + \$6～\$24 = \$35～\$53（見 [自建迷你 SOC](../wiki/Build-Your-Own-Mini-SOC.md)（英文）） |

調高上限的標準流程：修改 `docs/stages/approved.json` 的階段項目並更新 `current_phase`，另行調整各供應商核准額度，並用 `scripts/cost_raise.py` 預覽差異（詳見 [docs/cost.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/cost.md#to-raise-the-ceiling)）。

## Stage 0：基礎建設（已建置）

建立 Project、VPC、基礎標籤與零入站基礎防火牆，外加在任何自動化取得憑證前先手動完成的帳號安全強化。指南：[docs/stages/00-foundation.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/00-foundation.md)（英文）。

## Stage 1：存取層（已建置）

建置兩台 Twingate connectors、connector 防火牆、管理員群組與逐主機 SSH 資源。指南：[docs/stages/01-access.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/01-access.md)（英文）。

本階段尚未結案的後續項目：

- 滾動啟用 metadata 端點鎖定（`metadata_lock`，已實作預設關閉，待實機測試）。
- 滾動啟用預設丟棄主機防火牆（`host_firewall`，已實作預設關閉，一次啟用一台）。
- Droplet 稽核日誌（於 Stage 2 實作但未套用；兩台 connector 已於 10 月依新順序重建並加上 auditd `-a always,exit` 規則，SSH 資源亦更新至新私網 IP）。
- Twingate provider `~> 5.0`（issue #93）：已合入 `main`，但首次 tracked plan 審閱紀錄尚未確認，故不宣稱已套用。
- Spacelift 政策：push policy `ignore-pull-requests` 與 plan policy `cah-plan`（將 `/8` 或更短前綴視同對全網開放）皆已上線。已知缺口：stack 尚未補上額外 project globs 導致只改 module 時不會觸發（#326），私有 stack factory 內也還留著舊版政策（#316）。
- 首次真實執行的日誌遮罩與執行器映像確認。

## Stage 2：日誌與回傳家中（設計已合併、雲端程式碼完成模擬測試、尚未套用）

Stage 2 已於 2026-10-30 獲核准維持 \$30 上限（雲端新增費用 \$0）。核心構想是由地端 Prometheus 經 Twingate headless client 抓取雲端指標，並由 Wazuh agents 經另一組服務帳號將日誌推送回現有地端 OpenSearch/Wazuh SIEM（[siem-docker-stack](https://github.com/ChiefGyk3D/siem-docker-stack)）；家庭端每個 VLAN 配一台獨立 connector 並以 pfSense 兜底。

目前狀態：**雲端側程式碼（含 62 項通過模擬測試的 telemetry stack 測試、預設關閉的 node exporter／connector 遙測／Wazuh agent 與站台感知 Grafana 儀表板）已合併進 `main`，但全數尚未套用至真實主機**；家庭端（VLAN、防火牆白名單、headless client）也尚未完成。細節見 [Stage 2 指南](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/02-telemetry.md)（英文）與 [家庭端操作手冊](../wiki/Stage-2-Home-Side-Runbook.md)（英文）。

## Stage 3：工作負載（規劃中）

設計草案（[2026-10-11 stage 3 workloads](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/superpowers/specs/2026-10-11-stage-3-workloads-design.md)）已於 2026-10-31 獲核准，但尚未建置。預計在 VPC 內新增一台經 `cloud-init` 強化、跑 Docker Engine 與 Portainer CE 的工作負載 Droplet（僅接受來自 connector 標籤的入站流量），承載五個僅主動出站的常駐機器人（`penguin-overlord`、`solarstorm_scout`、`Boon-Tube-Daemon`、`Stream-Daemon`、`Star-Daemon`；Discord-to-Matrix 橋接由 etke.cc 託管，不屬本專案）。所有狀態搬進開啟版本控制的 DigitalOcean Spaces（\$5/月），定時任務則移往免費額度內的 DigitalOcean Functions。預估月增 \$17（`s-1vcpu-2gb` \$12 + Spaces \$5），使總月費達 \$29（壓在 \$30 上限內）。

## Stage 4：Grafana（規劃中）

雲端監控儀表板跑在地端 SIEM 旁，不增加雲端月費（+\$0）。若學習者想在雲端自建 Grafana 或實驗室規模 Wazuh，請參考 [自建迷你 SOC](../wiki/Build-Your-Own-Mini-SOC.md)（英文）。

## 公開邊界（DMZ）與進階強化（規劃中）

獨立 VPC（`rns-dmz`，不與核心 VPC 互連）上的一台不可變 Droplet 配固定 IP、無 SSH 也無 connector，用來執行 Reticulum/LXMF、i2pd、TLS 私有 Meshtastic MQTT broker 與經驗證的 iperf3 測速端點（預計推升上限至 \$35，尚未核准建置或花費）。蜜罐（Honeypot）與 PeerTube 目前僅為獨立設計草案，不會進入本專案的套用路徑。

## 純私有 Droplet：以後再說，而非永遠不做

目前刻意不用純私有（無公網 IP）Droplet：DigitalOcean VPC NAT Gateway 每月約 \$40，光它一個就超過整份預算上限，且會失去 Droplet Console。等未來月預算超過 \$75～\$80、需要固定出站 IP 或有合規要求時再重新評估（詳見 [為什麼還沒用私有 Droplet](../wiki/Why-Not-Private-Droplets-Yet.md)（英文））。

## 明確暫不規劃的項目

**Kubernetes、多區域部署、負載平衡器、託管資料庫**——對目前規模來說，每一項都會直接撐爆金錢預算或複雜度預算；結構上並不阻擋它們，只是成本閘道會在有人明確定價並核准前一律擋下。

**AWS** 則是「以後再說」：AWS 模組與兩套 AWS stack 已寫完並通過模擬測試，但因 \$30 上限容不下與 DigitalOcean 並存，目前維持停用未套用。Azure 與 GCP 則尚未撰寫程式碼。

特別說明 **Kubernetes** 是純粹的成本考量而非排斥：DigitalOcean 控制平面雖免費，但合理最小節點為 \$24、雙節點就翻倍，只為了跑那六個單台 \$12 主機就塞得下的容器。Stage 3 的無狀態、環境變數＋Doppler、物件儲存桶架構已經把未來遷移成本壓到最低，等上限超過 \$40 或工作負載需要多主機時隨時可無痛升級。

---

🎉 **核心路徑（Core Path）到此全部結束！**
你可以回到 [核心路徑繁中導覽](../../README.md) 複習各階段檢查點，或到原版 [英文 Reading Order](../wiki/Reading-Order.md) 挑選下一條進階主線：親手建置（Build it yourself）、深入設計（Understand the design）、資安與威脅建模（Security and threat modeling）、偵測與監控（Detection and monitoring），或多雲實務（Other clouds）。
