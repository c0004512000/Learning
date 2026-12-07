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

Docker Image 就是以這種方式組織檔案系統。每個 Layer 記錄相對於前面所有 Layer 疊加後的狀態，新增、修改或刪除了哪些內容，這些差異稱為 Diff。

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

這就是我們上次 Dockerfile 第一行的 FROM 指令所要做的事情。這次我們換用同系列的 Python 3.13 Image 作為範例。

```dockerfile
FROM python:3.13-slim-trixie
```

這裡的 FROM 就是用來指定我們要從哪一份 Image 開始建構。被我們選作建構起點的這份 Image，就是 Base Image。

Base Image 並不是另外一種特殊的 Image。它本質上就是一份已經建構好的 Image，包含我們剛才講的檔案系統 Layers 與相關設定。它可以是其他人做好的，也可以是我們自己先前建構的成果。

所以我們使用這一行的時候，並不是請 Docker 重新安裝 Python，而是選擇已經準備好 Python 的 Image，直接以它的檔案系統和設定作為起點，再準備我們自己的應用程式。

大家可能會覺得 Python Image 好像是 Docker 本身提供的一種特殊環境，但實際上不是。Python 官方 Image 的建構檔案是公開的，我們也能看到它本身同樣是透過 Dockerfile 建構出來的。

例如我們現在選的 Python 3.13 slim-trixie，官方的 Dockerfile 是從 Debian trixie-slim 開始，接著自行準備 Python 需要的系統函式庫、下載及建構 Python，並設定相關資訊。

<!-- 講者備註：展示官方 Dockerfile 連結 https://github.com/docker-library/python/blob/master/3.13/slim-trixie/Dockerfile ，以 FROM 和內容區段為主，不逐行解釋官方腳本，也不要求學員理解尚未教授的指令。版本名稱中的 slim/trixie 只需說明是本次選用的精簡 Debian 系列變體，不深入 Tag/Registry。 -->

現在把兩種做法放在一起比較。

```dockerfile
# 方法 A：沿用已經建構好的 Python Image
FROM python:3.13-slim-trixie
# 接著準備自己的應用程式與相依套件
```

```dockerfile
# 方法 B：從空的檔案系統開始
FROM scratch
# 先放入必要的系統檔案
# 自己安裝 Python 3.13 與所需函式庫
# 接著準備同樣的應用程式與相依套件
```

<!-- 講者備註：上面是概念對照，註解並非可執行建構操作；完整兩份 Dockerfile 與系統檔案準備方式放在附錄 A，完成本章指令教學後再展示。不要將這兩個片段當作已能啟動應用程式的實際範例。 -->

第二種做法我們還是寫了 FROM，但是指定 scratch。scratch 是 Docker 提供的特殊起點，代表不從任何既有 Image 繼承檔案系統內容。

不過，空的檔案系統是真的空的，連平常用來解讀並執行文字指令的 Shell，例如 /bin/sh，都沒有。因此如果我們要從 scratch 建構 Python 環境，首先還是需要提供能夠運作的基本系統檔案或其他適合的執行檔。不是只寫了 FROM scratch，後面就能直接執行安裝指令。

兩種方式的差異是，第一種沿用已經建構好的內容，第二種由我們自行提供與準備環境。只要最後準備的內容符合應用程式的需求，兩種方式都可以讓同一支程式正常執行。但這不表示兩份 Image 的內部內容、設定或 Layers 必然完全一樣。

因此，Base Image 的重點就是重用既有的建構成果，不是我們無法自己準備這些東西。

### 2.2 Preparing the Application Environment

好，那現在透過 FROM，我們已經有一個建構起點，但還沒有把自己的應用程式放進去。

我們接下來可能要建立資料夾、複製程式碼、安裝套件，或設定環境變數。這些事情最後留下的結果，其實不完全一樣。

例如安裝一個 Python 套件，正常來說會將新的檔案寫進檔案系統。但是如果我們只是設定一個環境變數，它也可以只存在於 Image 的設定資訊中，不一定要寫成檔案。

還記得第一章嗎？Image 裡有檔案系統內容與設定資訊，而 Layer 所記錄的是檔案系統的差異。

所以，當 Dockerfile 的某個建構步驟留下需要保存的檔案系統變動，Docker 就可以將這個步驟完成後的檔案系統，與步驟開始前的檔案系統狀態比較，將需要保存的差異記錄為新的 Filesystem Layer；如果它只是修改 Image Configuration，就不需要為了這個設定新增一個包含檔案系統差異的 Layer。

另外，也有些指令是在提供建構過程所需的資訊，不一定會直接成為最終 Image 的內容。

