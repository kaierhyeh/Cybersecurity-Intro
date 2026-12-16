# 容器與 Docker 基礎（Containers and Docker basics）

> 原文：[Containers-and-Docker-Basics.md](../wiki/Containers-and-Docker-Basics.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 如果你對終端機指令、管線（pipes）或結束碼（exit codes）還不熟，請先看 [終端機與你的第一個腳本](../wiki/Terminal-and-Your-First-Script.md)（英文）。容器跑在 Linux 核心上；如果發行版、套件管理工具或 `systemctl` 還很陌生，[企業初學者的 Linux](../wiki/Linux-for-Enterprise-Beginners.md)（英文）是對應的補充頁面。

從零開始系列第 6 篇（共 8 篇，選讀，供 Stage 3 參考）。上一篇：[Git、GitHub 與 Pull Requests](Git-GitHub-and-Pull-Requests.md)。下一篇：[雲端計費如何運作](How-Money-Works-in-the-Cloud.md)。

如果你已經在 Raspberry Pi 上跑過 Docker，常用指令你應該都熟了。這頁重點不在指令本身，而在底層觀念——因為本專案的 Stage 3 要把原本跑在 Pi 上的容器搬到雲端，而這個搬家過程會暴露出許多「在家裡從沒出事、上雲卻會炸掉」的隱藏假設。

## 容器（Container）不是「比較小的虛擬機」

**虛擬機（Virtual Machine, VM）**擁有自己一整套完整的作業系統，由 Hypervisor 開機啟動。**容器（Container）**則不是：它本質上就是跑在宿主機 Linux 核心（kernel）上的一個普通程序（process），只是被加上隔離層，讓它以為自己有獨立的檔案系統、獨立的網路位址、獨立的程序清單，看不到外面的東西。因為沒有第二個核心、也不用開機，容器能在毫秒內啟動，且除了裡面跑的程式本身，幾乎不額外消耗資源。

![圖示：容器不是小型虛擬機——單一台 Droplet 虛擬機上只有一個 Linux 核心與 Docker Engine，多個容器以隔離程序共用該核心](../wiki/images/containers-and-docker-basics-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart TB
    subgraph vm["單一台 Droplet（虛擬機）"]
        kernel["單一 Linux 核心、單一作業系統"]:::cloud
        docker["Docker Engine"]:::ctrl
        subgraph containers["容器：共用同一個核心的隔離程序"]
            c1["penguin-overlord"]:::you
            c2["star-daemon"]:::you
            c3["portainer"]:::you
            c4["..."]:::you
        end
    end
    kernel --- docker --- containers

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
```

</details>

這種架構帶來的幾個關鍵後果（想看兩者堆疊對照與各自隔離什麼，見補充頁 [虛擬機、容器與雲端服務模型](../wiki/Virtual-Machines-Containers-and-Cloud-Service-Models.md)（英文））：

- 六個小型容器可以輕鬆塞進同一台小型 Droplet，所以 Stage 3 只需要租一台機器，而不是六台。
- 容器共用同一個作業系統核心，因此隔離強度比虛擬機弱，一個核心漏洞就可能跨越容器邊界。在只跑作者自己程式碼的實驗室裡這沒問題，但這也解釋了為什麼「用容器跑不可信程式碼」其實比表面看起來棘手得多。
- **誰控制了 Docker Daemon，誰就控制了整台主機。** Docker Daemon 以 `root` 權限運作；任何人只要能命令它「啟動一個把宿主機根目錄掛載進去的容器」，就等於徹底接管整台機器。這是 Docker 最重要的一條資安鐵律，也是為什麼能操作 Daemon 的 Portainer 在 Stage 3 裡只能透過 Twingate 存取。

## 映像檔（Images）、登錄庫（Registries）與容器（Containers）

**映像檔（Image）**是一份凍結的檔案系統，打包了程式以及它需要的一切相依元件，由一份食譜（`Dockerfile`）建置一次而成。**登錄庫（Registry）**是發布與存放映像檔的地方，GitHub 的叫做 `ghcr.io`。**容器（Container）**則是映像檔執行起來的實體——一份映像檔可以跑出很多個容器。

作者寫的每個背景服務（daemon）都會發布映像檔到 `ghcr.io/chiefgyk3d/<name>`。在 Pi 上你用 `docker pull` 拉下來跑，在 Droplet 上一模一樣。映像檔通常會針對多種 CPU 架構建置（一般伺服器用 `amd64`，Raspberry Pi 用 `arm64`），登錄庫會自動提供對應版本，所以同一份映像檔不用修改就能在兩邊執行。

## Compose 與 Portainer

**Docker Compose** 是一份 YAML 設定檔，用來描述一組容器以及它們如何搭配：用哪個映像檔、傳入哪些環境變數、掛載哪些資料卷（volumes）、最多能用多少記憶體。下 `docker compose up -d` 就能一次啟動。Compose 檔就像容器世界的基礎設施即程式碼：描述本身就是文件，同一份檔案在任何地方都能跑出一樣的結果。

**Portainer** 是管理 Docker 主機的網頁介面，可以檢視容器狀態、日誌與資源用量，也能部署它稱為「stacks」的 Compose 檔。它不會取代 Compose，只是開了一扇方便檢視的窗戶。社群版（Community Edition）免費；Stage 3 採用它是因為作者在家裡本來就在用，而且日常查日誌時用瀏覽器比每次 SSH 進去方便得多（與其他替代方案的比較見 [Stage 3 工作負載設計草案](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/superpowers/specs/2026-10-11-stage-3-workloads-design.md)（英文））。

## 狀態（State）：讓容器變難搞的真正關鍵

容器自己的檔案系統在容器被移除時就會一起消失。任何必須留下來的資料，都要放進**資料卷（Volume）**——也就是宿主機上掛載進容器裡的某個資料夾。在 Pi 上，volume 就放在 SD 卡裡，你平常根本不會多想。

但到了雲端，「這個程式把狀態存在哪裡？」會變成整個架構的核心問題，因為雲端的目標是連**整台主機**都可以隨時丟棄，而不只是重開容器。如果一台 Droplet 上存著機器人唯一一份狀態資料，那這台主機你就沒辦法無痛重建；反之，如果主機本身不留任何重要資料、所有程式都把狀態存進物件儲存桶（bucket），這台主機幾分鐘就能銷毀重建，毫無損失。

這種可以隨時丟棄重建的主機稱為 **Disposable（可拋棄式）**（老笑話說叫「把伺服器當牛群養，不要當寵物養」——你不會幫每一頭牛取名字）。這是從 homelab 跨入雲端環境最大的一次思維轉變，也是為什麼 Stage 3 花在「決定狀態放哪裡」的設計心力跟挑選機器規格一樣多。

當單一台主機不夠用時，[初學者的 Kubernetes](../wiki/Kubernetes-for-Beginners-What-It-Adds-Over-Docker-and-Compose.md)（英文）會說明容器編排器在 Compose 之上多了什麼。Docker 也不是唯一引擎，[挑選容器引擎：Docker、Podman、Kubernetes、Portainer 與 Cockpit](../wiki/Choosing-a-Container-Engine-Docker-Podman-Kubernetes-Portainer-Cockpit.md)（英文）對各工具做了完整比較。

## 從「Pi 思維」轉成「雲端思維」

作者原本的五個 daemon 是為 Pi 上的單一 Docker 容器寫的，跑得很穩，但裡面藏了許多在 Pi 上成立、在雲端卻行不通的假設：

| 在 Pi 上的假設 | 為什麼在雲端會出事 | 必須做的改變 |
|---|---|---|
| 永遠有一塊可寫入的本地硬碟不會消失 | Droplet 是可拋棄的，硬碟會跟著不見 | 把狀態存進物件儲存桶（object storage bucket），啟動時讀入、每輪結束寫回 |
| 程式會一直在無窮迴圈裡永遠跑著 | Serverless function 跑一次就結束；容器也隨時可能被停止 | 加入單次執行模式（run-once mode），並在收到關機訊號時存檔 |
| 設定檔來自程式碼旁邊的 `.env` | Serverless function 沒有「程式碼旁邊」，而且不該有放機密的檔案 | 所有設定從環境變數讀取，所有機密啟動時從 Doppler 注入 |
| 日誌寫進本機檔案 | 沒人想特地 SSH 進去看檔案，而且主機明天可能就不存在了 | 輸出到標準輸出（stdout），一事件一行，交給平台收集 |
| 健康檢查就是「程序還活著」 | 卡死的無窮迴圈看起來也是活著的 | 健康代表「上一輪工作在近期有成功完成」 |
| 映像檔大小無所謂 | 六個映像檔塞在 2 GB 主機上，每次重建都要重新拉取 | 改用精簡基底映像檔（slim base images）與多階段建置（multi-stage builds） |

這裡面沒有任何一項是大工程，但加起來就是「勉強在雲端跑得動」與「真正為雲端而生」的差別。每個 daemon 的完整改造清單列在 Stage 3 設計草案裡。

## Serverless：連容器都不用自己管的選擇

把上面的「單次執行模式」推到極致：如果一支程式只是定時醒來、做一次檢查、送出結果就結束，為什麼要在兩次檢查之間一直養著一台主機？**無伺服器函式（Serverless Functions）**（DigitalOcean Functions、AWS Lambda）只要你交出小程式和排程，時間到才啟動、只按實際執行秒數收費，不用管容器也不用幫主機打修補程式。供應商的免費額度通常就足以涵蓋個人興趣專案的所有定時任務。

代價是限制較多（執行時間上限、套件大小限制、沒有持久硬碟），而且**無法維持長連線**——所以任何必須持續連著的程式（例如隨時監聽訊息的 Discord 機器人或聊天橋接器）都不能用 Serverless。Stage 3 正是依這條界線把每個 daemon 分類成「容器」或「函式」。

## Docker 與防火牆的一個經典陷阱

當你把容器的連接埠發布出來（例如 `-p 8080:80`）時，Docker 會直接修改宿主機的底層防火牆規則來放行流量，而且會**繞過常見的主機防火牆工具（像是 `ufw`）**。無數人就這樣在不知情的狀況下把資料庫直接暴露到網際網路上。在本專案裡這招傷不到我們，因為真正把關的是位在機器外部、Docker 根本碰不到的 DigitalOcean 雲端防火牆。即便如此，Compose 檔仍然會把發布的連接埠明確綁定在私網 VPC 位址而非 `0.0.0.0`，確保就算雲端防火牆設錯也不會瞬間外露——永遠保持雙層防線。

## 這些概念在 repo 裡的哪裡？

目前尚未實作：Stage 3 已完成設計，尚未建置。設計文件位在 `docs/superpowers/specs/2026-10-11-stage-3-workloads-design.md`，[開發藍圖（Roadmap）](Roadmap.md) 中也有摘要。未來建置時，預期會有一個 `modules/docker-host` 模組（透過 cloud-init 從 Docker 官方簽章套件庫安裝 Docker Engine，並像 Twingate 一樣鎖定金鑰指紋，再啟動 Portainer），以及一個 `stacks/30-workloads` 堆疊負責建立 Droplet、防火牆與物件儲存桶。

## 動手試試看

- 在你的 Pi 或筆電上執行 `docker inspect <正在執行的容器>`，找到裡面的 `Mounts` 區塊。列在裡面的東西會在容器消失後留存；沒列在裡面的全都會消失。接著問自己：「如果這台機器今晚掛掉，我會失去什麼？」
- 試著執行 `docker run --rm -v /:/host alpine ls /host`。你剛剛從一個容器裡直接讀取了宿主機的根目錄檔案系統——這就是「控制 Docker Daemon 就等於控制整台主機」，也是為什麼絕不能暴露 Docker socket。
- 挑一個你自己正在跑的容器，對照上方表格列出它藏了哪些「Pi 假設」——那張清單就是它上雲前要改的地方。

下一篇：[雲端計費如何運作](How-Money-Works-in-the-Cloud.md)。
