# Lesson 02 — Docker Image & Build

> **講稿狀態（非口語內容）：**精簡版口語稿，維持完整教學範圍，供試講及使用者審閱，尚未定稿。對象為已參加 Lesson 01、具一般軟體開發經驗的工程師。以 Linux Container、一般 Docker/BuildKit 建構行為為範圍。標記為「講者備註」的內容不需念出；所有實驗輸出均為預期觀察，尚未實機驗證。
>
> **教學目標：**能從 Image 的組成推導 Dockerfile 指令對建構成果的影響，理解常用指令及其差異，能判斷 Build Cache 的重用條件，並運用 Multi-stage Build 設計 C# 與前端的 Dockerfile。

---

## Chapter 1 — Understanding Docker Images

### 1.1 Image Composition

上次我們用同一份 Image 建立兩個 Container。這次來看看這份唯讀執行環境樣板裡的內容如何組織。

以 Python API 為例，Python 執行檔、FastAPI、Uvicorn 和 app.py 都是檔案，屬於 Filesystem；工作目錄、預設啟動指令等則記錄在 Image Configuration。先從檔案系統的組織方式開始。

### 1.2 Understanding Image Layers

假設從空檔案系統開始，先加入 A、B，再加入 C，接著修改 B，最後刪除 A。每次都可以只記錄這一步的變動，不必重新儲存整份檔案系統。

Docker Image 就是以這種方式組織檔案系統。每個 Layer 記錄相對於前面所有 Layer 疊加後的檔案系統，有哪些檔案需要新增、修改或刪除，也可以不包含任何檔案操作。

注意，第四層可以刪除第一層的 A，不是只跟第三層比較。修改 B 也不是只保存變動的幾個字元，而可以保存修改後的整份檔案；刪除則記錄刪除資訊。依序疊加所有 Layer，就得到應用程式看到的完整檔案系統。

<!-- REQUIRED VISUAL — Layer Diff & Filesystem Stacking：正式教材必須放入圖片，不交由素材選擇機制自行決定。圖面並排呈現每層實際記錄的差異與累積檔案系統狀態。以空狀態為起點，顯示下表四步；使用 A、B v1、B v2、C 與 deletion marker，箭頭明確區分 Diff 和累積狀態。不要把每個 Layer 畫成完整的檔案系統，也不要暗示修改檔案只儲存文字差異。 -->

| 步驟 | 此 Layer 記錄的內容 | 疊加後的檔案系統 |
|---|---|---|
| 起點 | 尚無 Layer | 空 |
| Layer 1 | 新增 A、B v1 | A、B v1 |
| Layer 2 | 新增 C | A、B v1、C |
| Layer 3 | 修改 B 為 B v2 | A、B v2、C |
| Layer 4 | 記錄刪除 A | B v2、C |

### 1.3 Layer Immutability

Layer 建立後不再修改，這就是 Immutability。剛才修改 B、刪除 A，都由後面的 Layer 記錄，不會回頭改第一層。

假設第一層放入 100 MB 的檔案，第二層將它刪除。最後雖然看不到這個檔案，但第一層仍保存原始資料，因此刪除不代表 Image 就能縮小 100 MB，實際大小也受壓縮影響。

那為什麼唯讀的 Image 建立 Container 後還能修改檔案？Docker 會在一般 Container 的唯讀 Layers 上提供獨立的 Writable Layer，根檔案系統的變更保存在這裡，不影響 Image 或其他 Container 的根檔案系統。這不包含另外共用的掛載空間。

<!-- 建議圖片：兩個 Container 各自擁有 Writable Layer，但引用同一組 Image 的唯讀 Layers。只標示根檔案系統，不深入儲存驅動。 -->

### 1.4 Layer Sharing

因為 Layer 不可變，不同 Image 可以引用相同的 Layer，不必重複儲存。例如兩個 Python API 共用同一組 Python 環境 Layers，再各自加入套件與程式碼，這就是 Layer Sharing。

兩個 Image 都安裝 Python 3.13 不代表一定共用 Layer，必須實際引用相同的 Layer。

<!-- 建議圖片：Image A、Image B 引用同一組 System/Python Layers，各自有額外的 Application Layers 與獨立的 Image Configuration。 -->

回到我們自己寫程式的情境。既然這些既有的 Layer 可以被重複使用，那今天我要建構一份自己的 Python Image，是不是可以直接沿用別人已經準備好的 Python 執行環境，而不需要每次都從頭準備？

---

## Chapter 2 — How Docker Images Are Built

### 2.1 Build Starting Point

既然 Layer 可以共用，我們就不必每次從頭準備 Python。

```dockerfile
FROM python:3.13-slim-trixie
```

FROM 指定建構起點，這份既有 Image 就叫 Base Image。我們沿用它的 Layers 與設定，而不是重新安裝 Python。官方 Python Image 本身也是從 Debian 開始建構的。

| 沿用既有環境 | 自行準備環境 |
|---|---|
| FROM python:3.13-slim-trixie | FROM scratch |
| 直接準備應用程式 | 先提供系統檔案、Python 與函式庫，再準備應用程式 |

scratch 代表空的起點，連 Shell 都沒有，不能直接執行安裝指令。兩種方式可以滿足相同應用需求，但不代表產生相同的 Image。