這是接下來看指令時的判斷方法。不是看這一行長得像什麼，而是看它實際做了什麼，以及哪些結果被保存了下來。

<!-- 建議圖片：一次建構步驟可能留下 Filesystem diff、Image Configuration 的變化，也可能只改變建構時的參數；三個面向不互斥。不要畫成每一行必然新建一個 Layer。 -->

#### 講解段落：WORKDIR

第一個先講 WORKDIR。

```dockerfile
WORKDIR /app
```

它是用來指定工作目錄，之後需要在某個目錄下執行的操作，就會以這個目錄為基準。這個設定也會成為 Container 啟動時的預設工作目錄。

另外，如果指定的目錄不存在，Docker 也會建立它。所以指定工作目錄本身是設定資訊，但建立目錄則是檔案系統的變動。這就是一個指令可能同時影響兩個部分的例子。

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

COPY 保留封存檔本身，ADD 則會自動解開支援的本地 tar 封存檔。ADD 也支援遠端 URL 或 Git Repository，但遠端 tar 預設不會像本地 tar 一樣自動解開。單純複製時優先使用 COPY。兩者留下的檔案系統差異都可保存為 Layer。

#### 講解段落：RUN

有了 requirements.txt，接下來就要安裝套件。

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

RUN 就是在 Image 建構的過程中執行指定的指令。這裡會實際呼叫 pip，去安裝 requirements.txt 裡指定的相依套件。

這些套件被安裝到目前建構環境的檔案系統裡，留下的檔案系統變動就能成為新的 Layer。因此我們才不需要每次啟動 Container 的時候都重新執行 pip install。

我這裡想特別說明，RUN 並不是把指令本身打包進一個 Filesystem Layer。它是真的執行了指令，而 Layer 記錄的是執行後留下的檔案系統差異。

舉個例子，如果我只執行 RUN echo hello，它會在建構時輸出 hello，但沒有因此留下新的檔案內容。如果我執行 RUN echo hello 並把輸出寫進 /hello.txt，這就會在檔案系統裡留下新的檔案。

```dockerfile
RUN echo hello
RUN echo hello > /hello.txt
```

所以不能單純從 RUN 這個字就判斷有多少新的檔案內容。Docker 的建構紀錄可能仍有對應的項目，甚至可能涉及空的差異，但我們現在討論的是實際保存的檔案系統差異。

再回到第一章的刪除檔案案例。如果我先透過一個 RUN 下載 100 MB 的檔案，再透過下一個 RUN 刪除它，下載的檔案仍然保存在之前的 Layer 裡。

但是如果我在同一個 RUN 裡下載、使用、最後刪除它，當這個步驟結束時，這個暫存檔已經不在最後要保存的檔案系統差異裡了。

```dockerfile
# 兩個步驟
RUN echo temporary > /tmp/demo.txt
RUN rm /tmp/demo.txt
```

```dockerfile
# 同一個步驟內完成建立與清除
RUN echo temporary > /tmp/demo.txt && rm /tmp/demo.txt
```

這裡用 echo 產生一個小檔案，來代表剛才所說的下載暫存檔。兩份 Image 最後都看不到 demo.txt，但前者曾經在獨立的 Layer 保存過它，後者則沒有留下這個檔案。

<!-- 講者備註：正式實驗使用附錄 B 的較大隨機資料檔，讓大小差異更明顯；不需要連線下載外部範例。 -->

這就是一個從 Layer 不可變性的原理，推導出 Dockerfile 最佳化方式的例子。

不過這不是說所有 RUN 都應該合併成一行。不同的操作有不同的重用需求，等我們談到如何重用先前的建構結果，就能理解為什麼還需要考慮指令如何拆分。

#### 講解段落：ENV 與 ARG

現在我們已經知道建構時會實際執行一些程式，也知道這些程式可能需要參數或環境變數。

假設我希望 Python 在輸出 Log 時，不要等到輸出緩衝區累積了一些內容才送出，可以設定 Python 本身支援的環境變數。

```dockerfile
ENV PYTHONUNBUFFERED=1
```

ENV 是用來設定環境變數的指令。後面的建構操作可以使用這個環境變數，而當這份 Image 被拿來建立 Container 時，這個環境變數也會自然帶進去，除非我們在建立 Container 時另行覆寫。

但有時候我們希望可以在建構 Image 時傳入不同的參數，卻不希望這個變數本身變成 Container 的預設環境變數。

例如我希望每一次建構可以選擇某個相依套件的版本，就可以使用 ARG。

```dockerfile
ARG REQUESTS_VERSION=2.32.5
RUN pip install --no-cache-dir "requests==${REQUESTS_VERSION}"
```

ARG 在這裡宣告了一個建構參數及其預設值，而後面的 RUN 就可以使用這個值。

