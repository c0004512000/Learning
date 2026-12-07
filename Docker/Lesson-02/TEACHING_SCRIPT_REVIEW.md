# Docker Lesson 02 — Teaching Script Review

原稿：TEACHING_SCRIPT.md（保留不動）
審查進度：第一章 1.1–1.4 與第二章 2.1–2.2 已定稿；後續小節尚未審查。
每次確認小節後，保存完整修訂口語稿；未審查部分仍以原稿為基準。以下依本次對話確認的版本整理。

## 1.1 Image Composition

上一堂課我們有提到，Dockerfile 描述如何建構執行環境，而 Docker Image 則是保存建構成果的靜態產物，其中包含建構好的檔案以及預設的執行設定。

今天我們就進一步來看，這些內容在 Image 裡面究竟是如何被組織的。

從建立 Container 所需的資訊來看，我們可以將 Image 的內容分成兩個主要部分：Filesystem Layers 和 Image Configuration。

Filesystem Layers 保存的是檔案系統的內容，例如 Python Interpreter、安裝好的套件，以及我們自己撰寫的應用程式。

而 Image Configuration 保存的則是相關設定，例如預設的環境變數、工作目錄，以及 Container 啟動時預設要執行的指令。

那麼，為什麼這裡叫做 Filesystem Layers，而不是單純叫做 Filesystem 呢？

這是因為 Docker Image 的檔案系統並不是以單一完整的檔案系統來保存，而是透過一層一層的 Layer 來組成。

接下來我們就來看看，所謂的 Layer 究竟是什麼。

## 1.2 Understanding Image Layers

剛才我們提到，Image 的檔案系統是由多個 Layer 所組成的，那麼 Layer 到底是什麼？

我們可以先把 Layer 理解成一份檔案系統的變更紀錄，它記錄了哪些檔案或目錄被新增、修改或刪除。

在建構 Image 的過程中，我們可能會對檔案系統進行多次變更，而 Docker 可以透過逐步新增 Layer 的方式，將這些變更保存下來。

那麼，什麼情況下需要新增 Layer 呢？

還記得我們剛才提到，Docker Image 包含 Filesystem Layers 和 Image Configuration 嗎？

如果我們在建構過程中改變了檔案系統的內容，就需要透過 Layer 保存這些變更。但如果只是調整 Image Configuration 裡面的設定，就不需要新增 Filesystem Layer。

接下來，我們就透過一份簡單的 Dockerfile，來理解這兩者的差異。

舉例來說，我們現在看到的這份 Dockerfile 裡面有四條指令，但這並不代表在建構 Image 的過程中，就會新增四個 Filesystem Layers。

至於哪些指令會新增 Layer，哪些不會，我們會在下一章介紹 Dockerfile 時再進一步說明。

當 Docker 建立 Container 時，就會依照這些 Layer 的順序，將各層的內容組合起來，呈現出一個完整的檔案系統視圖。

因此，對 Container 裡面執行的應用程式而言，它看到的就是一般的檔案系統，而不需要知道每個檔案實際上來自哪一個 Layer。

但這樣的分層設計有一個非常重要的特性，就是已經建立的 Image Layer 不會被直接修改。

這就帶到我們下一節，Layer Immutability。

## 1.3 Layer Immutability

剛才我們提到，每個 Layer 都保存了檔案系統的變更。而 Docker Image 的 Layer 有一個重要特性，就是 Immutability，也就是不可變性。

一個 Layer 建立之後，其內容就不會被直接修改。

那如果我們想要修改或刪除前面某個 Layer 裡面的檔案呢？

Docker 會透過新的 Layer 來記錄這些變更，而不是回頭修改原本的 Layer。

舉例來說，假設我們在第一個 Layer 新增了一個 100 MB 的檔案，接著在第二個 Layer 把這個檔案刪掉。

當我們透過這個 Image 建立 Container 時，確實會看不到這個檔案，因為第二個 Layer 記錄了刪除這個檔案的資訊。

但是，第一個 Layer 裡面的那 100 MB 資料仍然存在。

所以，刪除檔案不代表 Image 的大小就會跟著縮小。

反過來說，如果我們在同一次建構操作中新增並刪除這個暫存檔案，那麼最終產生的 Layer 就不會包含這個檔案的內容。

這個特性會直接影響我們後續撰寫 Dockerfile 的方式。

不過，不可變性也帶來了一個重要的好處。既然已經建立的 Layer 不會被修改，那麼不同的 Image 就可以安全地共用相同的 Layer。

這就是下一節要介紹的 Layer Sharing。

## 1.4 Layer Sharing

因為 Layer 具有不可變性，所以不同的 Image 可以共用相同的 Layer，而不需要重複儲存。

舉例來說，假設我們有兩個不同的 Python 應用程式，但它們需要安裝的套件完全相同。