<!-- 講者備註：官方 Dockerfile https://github.com/docker-library/python/blob/master/3.13/slim-trixie/Dockerfile；完整 scratch 對照保留於附錄 A，供提問或課後實驗，不逐行展示。 -->

### 2.2 Preparing the Application Environment

有了起點，接下來要準備應用程式。安裝套件會改變檔案系統，設定環境變數則可只改變 Image Configuration，有些指令只提供建構資訊。不同的 Dockerfile 指令會有不同的建構行為，有些會建立 Filesystem Layer，有些則只會修改 Image Configuration 或控制建構過程。

#### 講解段落：WORKDIR

```dockerfile
WORKDIR /app
```

指定後續相關操作及 Container 的預設工作目錄；目錄不存在時會建立，並新增對應的 Layer。

#### 講解段落：Build Context、COPY 與 ADD

現在要將專案檔案放進 Image。Dockerfile 定義建構指令，Build Context 則是建構時提供給負責建構的元件（Builder）使用的檔案來源範圍。兩者可以獨立指定。

情境一：在 my-project/ 執行建構。

```text
my-project/
├── Dockerfile
├── app.py
└── requirements.txt
```

```bash
docker build -t my-app .
```

最後的點指定目前目錄為 Build Context，預設使用 Context 根目錄的 Dockerfile。

```dockerfile
COPY app.py /app/
```

COPY 前面是 Context 中的來源，後面是 Image 檔案系統的目的地。

情境二：將 Dockerfile 移至子目錄，仍在 my-project/ 執行。

```text
my-project/
├── docker/
│   └── Dockerfile
├── app.py
└── requirements.txt
```

```bash
docker build -t my-app -f docker/Dockerfile .
```

-f 指定 Dockerfile，最後的點仍指定整個專案為 Context。因此 COPY app.py /app/ 一樣成功，來源不是相對於 Dockerfile 的位置。

情境三：同樣在 my-project/ 執行，但縮小 Context。

```bash
docker build -t my-app -f docker/Dockerfile ./docker
```

```text
my-project/
├── docker/           ← Build Context
│   └── Dockerfile
├── app.py            ← 不在 Context 內
└── requirements.txt  ← 不在 Context 內
```

這時相同 COPY 就會失敗，因為 app.py 不在 Context 內。一般 COPY、ADD 的本地來源以 Context 根目錄為基準。

```dockerfile
WORKDIR /app
COPY requirements.txt .
COPY . .
```

COPY 的目的地如果是點，就是目前的 Image 工作目錄 /app；來源的點則代表 Context 根目錄。可以透過 Context 根目錄的 .dockerignore 排除不需要或敏感的檔案，例如：

```text
.git
.env
node_modules
__pycache__
```

被排除的檔案不會因 COPY . . 而被複製進去。

ADD 也能複製檔案，但有額外能力。

```dockerfile
COPY assets.tar.gz /app/
ADD assets.tar.gz /app/
```

COPY 保留封存檔本身，ADD 則會自動解開支援的本地 tar 封存檔。ADD 也支援遠端 URL 或 Git Repository，但遠端 tar 預設不會像本地 tar 一樣自動解開。單純複製時優先使用 COPY。COPY 與 ADD 都會建立對應的 Layer。

#### 講解段落：RUN

RUN 用來在 Build 時執行指令，常用於安裝 Dependencies、編譯程式、建立目錄或執行環境初始化等操作。

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

每個 RUN 都會對應到一個 Layer，其內容取決於指令的執行結果。

```dockerfile
RUN echo hello
RUN echo hello > /hello.txt
```

第一個 RUN 會產生一個空的 Layer，第二個 RUN 所產生的 Layer 則會包含新增的 `/hello.txt`。

#### 講解段落：ENV 與 ARG

```dockerfile
ENV PYTHONUNBUFFERED=1
ARG REQUESTS_VERSION=2.32.5
RUN pip install --no-cache-dir "requests==${REQUESTS_VERSION}"
```

ENV 設定環境變數，後續建構操作及 Container 都能使用，啟動時也可覆寫。ARG 提供建構參數，例如透過以下指令選擇套件版本：

```bash
docker build --build-arg REQUESTS_VERSION=2.32.4 -t my-app .
```

ARG 不會自動成為 Container 的環境變數，但其值可能留在建構歷史、相關資料或產物中，因此 ENV、ARG 都不適合傳遞秘密。兩者宣告本身不需要建立檔案系統 Layer。

<!-- 講者備註：附錄 B 保留 Config.Env、Config.WorkingDir 與 RootFS.Layers 對照。 -->

#### 講解段落：USER

```dockerfile
RUN useradd --create-home appuser
USER appuser
```

RUN 建立帳號並修改系統檔案；USER 指定後續 RUN 與 Container 預設執行身分，不會建立帳號或自動修改檔案權限。應用程式不需要 root 時，應準備適當權限並使用非 root 身分。

<!-- 講者備註：useradd 需 Base Image 提供該工具。 -->

### 2.3 Defining Container Behavior

<!-- 本小節口語稿已定稿；語法範例供教材展示，尚未實機驗證。 -->

在準備好應用程式的執行環境之後，接下來我們來定義 Container 啟動及執行時的行為。

#### 講解段落：CMD 與 ENTRYPOINT

在介紹之前，先簡單認識兩種撰寫形式：Shell Form 由 Shell 解讀指令，Exec Form 則以 JSON 陣列指定指令及參數。接下來的比較都以 Exec Form 為前提。

