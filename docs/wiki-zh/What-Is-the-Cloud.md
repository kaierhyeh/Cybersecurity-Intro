# 什麼是雲端（What is the cloud）

> 原文：[What-Is-the-Cloud.md](../wiki/What-Is-the-Cloud.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

從零開始系列第 1 篇（共 8 篇）。上一篇：[新手從這裡開始](Start-Here-If-You-Are-New.md)。下一篇：[本專案必備的網路基礎](Networking-Basics-for-This-Project.md)。

「雲端不過就是別人的電腦」這句話雖然沒錯，但幾乎派不上用場。沒錯，雲端供應商在你這輩子都不會踏進的大樓裡擁有一排排伺服器機櫃；但真正關鍵的是你**怎麼**使用它們：按小時計費、透過 API 操作、一開機就綁著公網 IP 位址（public internet address），而且只要忘記關機，帳單就會緊跟著跑。

## 雲端供應商實際上賣的是什麼

從最像家用電腦到最不像，大致分為三種型態：

| 型態 | 你拿到的是什麼 | Homelab 對應物 | 在本專案中的位置 |
|---|---|---|---|
| **虛擬機（Virtual Machine）**（DigitalOcean 稱 **Droplet**；AWS 稱 EC2 instance） | 從一台實體伺服器切出來的一塊資源，表現得像一整台獨立 Linux 電腦：有自己的 CPU 配額、記憶體、硬碟、作業系統與網路位址。你可以登入並在裡面跑任何程式。 | Raspberry Pi 或 Proxmox 虛擬機 | 兩台連接器（connector）Droplet（Stage 1）、工作負載（workload）Droplet（Stage 3） |
| **物件儲存（Object Storage）**（DigitalOcean 稱 **Spaces**；AWS 稱 S3） | 放檔案的地方，透過 HTTPS 與存取金鑰（access key）存取。沒有作業系統、沒有硬碟要管理。AWS S3 按儲存與傳輸的 GB 數計費；DigitalOcean Spaces 有每月 \$5 的最低消費（內含相當充裕的額度），所以就算只放一個小檔案也是 \$5。 | 概念上接近 NAS 共用資料夾 | 規劃於 Stage 3 使用的狀態儲存桶（state bucket） |
| **無伺服器函式（Serverless Functions）**（DigitalOcean 稱 **Functions**；AWS 稱 Lambda） | 你交出一段小程式加上排程或網址。供應商在觸發時幫你執行，並按實際執行秒數計費，完全沒有主機需要維護。 | 沒有電腦本體的 cron job | 規劃於 Stage 3 的定時任務（timer jobs） |

雲端供應商賣的其他所有東西（託管資料庫、Kubernetes、負載平衡器、CDN），本質上都是這三種基礎型態的打包組合，再加上他們派人待命維運。本專案刻意完全不用那些服務，[開發藍圖（Roadmap）](Roadmap.md) 解釋了為什麼每一項都標記為「還不用（not yet）」。

## 更精確地看什麼是虛擬機（Virtual Machine）

一台實體伺服器上跑著一種叫做**虛擬機器監視器（Hypervisor）**的程式。它把實體硬體切分成多個區塊，並在每一塊裡面執行獨立的作業系統，每一塊就是一台虛擬機（VM）。虛擬機並不知道自己正和別人共用硬體；它看到的是一台完整的電腦，例如擁有 1 顆 CPU 與 1 GB 記憶體。這也是為什麼這裡最便宜的 Droplet 規格叫 `s-1vcpu-1gb`：1 顆虛擬 CPU、1 GB RAM。

![圖示：更精確地看虛擬機——DigitalOcean 資料中心的一台實體伺服器、Hypervisor 與多台各自擁有作業系統的虛擬機](../wiki/images/what-is-the-cloud-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart TB
    subgraph phys["DigitalOcean 資料中心內的一台實體伺服器"]
        hv["Hypervisor（虛擬機器監視器）"]:::ctrl
        subgraph vms["多台虛擬機，各自擁有獨立作業系統"]
            v1["別人的網頁伺服器"]:::ext
            v2["access-tor1-connector-a<br/>(本專案)"]:::cloud
            v3["別人的遊戲伺服器"]:::ext
            v4["..."]:::ext
        end
    end
    hv --- vms

    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
```

</details>

跟你同住在一台實體伺服器上的「鄰居」都是陌生人。Hypervisor 負責把彼此隔離開來，而這種隔離做得到不到位，正是你付錢給雲端供應商買的核心價值之一。這也是為什麼一台 Droplet 可以這麼便宜：底層實體機器是共用的。

## 與家裡 Raspberry Pi 截然不同的三大差異

### 1. 從第一秒起就擁有公網位址（Public IP）

在家裡，你的 Pi 拿到的位址像是 `192.168.1.20`，只在家裡內部有效。介於你和網際網路之間的路由器，除非你主動設定轉發，否則不會放任何外部連線進來——你在不知不覺間就預設受到保護。

Droplet 剛好相反。DigitalOcean 會給每一台 Droplet 一個**公網 IP 位址（Public IP address）**，全世界任何人都能對它送封包，而且你無法把這個公網 IP 關掉。新主機上線後短短幾分鐘內，來自全球的自動化掃描機器人就會開始探測它，因為它們隨時都在掃描網際網路上的每一個位址。如果你的 SSH 正在監聽且允許密碼登入，不到一小時就會出現暴力破解密碼的嘗試。這不是假設性風險，而是網際網路的日常背景噪音，[威脅模型（Threat Model）](Threat-Model.md) 也將它列為頭號威脅。

因此，上雲後要做的第一件事，跟在家裡正好相反：在家裡你是把東西「打開」；在雲端你是把東西「關起來」，而且要在主機誕生**之前**就關好，而不是開完機才補救。本專案的做法，是在每台 Droplet 建立的當下就掛上一道**零條入站規則（zero inbound rules）**的防火牆。[本專案必備的網路基礎](Networking-Basics-for-This-Project.md) 會解釋一台完全不收外部入站連線的主機怎麼還能正常運作。

### 2. 你永遠摸不到實體機器

雲端主機沒有鍵盤、沒有螢幕、沒有電源鍵，也沒有 SD 卡可以拔出來重灌。一旦把自己鎖在門外，你就真的進不去了。供應商通常會提供網頁主控台（web console）當作最後手段，但本專案連那個也關掉了（主機上根本沒有設定任何密碼可供它登入）。這裡唯一被接受的救援方式，是把主機銷毀再透過程式碼重建——這只要幾分鐘，而且毫無痛感，前提是主機上沒有任何不可替代的資料。這個設計目標叫做**無狀態（Stateless）**。

### 3. 只要存在就會收費

家裡的 Pi 只花電費。Droplet 則是只要存在著，不管有沒有在做事，每小時都在燒錢；掛在它身上的每一顆硬碟、快照（snapshot）與備份也都一樣。忘記刪除用不到的資源，是新手收到驚嚇帳單最常見的原因。這部分有一整篇專文說明：[雲端計費如何運作](How-Money-Works-in-the-Cloud.md)。

## 區域與資料中心（Regions and datacenters）

雲端供應商在多個城市設有資料中心大樓，每一個都是一個**區域（Region）**並有簡短代碼：例如 `nyc3` 是紐約資料中心、`tor1` 是多倫多、`ams3` 是阿姆斯特丹。一台 VM 只會住在某一個區域裡，私有網路也是如此。選區域時會考量延遲、價格，以及該區域有沒有提供你要的規格。本專案後來從紐約搬到多倫多，就是因為新帳號在紐約資料中心買不到每月 \$6 的 Droplet 規格；這個經過記錄在 [踩坑與經驗教訓](Lessons-Learned.md) 中，很適合當作「有些事真的要動手做過才會遇到」的範例。

## 一切皆是 API（Everything is an API）

在家裡，你習慣登入機器再敲指令設定。在雲端裡，每一個動作（建立主機、掛載防火牆、新增規則、刪除硬碟）本質上都是一次 **API 呼叫（API call）**：向供應商的網路服務發出請求，並透過 **Token** 驗證身分。你在網頁上點擊的控制台，其實只是一個幫你送出這些 API 呼叫的前端介面。

這件事有兩大關鍵意義：

1. 因為所有操作都是 API 呼叫，所以一切都能寫成程式碼、交給程式自動執行——這就是[基礎設施即程式碼（Infrastructure as Code）](What-Is-Infrastructure-as-Code.md)，也是整套環境的建置方式。
2. 因為一個 Token 能做到整個帳號能做的事，所以 **Token 就是皇冠上的寶石（crown jewel）**。任何人拿到一把具備寫入權限的 DigitalOcean Token，都能刪光你所有機器，或是幫你開一百台超貴的主機再把帳單寄給你。這份 Wiki 裡所有關於機密（secrets）的頁面，最終都會回到這一點。

## 誰該負責什麼：共同責任模型（Shared Responsibility Model）

雲端供應商常提到**共同責任模型（Shared Responsibility Model）**。以虛擬機（IaaS）來說，責任切分大致如下（若是容器、託管資料庫或託管應用，這條界線會移動，詳見 [虛擬機、容器與雲端服務模型](../wiki/Virtual-Machines-Containers-and-Cloud-Service-Models.md#iaas-paas-saas-and-shared-responsibility)（英文））：

| 雲端供應商負責 | 你（使用者）負責 |
|---|---|
| 機房大樓、電力、冷卻與實體安全 | 你的防火牆開了哪些連接埠 |
| 實體伺服器與 Hypervisor | 虛擬機上的作業系統安全更新 |
| 確保不同租戶（tenants）彼此隔離 | 誰可以登入，以及用什麼方式登入 |
| 資料中心之間的骨幹網路 | 你建立的每一把機密與它的存放位置 |
| 他們自家 API 與網頁主控台的安全性 | 你帳號的密碼、MFA，以及你的 Token |

你在新聞上看到的雲端資安外洩事件，幾乎全都發生在右邊那一欄。供應商負責的左半邊大多做得很好；使用者負責的右半邊，則是「我把 SSH 密碼登入開著」以及「Token 被推送到公開 GitHub repo」發生的地方。某種程度上，這個專案就是在一個極小規模的環境裡，把右邊那一欄認真做到位的實戰練習。

## 為什麼這裡用 DigitalOcean，而不是 AWS？

AWS、Azure 與 Google Cloud 是三大巨頭，也是多數求職職缺上出現的名字。DigitalOcean 規模較小、介面更單純：Droplet 就是 Droplet、防火牆就是防火牆，整個價目表一頁就能看完。對於一個希望先講清楚「網路與存取安全」、而不是一上來就陷入複雜雲端權限體系的教學專案來說，這份簡潔正是重點。而且**觀念完全互通**：AWS 的 Security Group 就是雲端防火牆、VPC 就是 VPC、EC2 instance 就是名字比較長的 Droplet。[開發藍圖（Roadmap）](Roadmap.md) 也提到，等未來有明確理由需要承擔 AWS 的複雜度時，部分元件可能會遷移到 AWS。

## 這些概念在 repo 裡的哪裡？

- `stacks/00-foundation/`：建立專案（主控台裡的資料夾）、私有網路與基礎防火牆。這些都不是主機，也完全不花錢。
- `modules/twingate-connector/main.tf`：包含 `digitalocean_droplet` 資源——這是整個程式碼裡唯一建立虛擬機的地方。打開來看就能看到規格、作業系統映像檔（`ubuntu-24-04-x64`）、區域，以及 `backups = false`。
- `docs/cost-prices.json`：各款 Droplet 規格的價目表，並附有擷取日期。

## 動手試試看（不用花錢）

不用花任何一毛錢：

- 打開 DigitalOcean 的定價頁面，找到最小的 Droplet，記下它的月費與時薪（每小時費用），算算看如果週末忘記關掉一台會花多少錢。
- 查一下你家目前的公網 IP（搜尋「what is my IP」），再對比一個私有位址像是 `192.168.1.1`。前者全世界都連得到，後者只在你家裡有意義。雲端 Droplet 會同時擁有這兩種位址，而下一篇就要講為什麼這件事如此重要。

下一篇：[本專案必備的網路基礎](Networking-Basics-for-This-Project.md)。
