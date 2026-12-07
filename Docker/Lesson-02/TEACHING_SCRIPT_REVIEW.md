# Docker Lesson 02 — Teaching Script Review

原稿：TEACHING_SCRIPT.md（保留不動）
審查進度：第一章 1.1–1.4 與 2.1 已定稿；下一節 2.2 Preparing the Application Environment。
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