```dockerfile
# Shell Form
CMD python app.py
# Exec Form（另一種寫法）
CMD ["python", "app.py"]
```

我們可以透過 CMD 或 ENTRYPOINT 指定 Container 啟動時要執行的指令。RUN 是在 Image 建構階段執行，而 CMD 與 ENTRYPOINT 所設定的指令則是在 Container 啟動時執行。

假設今天我們希望執行 python app.py，不論透過 CMD 還是 ENTRYPOINT 指定這條指令，在沒有額外傳入參數的情況下，執行結果都是一樣的。

```dockerfile
CMD ["python", "app.py"]
```

```dockerfile
ENTRYPOINT ["python", "app.py"]
```

那麼，我們該如何選擇這兩個指令呢？主要取決於我們希望使用者如何使用這個 Image。

如果我們使用 CMD 指定預設的執行指令，使用者可以在 docker run 的 Image 名稱後面指定其他指令，直接取代整條 CMD。

但如果我們使用 ENTRYPOINT 指定希望保留的執行指令，使用者在相同位置提供的內容，則會被附加到原本的指令後面，而不是取代原本的指令。

假設今天我們希望建構一個較具通用性的 Image，主要用來執行不同的 Python 檔案，而不是只能執行特定的 app.py。這時候，我們就可以透過 ENTRYPOINT 指定固定使用的指令 python，再透過 CMD 指定預設參數 app.py。

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

當使用者沒有提供其他參數時，就會執行 python app.py。但如果今天希望執行其他 Python 檔案，或者執行 Unit Test，就可以在 docker run 時指定其他檔案名稱，或傳入 -m unittest，直接覆寫 CMD 所設定的預設參數，而不需要重新建構 Image，前提是相關檔案與依賴都已經包含在 Image 裡面。

當然，如果使用者連 ENTRYPOINT 都希望覆寫，也可以透過 docker run 的 --entrypoint 參數來達成。

<!-- REQUIRED VISUAL：以下為同一 Python 範例的行為對照，供展示，不另設重複的口語講解段落。假設各替代設定獨立使用，Base Image 無其他影響結果的啟動設定。 -->

| Dockerfile 設定 | 執行方式 | 實際執行 |
|---|---|---|
| CMD ["python", "app.py"] | docker run my-app python test.py | python test.py |
| ENTRYPOINT ["python", "app.py"] | docker run my-app test.py | python app.py test.py |
| ENTRYPOINT ["python"] + CMD ["app.py"] | docker run my-app | python app.py |
| 同上 | docker run my-app test.py | python test.py |
| 同上 | docker run my-app -m unittest | python -m unittest |
| 同上 | docker run --entrypoint python my-app --version | python --version |

除了剛才的使用方式之外，ENTRYPOINT 也經常被用來執行 Container 啟動時的初始化操作。

例如，我們可能需要在正式執行應用程式之前，先檢查環境變數、產生設定檔，或調整檔案權限。

這時候，我們就可以透過 ENTRYPOINT 指定一個初始化腳本，再透過 CMD 指定預設要執行的指令。

```dockerfile
ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["python", "app.py"]
```

初始化腳本會先完成必要的操作，再執行 CMD 所提供的指令。這樣即使使用者覆寫了 CMD，原本的初始化流程仍然會被保留，除非使用者明確覆寫 ENTRYPOINT。

<!-- 講者備註：初始化腳本須存在、可執行，並自行實作初始化及轉交指令（例如 exec "$@"）；不深入腳本實作。 -->

#### 講解段落：EXPOSE

假設我們的應用程式是一個 Web Server，並且會監聽 Container 內的 8000 Port，我們就可以透過 EXPOSE 8000，宣告這個 Image 所包含的應用程式預期會使用的 Port。

```dockerfile
EXPOSE 8000
```

但這裡要特別注意，EXPOSE 本身並不會讓應用程式開始監聽這個 Port，也不會自動將 Container 的 Port 對外開放。

應用程式實際監聽哪個 Port，是由應用程式本身的設定決定。而如果我們希望透過 Host 的 Port 存取 Container 內的服務，則需要在執行 docker run 時，另外透過 -p 指定 Port Mapping。

因此，EXPOSE 本質上是一種宣告，而不是實際的網路設定。

```bash
docker run -p 8000:8000 my-app
```

#### 講解段落：VOLUME

Volume 是由 Docker 管理的獨立儲存空間，可以掛載到 Container 內的指定目錄，讓資料獨立於 Container 的生命週期，不會因為一般的 Container 刪除操作而一併消失。

假設我們的應用程式會將資料儲存在 /data 目錄，我們就可以透過 Dockerfile 中的 VOLUME 指令，宣告這個目錄的掛載需求。

```dockerfile
VOLUME ["/data"]
```

如果我們只在 Dockerfile 中宣告 VOLUME，而沒有額外指定掛載設定，Docker 就會在建立 Container 時，自動建立並掛載一個由 Docker 管理的匿名 Volume。

但如果我們希望明確地將 Container 內的目錄對應到 Host 上的特定目錄，就需要在執行 docker run 時，透過 -v 或 --mount 指定掛載關係，這種方式稱為 Bind Mount。

```bash
docker run -v /host/data:/data my-app
```

#### 講解段落：HEALTHCHECK