在建構時也可以透過 --build-arg 傳入其他值。

```bash
docker build --build-arg REQUESTS_VERSION=2.32.4 -t my-app .
```

這個參數改變的結果是，RUN 可能會安裝不同版本的套件。但是當我們使用這份 Image 啟動 Container，REQUESTS_VERSION 本身並不會自動成為 Container 的環境變數。

所以 ENV 與 ARG 最主要的差異，是 ENV 會將設定保存在 Image 裡面，成為 Container 的預設環境變數；ARG 則是提供給建構過程使用的參數。

當然，如果我刻意透過 ENV 將 ARG 的值保存下來，或者在 RUN 中將 ARG 寫進檔案，相關的值或其造成的結果還是可能保留在 Image 中。

因此 ARG 不會自動變成 Runtime 環境變數，也不表示它適合拿來傳遞密碼或 Token。ARG 的值可能出現在建構歷史或建構相關資料中，ENV 更會保留在設定資訊裡。需要敏感資料的建構應使用專門的秘密資料傳遞方式，這次先不展開。

這裡也可以回到我們剛才的判斷方法：ENV 宣告本身改的是設定資訊，ARG 宣告本身則是提供建構參數，不需要因為設定變數就額外建立檔案內容。至於使用這些變數的 RUN 會不會改變檔案系統，那要看 RUN 實際做了什麼。

<!-- 建議在此展示附錄 B 的 ENV、WORKDIR 對照：使用 docker image inspect 觀察同一 Base Image 的實際 RootFS.Layers、Config.Env 與 Config.WorkingDir。這裡只需讓學員看到檔案系統層與設定是分開記錄的，不介紹 inspect 的完整操作。 -->

#### 講解段落：USER

接下來是 USER，它用來指定使用者身分。

```dockerfile
RUN useradd --create-home appuser
USER appuser
```

第一行是在目前的建構環境中建立一個使用者，因此會修改 /etc/passwd 等系統檔案。第二行則是指定後續 RUN 指令與 Container 啟動時預設使用哪個身分。

這兩件事情要分開理解。USER 本身不會幫你建立這個使用者，也不會自動把所有檔案的擁有者改成這個使用者。

如果應用程式不需要以 root 身分執行，我們可以在準備好所需的目錄與權限之後，選擇用非 root 的身分來啟動服務，減少不必要的權限。實際帳號建立工具取決於所用的 Base Image。

<!-- 講者備註：以上 useradd 適用於含有該工具的 Debian 系列環境；不要暗示 Alpine 或 scratch 一定可直接執行。 -->

### 2.3 Defining Container Behavior

到這裡，我們已經可以準備應用程式需要的檔案跟相關設定。接下來要處理的是另一件事：使用這份 Image 建立 Container 的時候，我希望它怎麼啟動，以及有哪些預設行為？

#### 講解段落：CMD 與 ENTRYPOINT

先看上次分享使用過的 CMD。