那麼，這兩個 Image 就可以共用同一個已經安裝好這些套件的 Layer，再各自加入自己的 Python 程式碼，以及設定不同的啟動指令。

也就是說，即使是兩個不同的 Image，它們仍然可以共用部分的 Layers。

這就是所謂的 Layer Sharing。

那既然已經建立好的 Layer 可以被重複使用，我們是不是也可以直接沿用別人已經準備好的 Python 執行環境，而不需要每次都從頭準備呢？

這就是我們下一章要探討的內容。

<!-- 後續課程備註：第三堂再透過實際 Image Manifest、Configuration JSON 與 Layer 封存檔介紹 OCI Image Specification、Digest 與 Registry；第一章維持已確認的講解深度。 -->


## 2.1 Build Starting Point

剛才我們有提到，既然已經建立好的 Layer 可以被重複使用，那麼今天我們要建構自己的 Python Image，是不是就不需要每次都從頭準備 Python 的執行環境呢？

答案是可以的。

我們可以透過 Dockerfile 裡面的 FROM 指令，指定一份既有的 Image，作為我們的建構起點。

而這份既有的 Image，我們就稱為 Base Image。

舉例來說，我們可以在 Dockerfile 裡面寫上 `FROM python:3.13-slim-trixie`，使用官方提供的 Python Image。

這樣一來，我們就可以直接沿用這份 Image 已經準備好的 Layers 以及相關設定，而不需要自己重新安裝 Python。

事實上，官方提供的這份 Python Image，本身也是以 Debian Image 作為建構起點，再進一步準備 Python 的執行環境。

那如果我們今天不想使用任何既有的 Image，可不可以從零開始建構呢？

也是可以的。

我們可以透過 `FROM scratch`，指定一個完全空白的建構起點。

不過，這個空白的環境裡面甚至連 Shell 都沒有，所以我們也無法直接執行一般的安裝指令，而必須自行提供應用程式執行所需要的檔案。

因此，FROM 指令的用途，就是指定我們要從什麼樣的環境開始建構自己的 Image。

那有了這個建構起點之後，接下來我們就來看看，如何透過 Dockerfile 裡面的其他指令，進一步準備自己的應用程式執行環境。

## 2.2 Preparing the Application Environment

有了 Base Image 作為建構起點，接下來我們就要透過 Dockerfile 裡面的其他指令，進一步準備自己的應用程式執行環境。還記得我們在第一章提到，並不是 Dockerfile 裡面的每一條指令都會新增 Filesystem Layer 嗎？接下來，我們就透過幾個常見的 Dockerfile 指令，來了解它們各自的用途，以及它們會對 Image 造成什麼樣的影響。

#### WORKDIR

WORKDIR 指令可以用來設定後續相關指令的工作目錄，同時也會成為 Container 啟動時的預設工作目錄。例如，我們透過 WORKDIR 將工作目錄設定為 `/app`，如果這個目錄不存在，Docker 就會自動建立。因此，WORKDIR 除了會修改 Image Configuration 之外，也有可能改變檔案系統。

#### RUN

RUN 指令讓我們可以在 Image 的建構過程中，執行當前建構環境所支援的指令。例如，我們可以透過 pip 安裝 Python 套件，或透過 mkdir 建立目錄。不過，執行指令並不代表一定會改變檔案系統。舉例來說，如果我們只是透過 echo 輸出一段文字，就不會留下任何檔案系統的變更；但如果將這段文字寫入檔案，這項變更就會透過 Layer 保存下來。

另外，每一條 RUN 指令都有獨立的執行過程，前一次指令執行時的 Shell 狀態，並不會延續到下一條 RUN。這裡我們可以回頭比較一下剛才提到的 WORKDIR 和我們平常使用的 cd 指令。假設我們透過 WORKDIR 將工作目錄設定為 `/app`，接著透過 RUN cd 切換到 `/config`。這個切換只會在當次 RUN 指令的執行過程中生效，下一條 RUN 指令仍然會以 `/app` 作為工作目錄。但如果我們是透過 WORKDIR 再次設定工作目錄，那麼後續相關指令就會以新的工作目錄為基準，這個設定也會被保存在 Image Configuration 裡面。

在實際撰寫 Dockerfile 時，由於 RUN 所執行的操作經常會改變檔案系統，因此，如果有多個彼此相關的操作，我們通常會考慮將它們合併在同一條 RUN 指令中，透過雙 AND 符號，也就是 `&&`，串接不同的指令，並透過反斜線進行分行，維持程式碼的可讀性。這樣不僅可以減少不必要的 Layer，也能避免中間過程所產生的暫存檔案，在清除之前就已經被保存到前面的 Layer 裡面。

#### Build Context

到目前為止，我們已經知道如何設定工作目錄，以及如何在建構過程中執行指令。但我們自己的應用程式檔案，目前還沒有被放進 Image 裡面。那麼，Docker 要如何取得我們本地的專案檔案呢？在介紹相關指令之前，我們需要先理解 Build Context 這個概念。