最後，我們來看 HEALTHCHECK 指令。

一個 Container 處於 Running 的狀態，只代表它的主要 Process 仍然在執行，但不代表裡面的應用程式能夠正常提供服務。應用程式可能已經卡住，無法正常回應請求。

因此，我們可以透過 HEALTHCHECK 指令，定義 Docker 在 Container 執行期間，要如何定期檢查應用程式的健康狀態。

舉例來說，如果我們的應用程式是一個 Web Server，而且有提供 Health Check API，我們就可以透過 curl 定期呼叫這個 API，讓 Docker 根據指令的執行結果，判斷 Container 是否處於健康狀態。

我們也可以設定檢查的頻率、逾時時間，以及允許連續失敗的次數。

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1
```

不過，這裡要特別注意，即使 Docker 判定 Container 處於 Unhealthy 的狀態，也不會因此自動重新啟動 Container。

<!-- 講者備註：範例假設 Image 已安裝 curl 且服務提供 /health；參數數值僅供示範。Kubernetes 需另外定義健康檢查；EXPOSE 可供 docker run -P 使用。 -->

<!-- REQUIRED SUPPLEMENT — Additional Instructions：正式教材附錄須保留 LABEL、SHELL、ONBUILD、STOPSIGNAL、已棄用的 MAINTAINER 的用途與簡短語法範例，供自行查閱，不列入口語教學。Shell Form / Exec Form 已於 2.3 簡介。 -->

現在只修改 app.py，套件清單沒有變，再次 Build 時需要重新安裝所有套件嗎？

---

## Chapter 3 — Understanding Build Cache

### 3.1 What Is Build Cache?

Docker 在建構 Image 的過程中，會將各個建構步驟的結果保存下來，讓後續的 Build 有機會直接重用這些結果，而不需要重新執行相同的操作，這就是 Build Cache。

那麼，Docker 是如何判斷先前的建構結果是否可以被重用呢？

基本上會考量以下幾個條件：

- 目前要執行的 Dockerfile 指令是否相同
- 執行該指令之前的建構環境是否相同，包含既有的 Filesystem Layers 與相關 Configuration
- 該指令所依賴的其他輸入是否相同

例如，對於 COPY 和 ADD 指令，除了指令本身之外，Docker 還會檢查來源檔案的內容及相關屬性，例如檔案權限，是否與先前一致。

當這些條件都符合，而且先前的 Build Cache 仍然存在，Docker 就可以直接重用先前的建構結果，而不需要重新執行該步驟，這就稱為 Cache Hit。

反之，如果找不到符合條件的 Cache，就稱為 Cache Miss，Docker 就需要重新執行該步驟。

在一般依序建構的 Dockerfile 中，一旦某個步驟的 Cache 失效，後續依賴該建構結果的步驟也會受到影響。

因此，Dockerfile 的指令排列順序，會直接影響 Build Cache 的使用效率，進而影響 Image 的建構時間。

### 3.2 Cache Storage

Cache 由負責建構 Image 的 Builder 管理，現代 Docker 通常使用 BuildKit。Cache 不在專案目錄，也不等於最終 Image。

實際位置取決於建構方式。例如獨立的 BuildKit Container 可將 Docker Volume 掛載到 /var/lib/buildkit 保存狀態；Host 上的實際位置可透過 docker volume inspect 查看。預設 Docker Builder 的資料位置則依安裝與儲存設定而異。

```bash
docker buildx ls
docker buildx du
```

前者查看 Builder，後者查看所選 Builder 的快取使用情況。CI 若每次換新機器或 Builder，就不一定能重用前一次的本機 Cache；外部 Cache 的設定留待之後。

<!-- 講者備註：docker-container driver 可用 docker inspect 查看 Mounts；Docker Desktop 資料可能位於 VM。不可宣稱所有 Cache 都在 /var/lib/docker/buildkit。 -->

### 3.3 Cache Hit & Invalidation

Builder 根據建構操作、相關輸入與前置建構結果尋找可重用的成果。找到就是 Cache Hit，找不到就是 Cache Miss。

| 變更 | 對 Cache 的影響 |
|---|---|
| Base Image 實際內容改變 | 後續步驟的起點可能改變 |
| COPY 來源內容或相關屬性改變 | 原本結果可能失效，並非只看檔名或修改時間 |
| RUN 指令或相關前置結果改變 | 可能無法重用原本結果 |

一般單一 Stage 的線性建構中，較早的步驟失效，後續依賴它的步驟通常也會重新處理。

但 RUN pip install requests 不會因遠端網站發布新版就自動失效。快取命中不代表依賴是最新版，仍需另外管理版本與更新。

<!-- 講者備註：COPY/ADD 的 mtime 本身不作失效依據；不要將線性規則推廣至所有獨立 Stage 或進階語法。 -->

### 3.4 Optimizing Dockerfile

比較兩份 Dockerfile：

```dockerfile
FROM python:3.13-slim-trixie
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