```dockerfile
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

這個指令在建構時會將預設的啟動資訊保存下來，並不會在建構 Image 時真的啟動 Uvicorn。等到我們透過 docker run 建立並啟動 Container，Docker 才會根據這個設定執行應用程式。

所以 RUN 跟 CMD 的差異，並不只是兩個不同的語法。一個是建構時真的執行某個操作，另一個則是提供 Container 啟動時使用的預設指令或參數。

接下來我們再看一個和 CMD 經常搭配使用的指令，ENTRYPOINT。

假設我希望這份 Image 主要就是用來執行 Uvicorn，但是啟動時的參數可以讓使用者依需求調整。我就可以把 Uvicorn 這個執行程式定義在 ENTRYPOINT，而預設的參數則放在 CMD。

```dockerfile
ENTRYPOINT ["uvicorn"]
CMD ["app:app", "--host", "0.0.0.0", "--port", "8000"]
```

這裡先說明一下，方括號裡每個引號中的字串都是一個獨立的命令或參數。我們現在先用這種寫法做示範，不深入不同的指令撰寫形式。

如果我們直接執行 docker run my-app，Docker 就會使用 ENTRYPOINT 裡的執行程式，加上 CMD 裡的預設參數。

假設我想要改成使用 9000 Port，可以這樣做。

```bash
docker run --rm my-app app:app --host 0.0.0.0 --port 9000
```

這些跟在 Image 名稱後面的參數會取代原本 CMD 的整組預設內容，然後被傳給 ENTRYPOINT。注意，是替換整組，不是只替換最後一個 Port 參數。所以在這裡我們把需要的參數重新提供一次。

如果沒有 ENTRYPOINT，而只有第一個範例那樣的 CMD，跟在 Image 名稱後面的命令就會取代預設的 CMD，包含原本要執行的程式。

這就是兩者重要的差異。ENTRYPOINT 可以用來指定這份 Image 主要要執行的程式；CMD 可以提供預設參數，也可以在沒有 ENTRYPOINT 時提供完整的預設指令。

ENTRYPOINT 也不是永遠不能更改，我們仍然可以透過 docker run 的 --entrypoint 明確覆寫它。例如用來檢查 Image 內的 Python 版本，可以在 Python Image 上指定：

```bash
docker run --rm --entrypoint python my-app --version
```

這裡我們不是要深入 Docker CLI，只是透過這些結果讓大家理解 Image 所設定的是預設行為，而不是 Container 永遠不能調整的限制。

<!-- 必要示範素材：三種情境並排（只有 CMD、ENTRYPOINT + CMD、執行時提供參數）。顯示實際組合出的命令，不使用「ENTRYPOINT 無法覆寫」的錯誤描述。若 Base Image 自帶 ENTRYPOINT，只有 CMD 的示範必須使用確認沒有繼承 ENTRYPOINT 的 Image 或明確清除它。 -->

#### 講解段落：EXPOSE

```dockerfile
EXPOSE 8000
```

EXPOSE 宣告應用程式預期使用的 Container Port，不會讓程式開始監聽，也不會自動發布 Host Port。需要 Port Mapping 時仍由 docker run 的 -p 等設定決定。

#### 講解段落：VOLUME

Volume 是 Docker 管理、可掛載至 Container 目錄的獨立儲存空間。

```dockerfile
VOLUME ["/data"]
```

VOLUME 宣告掛載位置；一般 Docker 建立 Container 時，若未另外指定該位置的掛載，會建立匿名 Volume。它不指定固定 Host 路徑或 Volume 名稱。

#### 講解段落：HEALTHCHECK

Container 正在執行不代表服務健康。HEALTHCHECK 設定 Docker 在 Container 執行期間定期執行檢查，例如：

```dockerfile
HEALTHCHECK CMD curl -f http://localhost:8000/health || exit 1
```

假設 Image 內有 curl，且服務提供 /health。Docker 依檢查結果更新健康狀態，unhealthy 本身不會自動觸發重啟。

<!-- 講者備註：Kubernetes 需另外定義健康檢查；EXPOSE 可供 docker run -P 使用。原有技術反例保留於附錄。 -->

### 2.4 Additional Instructions

除了剛才提到的指令之外，Dockerfile 還有一些具有特定用途的指令。我們快速認識一下，之後如果看到它們，至少知道大致是在做什麼。

LABEL 是用來為 Image 記錄自訂資訊，例如維護者、應用程式名稱、原始碼位置等等。這些描述性的資料也稱為 Metadata，可以供管理工具或其他程式讀取，本身不會因此改變應用程式的執行行為。

SHELL 可以指定 Dockerfile 中某些指令預設使用哪一種 Shell。剛才我們有看到 RUN 可以直接寫成一行指令，也有看到 CMD 和 ENTRYPOINT 可以寫成方括號裡的一組字串。前者由 Shell 解讀的寫法稱為 Shell Form，後者直接指定執行程式與參數的寫法稱為 Exec Form。這兩種形式對參數解讀與程式啟動方式有差異；今天只需要知道兩種寫法存在，CMD 和 ENTRYPOINT 的示範都以 Exec Form 為準。

ONBUILD 是用來將一個建構指令記錄在 Image 裡，等到之後其他 Image 以它作為 Base Image 時，再觸發這個建構指令，而不是當下就執行。

STOPSIGNAL 則是設定 Docker 停止 Container 時，預設要傳給主要 Process 的停止訊號。

MAINTAINER 是以前記錄維護者資訊的指令，現在已經被棄用，可以改用 LABEL。

這些我們今天先不深入，不代表它們在所有公司的環境裡都不常見。例如 LABEL 在需要管理大量 Image 的系統中，就可能很有價值。

<!-- 示範素材：回到 2.1 的兩種 Python 建構方式，展示附錄 A 的兩份完整 Dockerfile，指出哪幾行是自行準備 Python 環境、哪幾行是兩份 Image 共通的應用程式設定；不逐行重講。 -->

現在回頭看一開始的兩種 Python 建構方式。左邊我們直接沿用現成的 Python Image；右邊則先從空的檔案系統放入基本系統檔案，再自行安裝 Python 與必要函式庫。後面準備應用程式的部分，可以採用相同的做法。這樣大家應該能更具體地看出 FROM 幫我們重用了什麼。

好，到這邊我們已經知道如何沿用現有的 Image，如何準備應用程式所需的檔案與設定，以及如何定義 Container 啟動時的預設行為。

回想剛才 FROM 的例子，我們可以沿用其他人已經建構好的內容，所以不需要每次重新準備 Python。

那如果現在不是沿用別人的成果，而是重複使用我們自己前一次建構的成果呢？

假設我們今天只有修改 app.py 裡面的一行程式碼，但是 Python 版本沒有變，requirements.txt 也沒有變。我們再次執行 docker build 的時候，真的還需要重新安裝所有套件嗎？

---

## Chapter 3 — Understanding Build Cache

### 3.1 What Is Build Cache?

我們可以利用先前的建構成果，避免重新執行不必要的建構操作。這就是 Build Cache 要解決的事情。

假設上一次 Build 已經成功執行了安裝 Python 套件的步驟，相關的建構結果也還被保留著。如果這一次的建構條件沒有改變，Docker 就可能直接使用之前的結果，不必真的再跑一次 pip install。

這個觀念跟第一章的 Layer 可重用性有關：如果先前產生的檔案系統內容沒有必要重新製造，既有的不可變 Layer 可以繼續被使用。

不過這兩個概念不能畫上等號。Layer Sharing 說的是既有的檔案系統 Layer 能不能被不同的 Image 共用；Build Cache 則是說 Docker 能不能找到並判斷某個先前建構的結果適合用於這次建構，讓這個建構步驟不需要重新執行。這種結果可能涉及檔案系統，也可能涉及設定或其他建構資訊。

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

既然 Cache 可以重用，那 Docker 到底是根據什麼判斷要不要重用？

我們先想像兩次建構都使用相同的 Builder，而且相關的 Cache 還沒有被清除。

一般來說，Docker 需要根據目前這個建構步驟的指示，以及這個步驟所依賴的相關輸入與前置建構結果，判斷是否有符合的既有結果可以使用。

找到符合條件的結果，這個步驟就可能不必重新執行，這叫做 Cache Hit。如果找不到符合的結果，這個步驟就需要重新處理，也就是 Cache Miss。

舉幾個具體例子。

如果原本使用的 Base Image 發生了實際變化，那後面建構步驟的起點也可能跟著改變。

如果今天 COPY 的來源檔案內容發生改變，這個 COPY 原本的建構結果就不再適合直接使用。Docker 會依據這個操作所使用的檔案內容與相關屬性來檢查是否符合快取條件，而不是單純只看檔名或修改時間。

如果 RUN 的指令內容改變，或者它所依賴的前置建構結果發生改變，也可能不再命中原本的 Cache。

在我們今天使用的普通單階段、依序相依的 Dockerfile 裡，一個較早的建構步驟失去快取命中，後面依賴它的步驟通常也會重新處理。因此，把容易改變的內容放到較早的位置，可能會導致後面很多原本沒有必要重新執行的工作被重新執行。

但有一點要特別注意，Docker 不會因為某個遠端套件網站上的最新版本改變，就自動知道一個沒有變更的普通 RUN 指令一定要重跑。

例如 Dockerfile 寫了 RUN pip install requests，這個指令依然相同，前面的建構條件也相同，即使套件網站上出現新版本，Docker 仍可能使用之前的 Cache，而不是重新查詢網站。

因此 Build Cache 的命中不代表所有外部相依套件都是最新版本。如果有需要更新依賴或確保版本一致，還需要另外處理版本管理與更新策略。

<!-- 講者備註：針對 COPY/ADD，官方快取檢查不以 mtime 本身作失效條件；RUN 一般不掃描指令內使用的遠端資源判斷是否有變化。現代 BuildKit 是依相依關係重用，不能將簡化的線性規則推廣到所有獨立 Stage、特殊 COPY --link 或其他進階語法。 -->

### 3.4 Optimizing Dockerfile

好，那我們回到一開始的問題。我只修改了一行 app.py，為什麼有時候整個安裝套件的過程又重新執行了一次？

我們先看看第一種 Dockerfile。

```dockerfile
FROM python:3.13-slim-trixie
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