Dockerfile 定義了我們要如何建構 Image，而 Build Context 則定義了在建構過程中，Docker 可以取得哪些本地檔案。

舉例來說，假設我們有一個專案目錄，裡面包含 Dockerfile、app.py 和 requirements.txt。當我們在這個專案目錄下執行 `docker build -t my-app .`，指令最後的這個點，就代表我們將目前所在的目錄指定為 Build Context。而在沒有額外指定 Dockerfile 位置的情況下，Docker 預設會使用 Build Context 根目錄下的 Dockerfile 作為建構依據。不過，我們也可以透過 `-f` 這個參數，另外指定 Dockerfile 的位置。因此，Dockerfile 所在的位置與 Build Context 的來源範圍，其實是可以獨立指定的，兩者不一定要位於同一個目錄。

#### COPY

了解 Build Context 之後，接下來我們就可以透過 COPY 指令，將本地的專案檔案複製到 Image 裡面。COPY 指令需要指定兩個部分，分別是來源與目的地。來源路徑是以 Build Context 的根目錄為基準，而目的地則是 Image 裡面的檔案系統路徑。舉例來說，假設我們透過 WORKDIR 將工作目錄設定為 `/app`，接著執行 `COPY . .`。前面的點代表 Build Context 的根目錄，後面的點則代表 Image 目前的工作目錄，也就是 `/app`。因此，這條指令就會將 Build Context 中的檔案與目錄，除了被排除的項目之外，複製到 Image 的 `/app` 目錄底下。

不過，我們並不一定希望將 Build Context 裡面的所有檔案都複製到 Image 裡面。例如，專案中的 `.git`、`node_modules`，或者可能包含敏感資訊的 `.env` 檔案。這時候，我們可以透過放在 Build Context 根目錄下的 `.dockerignore` 檔案，指定哪些檔案或目錄應該被排除。如此一來，即使我們使用 COPY 點空白點，這些被排除的檔案也不會被複製到 Image 裡面。

#### ADD

ADD 指令和 COPY 類似，都可以將檔案複製到 Image 裡面，但 ADD 還提供了一些額外的功能。例如，當我們透過 ADD 複製本地的 tar 封存檔時，Docker 會自動將其解開，再把裡面的內容放入指定的目錄。不過，這個功能並不適用於所有壓縮格式，例如 ZIP 檔案就不會被自動解壓縮。除此之外，ADD 也支援從遠端 URL 取得檔案，但預設不會自動解開從遠端取得的 tar 封存檔。因此，如果我們只是單純要複製檔案，通常會優先使用 COPY，除非我們確實需要 ADD 所提供的額外功能。

#### ENV

ENV 指令可以用來設定環境變數。透過 ENV 所設定的環境變數，不只可以在後續的 Image 建構過程中使用，也會被保存在 Image Configuration 裡面，成為 Container 啟動時的預設環境變數。

#### ARG

ARG 指令可以讓我們在 Dockerfile 中定義建構時所使用的參數，並且可以為這些參數設定預設值。舉例來說，假設我們透過 ARG 定義某個 Python 套件的版本，將預設值設定為 2.0，並在後續的 RUN 指令中引用這個參數來安裝套件。如果我們沒有額外傳入參數，Docker 就會使用預設值，安裝 2.0 版本的套件。但如果我們希望透過 CI 建構使用 3.0 版本套件的 Image，就可以在 CI 執行 docker build 時，透過 `--build-arg` 明確傳入新的值，覆寫 Dockerfile 中原本設定的預設值。這樣我們就不需要修改 Dockerfile 本身，也能根據不同需求調整 Image 的建構內容。不過，這裡要特別注意，如果 Dockerfile 本身沒有宣告並使用對應的自訂 ARG，即使 CI 傳入了這個參數，也不會達到我們預期的建構效果。而 ARG 與 ENV 的主要差異在於，ARG 是提供給建構階段使用的參數，並不會自動成為 Container 執行時的環境變數。

ENV 與 ARG 指令本身都不需要建立新的 Filesystem Layer。

#### USER

USER 指令可以用來指定後續 RUN 指令，以及 Container 啟動時的預設執行身分。

我們可以透過 Username 或 UID 來指定。如果使用 Username，就必須確保該使用者已經存在於 Image 裡面，否則就需要事先建立。

如果沒有指定 USER，就會沿用 Base Image 原本的預設執行身分，而許多常見的 Base Image 都是以 root 作為預設使用者。

因此，在實務上，我們可以先使用 root 身分完成建構階段的環境準備，例如安裝套件、建立目錄等操作，等到環境準備完成之後，再透過 USER 指令指定非 root 的執行身分，讓 Container 在啟動時不需要以 root 身分執行應用程式。

不過，無論我們指定的是哪個使用者，都必須確保該執行身分具備後續操作及應用程式正常執行所需的權限。