```dockerfile
FROM python:3.13-slim-trixie
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

第一種只要 app.py 改變，COPY 及後續安裝步驟通常就要重新處理。第二種先提供安裝真正需要的 requirements.txt，只修改 app.py 時，安裝步驟便有機會命中 Cache。

<!-- REQUIRED EXPERIMENT：依附錄 C 分別首次 Build、修改 app.py 再 Build，觀察 CACHED；再修改 requirements.txt，觀察安裝步驟重新處理。尚未實測。 -->

CACHED 表示重用了建構結果；pip 的 --no-cache-dir 只關閉 pip 自己的下載快取，不影響 Docker 重用 RUN 的能力。

設計原則是讓昂貴且穩定的操作先完成，容易改變的輸入晚一點加入，並維持正確的依賴順序。也不要為了減少 Layer 就合併所有 RUN，否則可能犧牲快取重用。

建構效率改善了，但最終 Image 是否還包含不必要的工具？

---

## Chapter 4 — Multi-stage Build & Image Optimization

### 4.1 Build Environment vs. Runtime Environment

ASP.NET Core 專案需要 .NET SDK 還原套件、編譯及發佈，但執行一般 framework-dependent 應用程式只需要適當的 Runtime 與發佈產物。

如果直接從 SDK Image 建構並交付，SDK 也會被保留；依照 Layer 不可變性，後面刪除 SDK 檔案也不能移除原本的 Layer。

Dockerfile 每個 FROM 開始一個 Stage，可以選擇不同 Base Image 並命名。透過 COPY --from 從指定 Stage 的檔案系統取得產物，而非本地 Context。這就是 Multi-stage Build：在建構環境完成工作，再將必要產物交給獨立的執行環境。

<!-- REQUIRED VISUAL：Build Stage 包含 SDK、原始碼、依賴、publish output；Runtime Stage 使用獨立 Base Image，箭頭只傳遞產物。 -->

### 4.2 Multi-stage Build — C# / ASP.NET Core

我們先看一份 ASP.NET Core 的 Dockerfile。

假設這是一個使用 .NET 10 的單一 Web 專案，專案檔是 MyApp.csproj，建構完成後會產生 MyApp.dll 與相關的發佈檔案。

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY MyApp.csproj .
RUN dotnet restore MyApp.csproj

COPY . .
RUN dotnet publish MyApp.csproj -c Release -o /out --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app

COPY --from=build /out .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

<!-- 講者備註：此例選用官方 Linux .NET 10 SDK/ASP.NET Image，假設 ASP.NET Core framework-dependent publish、預設 AssemblyName 為 MyApp、Image 提供 APP_UID（內建非 root app 使用者）與預設 HTTP 8080 設定；若公司專案修改 Port、AssemblyName、NuGet 設定或檔案權限，需調整。使用附錄 D 的 .dockerignore。 -->

第一個 Stage 使用 SDK，先 restore 再複製原始碼，最後 publish 至 /out。--no-restore 避免重複還原。

第二個 Stage 使用 ASP.NET Runtime Image，COPY --from=build /out . 從 build Stage 的絕對路徑 /out 複製產物至 /app，再以官方 Image 提供的非 root 使用者執行 MyApp.dll。

預設輸出最後一個 Stage，因此最終 Image 不包含 SDK Stage 的整組 Layers；但 Builder 仍可能保留其 Cache。

<!-- 講者備註：多專案 Solution 須在 restore 前提供所有相關 csproj、NuGet.config、Directory.Build.props 等輸入；APP_UID 與 8080 依本例官方 Image 設定。 -->

### 4.3 Multi-stage Build — Frontend

接著看 Vite 靜態前端。建構需要 Node.js 與 npm，但產出的 HTML、CSS、JavaScript 只需要 Web Server 提供給瀏覽器，因此執行環境可以改用 NGINX。

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist/ /usr/share/nginx/html/
EXPOSE 80
```

第一個 Stage 先複製 package.json 與一致的 lockfile，透過 npm ci 安裝依賴，再複製原始碼並 build。第二個 Stage 只將 dist 內容複製到 NGINX 的靜態檔案目錄，沿用其預設啟動設定，不必包含 Node.js 或前端建構工具。

<!-- 講者備註：限靜態前端；SSR、特殊路由或 Runtime 設定需另行處理。 -->

### 4.4 Dockerfile Optimization — Putting It All Together

回頭看兩份 Dockerfile：選擇 Base Image 是為了重用環境，COPY 與 .dockerignore 控制輸入，先安裝依賴再加入原始碼是為了重用 Cache，Multi-stage 則讓最終 Image 只包含執行所需的內容，並可選擇適當的執行權限。

設計 Dockerfile 不必追求行數或 Layer 數量最少，而要判斷每一步需要哪些輸入、留下什麼結果，以及執行時是否真的需要。這套判斷方式可以應用到不同語言的專案。

---

# 講者準備與實驗附錄（非口語稿）

以下內容供分享前準備，不屬於需要逐字念出的課程內容。所有操作以 Linux Container 與可正常連線取得套件、Base Image 的 Docker 環境為前提。

## A. Base Image 對照：重用 Python Image vs. 自行建立 Python 環境

**用途：**對應 2.1 的概念對照。兩份完整 Dockerfile 放在完成 Chapter 2 主要指令講解之後展示，避免在 2.1 就要求學員理解尚未介紹的 COPY、ADD、RUN、WORKDIR 或 CMD。官方 Python Dockerfile 可在 2.1 作為既有 Image 也由 Dockerfile 建構的證據，不逐行展開。

**共用檔案：**

`app.py`

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def hello():
    return {"message": "Hello Docker"}