這裡我先將整個專案都 COPY 進去，再執行 pip install。所以只要 app.py 改變了，前面的 COPY 這個步驟就可能需要重新處理，後面依賴這份檔案系統結果的安裝步驟也通常會重新執行。

問題是，pip install 需要的是 requirements.txt。我只是修改 app.py，根本沒有改變要安裝的套件。

那我可不可以調整一下順序，先只把安裝套件真正需要的 requirements.txt 複製進去，安裝完成之後，再把自己的程式碼放進去？

```dockerfile
FROM python:3.13-slim-trixie
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

這樣只要 requirements.txt 和其他相關建構條件都沒有改變，前面安裝套件的步驟就有機會直接重用 Cache。我改的是 app.py，主要需要重新處理的就是後面複製程式碼，以及相關的後續步驟。

<!-- REQUIRED EXPERIMENT：兩份 Dockerfile 分別執行首次 Build、修改 app.py 後再次 Build。顯示安裝套件步驟是否出現 CACHED；再改動 requirements.txt，觀察兩份 Dockerfile 安裝步驟均需要重新處理。完整實驗方式在附錄 C，結果未實測。 -->

我們可以實際觀察建構時的輸出。如果某個步驟被標記為 CACHED，就表示這次使用了先前的建構結果。

順便提醒一下，前面 pip install 有使用 --no-cache-dir，這個參數是針對 pip 自己的下載快取，跟 Docker 的 Build Cache 是兩件事情。即使關閉了 pip 自己的快取，Docker 還是有機會直接重用整個 RUN 步驟的建構結果。

這裡要記住的不是 Python 一定要先 COPY requirements.txt，而是建構操作應該盡量只依賴自己真正需要的內容，並且在不破壞正確建構順序的前提下，讓比較穩定、成本又高的操作可以先完成，較容易改變的內容則晚一點加入。

剛才講 RUN 的時候，我們提到同一個 RUN 中可以清理暫存檔，避免將那些資料保留在較早的 Layer 裡。但是也不能為了減少 Layer，就把所有操作都合併在一起。因為如果把彼此不必綁在一起的操作全部合併，一個小改變就可能使整個昂貴的建構步驟無法重用。

所以設計 Dockerfile 的時候，應該同時考量檔案系統留下了什麼，以及哪些建構操作可以被有效重用，而不是只追求 Layer 數量越少越好。

現在我們已經知道如何讓建構過程更有效率。但建構得快，不代表最後產生的 Image 就一定合理。

---

## Chapter 4 — Multi-stage Build & Image Optimization

### 4.1 Build Environment vs. Runtime Environment

前面我們一直用 Python 當範例，因為它比較容易展示檔案、套件與啟動設定的關係。

但我們公司還有很多 C# 跟前端專案。在這些專案裡，通常有另外一個重要的步驟，就是先把程式碼建構成真正可以交付或執行的產物。

例如一個 ASP.NET Core 專案，我們會使用 .NET SDK 來還原相依套件、編譯程式，以及產生可以部署的應用程式檔案。SDK 裡面包含編譯器及相關建構工具。

但是當程式已經完成建構，並且我們的目標只是執行一般以 .NET Runtime 為基礎的 ASP.NET Core 應用程式時，還需要整套 SDK 嗎？通常不需要。我們只需要執行這份應用程式所必要的 Runtime、函式庫與發佈產物。

這就會讓我們發現，為了把程式建構出來而需要的環境，跟為了讓程式在 Production 實際執行而需要的環境，不一定相同。

假如我們只有一份 Dockerfile，從包含整套 SDK 的 Image 開始，在裡面完成編譯，最後直接用這份 Image 啟動應用程式，那 SDK 和其他沒有必要存在於執行環境的檔案也可能一起被保留。

還記得第一章所說的 Layer 不可變性，以及第二章所說的 Base Image 嗎？即使我們在 Dockerfile 後面將一些 SDK 檔案刪掉，底下原本的 Layer 仍然是 Image 的一部分。這就不是理想的處理方式。

那有沒有辦法在建構過程中使用 SDK，但最終 Image 從另一份較適合執行程式的環境開始，只取用建構完成的應用程式檔案？

Dockerfile 可以透過多個 FROM，將建構流程分成不同階段。每一個 FROM 都會開始一個新的建構階段，也就是 Stage。各個階段可以使用不同的 Base Image，而且可以替它們命名。

我們也可以透過 COPY 的 --from 參數，從指定階段已經準備好的檔案系統中複製需要的檔案，而不是從原本的本機 Build Context 複製。

這種在同一份 Dockerfile 裡，使用多個建構階段並在階段之間選擇性地傳遞所需產物的方式，就是 Multi-stage Build。

<!-- REQUIRED VISUAL — Multi-stage Build：Build Stage 包含 SDK、source、build dependencies、publish output；Runtime Stage 使用獨立 Runtime Base Image，只將 publish output 複製到 Runtime Stage。箭頭只連接產物，不將整組 Build Stage Layers 畫進 Runtime Stage。 -->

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

第一個 FROM，我們使用 .NET SDK Image，並透過 AS build 將這個階段命名為 build。

接下來設定工作目錄，把 MyApp.csproj 複製進去，然後執行 dotnet restore，還原專案所需的 NuGet 套件。

為什麼這邊不直接 COPY . .？因為剛才我們才討論過 Cache。在這個簡單的單一專案裡，還原套件主要需要專案檔等相關的相依設定，而不需要每一次都因為一般 C# 原始碼修改，就重新還原所有套件。

當套件還原完成之後，我們再將其餘原始碼放進去，執行 dotnet publish，產生 Release 模式的發佈檔案，並將它們放在 /out。--no-restore 則代表這個 publish 步驟不再額外執行一次 restore，因為前面已經做完了。

如果是實際公司的多專案 Solution，除了 csproj，還可能有其他被參考的專案檔、NuGet.config、Directory.Build.props、集中管理套件版本的設定等。這些只要會影響 restore，就應該在 restore 之前一併提供，而不是照抄這份只有單一專案的範例。

到這裡，我們已經有了建構結果，但現在還在第一個 Stage。

接下來第二個 FROM，我們不再使用 SDK，而是使用 ASP.NET Core Runtime Image。這是另一個獨立的建構起點，不是繼續在 SDK 那組 Layers 上增加東西。

然後透過 COPY --from=build /out .，把前一個 Stage 產生的發佈檔案複製進目前階段的 /app。

這一行的來源 /out，是第一個 Stage 的絕對路徑，不是目前專案目錄裡的 out，也不是第二個 Stage 的 /out。

後面我們選擇使用官方 Image 已經提供的非 root 使用者身分來啟動程式。這裡的 APP_UID 是官方 Image 已設定好的使用者識別值。接著宣告服務預期使用 8080。這裡沿用官方 ASP.NET Core Image 的預設 HTTP Port 設定，不是因為 EXPOSE 才讓程式監聽 8080。最後透過 ENTRYPOINT 指定要執行 dotnet MyApp.dll。

所以當我們正常執行 docker build、沒有另外指定其他輸出階段時，最終輸出的 Image 是最後這個 Stage 所形成的結果。它使用 Runtime Image 的 Layers，再加上發佈產物及相關設定，而不需要將第一個 Stage 的整套 SDK、原始碼和套件還原過程都帶進來。

第一個 Stage 的建構成果仍可能保留在 Builder 的本機 Cache 裡，所以這並不代表建構機器本身也完全不再占用這些儲存空間。我們現在最佳化的是最後交付出去的 Image。

### 4.3 Multi-stage Build — Frontend

接下來我們看前端。

假設今天是一個使用 Vite 建構的前端專案，執行 npm run build 之後會產生 HTML、CSS、JavaScript 等靜態檔案，並放在 dist 目錄。

在建構階段，我們確實需要 Node.js 和 npm，需要安裝各種前端開發套件，才能將原始碼轉換成可以部署的檔案。

可是當這些靜態檔案已經產生之後，如果我們的需求只是讓瀏覽器能夠透過 HTTP 取得這些檔案，還需要在 Server 上再啟動一套 Node.js 來建構它嗎？不需要。我們可以使用 NGINX 這類 Web Server，提供已經建構完成的檔案給瀏覽器。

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

第一個 Stage 使用 Node.js Image，先複製 package.json 和 package-lock.json，然後透過 npm ci 按照已經記錄的套件相依版本進行安裝。

這兩份檔案要相互一致，npm ci 才能正常執行；如果使用的是其他套件管理工具，則應該替換成對應的指令與相依清單。

安裝完成之後，再複製前端的原始碼，執行 npm run build。

有沒有發現，這個順序跟剛才 C# 的 Dockerfile 幾乎是一樣的思考邏輯？先提供安裝相依套件所需要的檔案，然後才加入較常修改的應用程式原始碼。

第二個 Stage 改用 NGINX Image，將第一個 Stage 的 dist 目錄內容複製到 NGINX 預設提供靜態檔案的位置。

這邊沒有另外寫 CMD 或 ENTRYPOINT，是因為 NGINX Image 本身已經提供了啟動 Web Server 的預設設定，我們可以直接沿用。前面講 Base Image 時也提過，我們沿用的除了檔案系統之外，還有 Image 的相關設定。

而 EXPOSE 80 仍然只是 Port 宣告，實際執行時如果要透過 Host 的 8080 Port 存取這個網站，就可以明確指定 -p 8080:80。

<!-- 講者備註：此例為單純靜態網站，Vite 預設輸出 dist；需要前端路由 fallback、特殊 base path 或 Runtime 注入設定時，另行提供 NGINX 設定。SSR 或需要 Node.js Server 的前端應用不能直接套用此 Runtime Stage。範例以官方 NGINX 預設啟動行為為前提，未實機驗證。 -->

所以最終的 Image 不必包含 Node.js、node_modules 或 Vite 編譯工具，因為它真正需要的只是建構完成的靜態檔案，以及提供這些檔案的 Web Server。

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
| Image 尚未解釋 Layer 時是否已依賴該術語？ | 1.1 先建立檔案與設定的區別；1.2 以連續檔案狀態引入 Layer 與 Diff。 |
| Diff 的比較基準是否具體？ | 由空檔案系統開始，明確比較前面所有 Layers 疊加後的狀態；不暗示只保存字元級差異。 |
| 不可變性如何帶到可重用性？ | 先證明既有 Layer 不受後續變動影響，再引入不同 Image 共用相同內容的情境。 |
| 第一章最後能否自然進入 FROM？ | Writable Layer 已移入不可變性段落，最後以重用既有 Python 環境的需求直接銜接 FROM。 |
| FROM scratch 範例會不會提前要求理解其他指令？ | 2.1 只展示 FROM 及白話建構步驟，附錄 A 完整 Dockerfile 在 Chapter 2 主要指令介紹完畢後使用。 |
| 如何判斷指令是否新增 Layer？ | 2.2 先以安裝套件與設定變數的具體結果導出判斷基準，再用 WORKDIR、COPY、RUN 等逐步驗證，不額外設立重複的分類章節。 |
| Build Context 是否突然出現？ | 先指出程式檔案位於外部建構機器、Docker 必須知道來源；利用既有 docker build 命令解釋 Context，才開始使用 COPY 來源語法。 |
| 指令比較是否有先備知識？ | COPY→ADD，RUN→ENV→ARG，CMD→ENTRYPOINT；比較皆出現在兩個概念已經建立之後。 |
| 設定指令分類是否誤導成階段互斥？ | 準備環境與定義 Container 行為是教學目的分組，不是聲稱設定僅在某一階段生效。 |
| 如何區分 Layer Sharing、Base Image 與 Build Cache？ | 共用既有檔案系統層 → 以現成 Image 作建構起點 → 判斷能否跳過前次已完成的建構步驟；三者不混為一談。 |
| Multi-stage Build 為何在 Cache 後面？ | 不宣稱存在必然技術依賴；先改善建構過程，再提出最終 Image 仍可能含有無用建構工具的問題，最後以兩種實務專案整合。 |

## 2. 技術反例與限制

- Layer 不等於每條 Dockerfile 指令，Image History 的每列也不一定是實際的檔案系統 Layer。WORKDIR、無檔案變動的 RUN、FROM、ARG 均不可用單一口訣粗暴分類。
- 同一 Layer 的內容可重用，不代表只要軟體版本相同就一定是同一 Layer；也不代表一定存在可使用的 Build Cache。
- 已在前層保存的檔案不會因後層刪除而消失；同一步驟內建立並清理暫存檔的效果，與跨步驟刪除不同。
- EXPOSE 不會開啟應用程式監聽或建立 Host Port Mapping；Docker 的 -P 可採用這些宣告資訊。VOLUME 在一般 Docker Container 建立時可觸發匿名 Volume 掛載，因此不能將兩者視為完全等效的被動標記。
- CMD/ENTRYPOINT 的搭配與覆寫示範限定使用 Exec Form；不概括 Shell Form 的特殊行為。Shell Form、Exec Form 仍在補充段落說明，並非罕見語法。
- ARG 不會自動成為 Runtime 環境變數，但值仍可能留在歷史、相關資料或建構產物；禁止把 ARG 當秘密資料保護機制。
- Builder 的 Cache 不等於最終 Image，且不存在適用於所有 Docker 安裝方式的固定主機路徑。快取命中亦不代表遠端套件為最新版。
- C# 與前端範例均為特定專案類型的示範，不宣稱可不修改地適用於所有公司專案。Build Stage 不出現在最終 Image 的繼承鏈中，不代表 Builder 上沒有其 Cache 或暫存成果。

## 3. 口語與素材審查

- 四章均有可直接閱讀的完整敘述與結尾，不以提綱替代口語稿。逐段文字串講審查重點為：問題是否先於答案、術語是否先於依賴、比較是否在概念建立後發生、章節是否有新的學習成果。
- 必要圖片：Layer Diff 與累積檔案系統狀態、CMD/ENTRYPOINT 行為對照、Multi-stage 產物傳遞；另標記可選示意圖與必要實驗。
- 2.1 的 FROM 範例刻意拆成概念對照與完成本章後的完整實作。2.2 的 Layer 影響判斷貫穿講解，不再安排重複的指令分類總結。
- 最後一章不另外重講各指令定義，而以 C# 和前端範例驗證知識可以跨語言應用。
- 完整口語稿涵蓋四章及實驗，可能超過 60 分鐘；不為了符合原時間估計而刪除已確認範圍。實際時間仍需試講，附錄及講者備註不列入必念文字。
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