```

`requirements.txt`

```text
fastapi
uvicorn
```

### 方法 A — 直接沿用現成 Python Image

`Dockerfile.prebuilt`

```dockerfile
FROM python:3.13-slim-trixie
WORKDIR /app
RUN python3 -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt
COPY app.py .
CMD ["/opt/venv/bin/python", "-m", "uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 方法 B — 從 scratch 開始，自行準備 Python

`FROM scratch` 本身無 Shell、套件管理器與系統函式庫，所以需要先提供基本的系統檔案。本例使用 Debian 的 `debootstrap` 在 Dockerfile 外準備最小系統檔案，而不是先使用另一份 Docker Image。這是具體的 bootstrap（初始環境準備）步驟，不能省略或假裝是 Docker 自動完成的工作。

在具備 debootstrap 的 Debian/Ubuntu Linux 環境，以獨立的空目錄操作，並將系統封存檔放入示範專案根目錄。需使用與目標 Container 相容的 CPU 架構。

```bash
rootfs=$(mktemp -d)
sudo debootstrap --variant=minbase trixie "$rootfs" https://deb.debian.org/debian/
sudo tar --numeric-owner -C "$rootfs" -cf "$PWD/debian-rootfs.tar" .
```

`Dockerfile.from-scratch`

```dockerfile
FROM scratch
ADD debian-rootfs.tar /
RUN apt-get update \
    && apt-get install -y --no-install-recommends python3 python3-venv ca-certificates \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
RUN python3 -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt
COPY app.py .
CMD ["/opt/venv/bin/python", "-m", "uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

預期可分別建構與啟動：

```bash
docker build -f Dockerfile.prebuilt -t lesson2-python:prebuilt .
docker build -f Dockerfile.from-scratch -t lesson2-python:custom .
docker run --rm -p 127.0.0.1:8001:8000 lesson2-python:prebuilt
docker run --rm -p 127.0.0.1:8002:8000 lesson2-python:custom
```

兩個 `docker run` 請在不同 Terminal 執行，再確認兩個 HTTP Endpoint 皆可取得相同的應用程式回應。兩份 Dockerfile 都使用 Python 3.13 系列及相同的應用程式；官方 Image 與 Debian 套件的 Python patch 版本、安裝方式、系統檔案、設定及 Layers 可能不同。若要求精確版本一致，需另外固定並驗證所有相依版本。

**講者注意：**這個範例證明的是「可以自行準備達成同一應用程式需求的環境」，不是逐位元重現官方 Image，也不是聲稱已完整重製 Python 官方 Image 的建構腳本。方法 B 的初始檔案來自 debootstrap，不是無中生有。若現場不適合操作 debootstrap，只展示事先準備的 Dockerfile 與驗證結果；不要把它當成已實測的示範。本組實驗請使用獨立目錄，避免大型 rootfs 封存檔影響後面 Cache 實驗。

## B. Layer 與 Image Configuration 對照實驗

在獨立空目錄建立以下 Dockerfile（範例中的 `dd`、`rm` 和 Shell 由 Alpine 提供）：

`Dockerfile.separate`

```dockerfile
FROM alpine:3.22
RUN dd if=/dev/urandom of=/tmp/demo.bin bs=1048576 count=10
RUN rm /tmp/demo.bin
```

`Dockerfile.combined`

```dockerfile
FROM alpine:3.22
RUN dd if=/dev/urandom of=/tmp/demo.bin bs=1048576 count=10 \
    && rm /tmp/demo.bin
```

```bash
docker build -f Dockerfile.separate -t lesson2-layer:separate .
docker build -f Dockerfile.combined -t lesson2-layer:combined .
docker image ls lesson2-layer
docker run --rm lesson2-layer:separate sh -c 'test ! -e /tmp/demo.bin'
docker run --rm lesson2-layer:combined sh -c 'test ! -e /tmp/demo.bin'
docker image inspect --format '{{json .RootFS.Layers}}' lesson2-layer:separate
docker image inspect --format '{{json .RootFS.Layers}}' lesson2-layer:combined
```

**預期觀察：**兩者的最終檔案系統皆找不到 demo.bin，但 separate 的新增檔案資料仍存在較早的 Layer，Image 大小通常明顯較大。使用隨機資料是為了避免大量零值在壓縮後過度縮小，掩蓋實驗目的。`RootFS.Layers` 用於檢查實際檔案系統層；Image 大小的顯示與實際主機新增磁碟用量並非同一概念。

如需驗證 ENV 與 WORKDIR 的差異，可以再建構以下三份 Dockerfile：

```dockerfile
# Dockerfile.config
FROM alpine:3.22
ENV DEMO=hello
```

```dockerfile
# Dockerfile.workdir
FROM alpine:3.22
WORKDIR /lesson2-new-directory
```

```dockerfile
# Dockerfile.existing
FROM alpine:3.22
WORKDIR /
```

```bash
docker pull alpine:3.22
docker build -f Dockerfile.config -t lesson2-config:env .
docker build -f Dockerfile.workdir -t lesson2-config:workdir .
docker build -f Dockerfile.existing -t lesson2-config:existing .
docker image inspect --format '{{json .RootFS.Layers}} {{json .Config.Env}} {{json .Config.WorkingDir}}' alpine:3.22 lesson2-config:env lesson2-config:workdir lesson2-config:existing
```

**預期觀察：**ENV 改變 Configuration，但不需要新增檔案系統層；不存在的工作目錄會被建立，可能多出檔案系統層；已存在的工作目錄只需變更設定。不要單獨用 `docker history` 的列數推論檔案系統 Layer 數量。

## C. Build Cache 對照實驗

在新的獨立目錄建立附錄 A 的 `app.py` 與 `requirements.txt`，再建立 Chapter 3 的兩份 Dockerfile，分別命名為 `Dockerfile.before` 與 `Dockerfile.after`。

建立 `.dockerignore`：

```text
.git
.env
__pycache__
.venv
```

第一輪：建立兩份 Image，確保相應的建構成果存在。

```bash
docker build --progress=plain -f Dockerfile.before -t lesson2-cache:before .
docker build --progress=plain -f Dockerfile.after -t lesson2-cache:after .
```

第二輪：只修改 `app.py` 的回應內容，確認 `requirements.txt` 未改動，使用相同的 Builder，再執行兩次 Build。

```bash
docker build --progress=plain -f Dockerfile.before -t lesson2-cache:before .
docker build --progress=plain -f Dockerfile.after -t lesson2-cache:after .
```

**預期觀察：**before 的 `COPY . .` 與依賴該結果的安裝步驟通常重新處理；after 的 `COPY requirements.txt .` 與安裝套件步驟通常顯示 `CACHED`，只需重新處理後面受原始碼改動影響的步驟。兩個建構必須維持相同 Base Image、Builder、相關參數與有效 Cache。不要在兩輪之間清理 Cache 或要求重新取得更新的 Base Image。

第三輪：修改 requirements.txt（例如增加一個原本沒有的套件），再次建構兩份 Image，若變更後的輸入沒有先前的匹配快取，預期兩者的套件安裝步驟都需要重新處理。可另外展示 `docker buildx du` 的輸出，但不需要為了展示而清理共用 Builder 的 Cache。

## D. Multi-stage Build 準備與驗證

### ASP.NET Core

使用單一、無其他專案參考的 .NET 10 Web 專案，預設 AssemblyName 為 `MyApp`，並使用 Chapter 4 的 Dockerfile。可用 `dotnet new web -n MyApp -f net10.0` 建立簡單示範專案，再進入該專案目錄。依實際 SDK 可用性確認模板與版本。

`.dockerignore` 至少排除：

```text
.git
.env
**/bin
**/obj
```

```bash
docker build -t lesson2-dotnet:multi .
docker run --rm -p 127.0.0.1:8081:8080 lesson2-dotnet:multi
```

以瀏覽器或 HTTP Client 確認服務回應。可使用相同 Dockerfile 建構 `build` Stage 以觀察 SDK 環境與最終 Image 的差異：

```bash
docker build --target build -t lesson2-dotnet:build .
docker image ls lesson2-dotnet
```

此處 `build` Stage Image 不是正式部署用的單階段方案，只是方便觀察包含建構工具的階段與最終 Runtime Image 的差異，不能拿其大小宣稱精確代表所有單階段方案。

### Vite 靜態前端

使用具備 `package.json`、與其一致的 `package-lock.json`、`npm run build` 及 `dist` 輸出目錄的 Vite 專案。需要確認 Node.js 版本符合專案依賴的要求。

`.dockerignore` 至少排除：

```text
.git
.env
node_modules
dist
```

若專案需要建構時的公開設定，應依需求有意識地提供，不能依賴排除的檔案或把秘密放進靜態前端產物。

```bash
docker build -t lesson2-frontend:multi .
docker run --rm -p 127.0.0.1:8082:80 lesson2-frontend:multi
docker build --target build -t lesson2-frontend:build .
docker image ls lesson2-frontend
```

預期瀏覽器可透過 Host 的 8082 Port 存取靜態網站，最終 Image 不需要 Node.js 建構環境。可比較最終 Image 與 build Stage，並驗證 NGINX 的啟動設定來自其 Base Image。若專案採用 SSR、特殊路由或 NGINX 設定，需依需求調整。

---

# 審查紀錄（非口語稿）

## 1. 知識依賴與跨章銜接

| 審查問題 | 本稿處理方式 |
|---|---|
| 是否重講 Lesson 01？ | 僅承接其 Image 定義、既有操作和範例；直接深入 Image 內部結構。RUN/CMD 等簡略介紹過的指令允許深入。 |
| Image 尚未解釋 Layer 時是否已依賴該術語？ | 1.1 先建立檔案與設定的區別；1.2 以連續檔案狀態引入 Layer。 |
| Diff 的比較基準是否具體？ | 由空檔案系統開始，明確比較前面所有 Layers 疊加後的狀態；不暗示只保存字元級差異。 |
| 不可變性如何帶到可重用性？ | 先證明既有 Layer 不受後續變動影響，再引入不同 Image 共用相同內容的情境。 |
| 第一章最後能否自然進入 FROM？ | Writable Layer 已移入不可變性段落，最後以重用既有 Python 環境的需求直接銜接 FROM。 |
| FROM scratch 範例會不會提前要求理解其他指令？ | 2.1 只展示 FROM 及白話建構步驟，附錄 A 完整 Dockerfile 在 Chapter 2 主要指令介紹完畢後使用。 |
| 如何判斷指令是否新增 Layer？ | 2.2 逐一說明各 Dockerfile 指令是否建立 Layer，以及對 Image Configuration 的影響。 |
| Build Context 是否突然出現？ | 先指出程式檔案位於外部建構機器、Docker 必須知道來源；利用既有 docker build 命令解釋 Context，才開始使用 COPY 來源語法。 |
| 指令比較是否有先備知識？ | COPY→ADD，RUN→ENV→ARG，CMD→ENTRYPOINT；比較皆出現在兩個概念已經建立之後。 |
| 設定指令分類是否誤導成階段互斥？ | 準備環境與定義 Container 行為是教學目的分組，不是聲稱設定僅在某一階段生效。 |
| 如何區分 Layer Sharing、Base Image 與 Build Cache？ | 共用既有檔案系統層 → 以現成 Image 作建構起點 → 判斷能否跳過前次已完成的建構步驟；三者不混為一談。 |
| Multi-stage Build 為何在 Cache 後面？ | 不宣稱存在必然技術依賴；先改善建構過程，再提出最終 Image 仍可能含有無用建構工具的問題，最後以兩種實務專案整合。 |

## 2. 技術反例與限制

- Image History 的每列不一定對應到 Filesystem Layer。一般 Docker BuildKit 建構情境中，RUN、COPY、ADD 會建立對應的 Layer，其內容可以為空。
- 同一 Layer 的內容可重用，不代表只要軟體版本相同就一定是同一 Layer；也不代表一定存在可使用的 Build Cache。
- 已在前層保存的檔案不會因後層刪除而消失；同一步驟內建立並清理暫存檔的效果，與跨步驟刪除不同。
- EXPOSE 不會開啟應用程式監聽或建立 Host Port Mapping；Docker 的 -P 可採用這些宣告資訊。VOLUME 在一般 Docker Container 建立時可觸發匿名 Volume 掛載，因此不能將兩者視為完全等效的被動標記。
- CMD/ENTRYPOINT 的搭配與覆寫示範限定使用 Exec Form；不概括 Shell Form 的特殊行為。Shell Form、Exec Form 已於 2.3 簡介，並非罕見語法。
- ARG 不會自動成為 Runtime 環境變數，但值仍可能留在歷史、相關資料或建構產物；禁止把 ARG 當秘密資料保護機制。
- Builder 的 Cache 不等於最終 Image，且不存在適用於所有 Docker 安裝方式的固定主機路徑。快取命中亦不代表遠端套件為最新版。
- C# 與前端範例均為特定專案類型的示範，不宣稱可不修改地適用於所有公司專案。Build Stage 不出現在最終 Image 的繼承鏈中，不代表 Builder 上沒有其 Cache 或暫存成果。

## 3. 口語與素材審查

- 四章均有可直接閱讀的完整敘述與結尾，不以提綱替代口語稿。逐段文字串講審查重點為：問題是否先於答案、術語是否先於依賴、比較是否在概念建立後發生、章節是否有新的學習成果。
- 必要圖片：Layer Diff 與累積檔案系統狀態、CMD/ENTRYPOINT 行為對照、Multi-stage 產物傳遞；另標記可選示意圖與必要實驗。
- 2.1 的 FROM 範例刻意拆成概念對照與完成本章後的完整實作。2.2 的 Layer 影響判斷貫穿講解，不再安排重複的指令分類總結。
- 最後一章不另外重講各指令定義，而以 C# 和前端範例驗證知識可以跨語言應用。
- 四章及實驗範圍維持不變；預估 50 分鐘，實際時間待試講。實際時間仍需試講，附錄及講者備註不列入必念文字。
- 本次已完成文字層級的結構與口語連貫性審查，未實際播放語音試講、未於 Docker Engine 執行實驗，不能保證所有範例已通過實機驗證。本稿同步至 GitHub，尚未轉為正式 Confluence 教材。

## 4. 技術查核來源

- [Sharing Materials Design Principles（使用者 GitHub Skill，main）](https://github.com/c0004512000/Skills/blob/main/Learning/sharing-materials-design-principles/SKILL.md)
- [Lesson 02 現行 Course Outline](https://github.com/c0004512000/Learning/blob/main/Docker/Lesson-02/COURSE_OUTLINE.md)
- Lesson 01 Confluence 正式教材 PDF（2026-11-25 上傳版本，6 頁）；以前次讀取的完整正文為先備知識基準。
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker storage drivers / layers](https://docs.docker.com/engine/storage/drivers/)
- [OCI Image Layer specification](https://github.com/opencontainers/image-spec/blob/main/layer.md)
- [Docker build context](https://docs.docker.com/build/concepts/context/)
- [Docker build cache invalidation](https://docs.docker.com/build/cache/invalidation/)
- [Optimize cache usage](https://docs.docker.com/build/cache/optimize/)
- [Cache storage backends](https://docs.docker.com/build/cache/backends/)
- [Docker container builder driver](https://docs.docker.com/build/builders/drivers/docker-container/)
- [BuildKit configuration](https://docs.docker.com/build/buildkit/toml-configuration/)
- [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Python official Image Dockerfile — 3.13 slim-trixie](https://github.com/docker-library/python/blob/master/3.13/slim-trixie/Dockerfile)
- [Debian trixie Python virtual environment package](https://packages.debian.org/trixie/python3-venv)
- [Microsoft Learn — Build ASP.NET Core Docker Images](https://learn.microsoft.com/zh-tw/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-10.0)