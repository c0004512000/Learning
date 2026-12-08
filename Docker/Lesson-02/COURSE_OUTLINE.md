# Lesson 02 — Docker Image & Build

狀態：四章架構已確認，口語稿已產出草稿；實驗尚待實測

## 教學目標
從已理解 Dockerfile、Image、Container 基本關係，進階到能依 Image 結構與建構機制理解並設計 Dockerfile。以一般 Developer 為受眾，不重複 Lesson 01 的基本定義與 CLI 教學。

## Chapter 1 — Understanding Docker Images

### 1.1 Image Composition
承接 Lesson 01 Section 3.3，區分檔案系統內容與 Image Configuration（環境變數、工作目錄、預設啟動指令等設定），提出檔案系統內容如何組織與儲存的問題，不提前使用尚未定義的 Layer。

### 1.2 Understanding Image Layers
從空檔案系統開始，以新增、修改、刪除檔案建立不同狀態，再引入 Layer。每個 Layer 記錄相對於前面所有 Layer 疊加後的檔案系統狀態之差異，而非完整檔案系統。

**Required Visual — Layer Diff & Filesystem Stacking**
- 正式教材必須加入圖片，口語稿保留素材標記供 Oral-to-Docs 使用
- 並排呈現各 Layer 實際記錄的 Diff 與依序疊加後的完整檔案系統狀態
- 從空檔案系統示範新增、修改、刪除

### 1.3 Layer Immutability
後續變更由新的 Layer 記錄，不回頭修改既有 Layer；刪除檔案不會移除下層既有資料，因此不一定能縮小 Image。
簡短補充 Writable Layer：Container 如何在不修改原有 Image Layer 的前提下維持獨立的根檔案系統變更，不深入 OverlayFS 或 Copy-on-Write 實作。

### 1.4 Layer Sharing
由不可變性引出不同 Image 可以共用相同 Layer、避免重複儲存的能力。以共用 Layer 的圖例說明價值，不提前引入 Base Image 或 Build Cache 的機制。
銜接：既然既有 Layers 可以共用，建構自己的應用程式 Image 時是否需要從頭準備所有內容？

## Chapter 2 — How Docker Images Are Built

### 2.1 Build Starting Point
正式引入 Base Image 與 FROM：Base Image 是既有的 Image，包含可沿用的 Layers 與相關設定，並非特殊種類；FROM scratch 可從空檔案系統開始，但不自帶 Shell 或 Runtime。
必要對照範例：使用 FROM python:3.13，對照自行準備等效 Python 執行環境後加入相同應用程式內容的 Dockerfile。不得將省略既有 Base Image 說成省略 FROM，也不得宣稱兩種方式必然產生相同 Layer、Metadata 或 Digest。範例尚待實測。

### 2.2 Preparing the Application Environment
先承接 1.1 與 1.2，透過安裝套件（檔案變化）與設定環境變數（設定變化）的具體操作，建立判斷基準：Filesystem Layer 表達檔案系統差異，Image Configuration 保存設定，另有指令控制建構過程而不直接留下檔案內容。同一指令可能影響多個面向；建構歷史與 Filesystem Layers 並非一對一。此時不提前列出尚未解釋的指令。

依序介紹：
- WORKDIR：工作目錄；不存在時建立目錄，可能同時影響檔案系統與設定
- Build Context（在 COPY 前正式定義，見下方）
- COPY、ADD：來源與目的地、用途及差異，預設優先使用 COPY，按實際需求選擇 ADD
- RUN：執行建構操作，依實際檔案系統變化解釋 Layer
- ENV、ARG：作用範圍、建構參數與 Container 環境變數的差異；ARG 不直接成為 Runtime 環境變數，亦不應用於傳遞秘密
- USER：指定後續相關建構操作與 Container 的預設執行身分

**Build Context — 必要教學順序**
先提出建構時如何取得專案檔案的問題，再區分兩個獨立設定：
- Dockerfile：定義如何建構 Image 的指令清單
- Build Context：建構 Image 時提供給負責建構的元件（Builder）使用的檔案來源範圍

以本地目錄為限，透過三個情境建立理解，所有指令均在 my-project/ 執行：
1. Dockerfile 位於專案根目錄：`docker build -t my-app .`，最後的點指定目前目錄為 Context，預設使用 Context 根目錄的 Dockerfile
2. Dockerfile 移至 docker/：`docker build -t my-app -f docker/Dockerfile .`，-f 指定 Dockerfile，最後的點仍指定專案根目錄為 Context；`COPY app.py /app/` 仍可取得根目錄的 app.py
3. 縮小 Context：`docker build -t my-app -f docker/Dockerfile ./docker`，Context 僅為 docker/；根目錄的 app.py 不在範圍內，因此相同 COPY 失敗

每個情境以目錄樹標示 Dockerfile 位置與 Context 範圍。明確說明一般 COPY / ADD 的本地來源路徑以 Context 根目錄為基準，而非 Dockerfile 所在目錄；簡短介紹 .dockerignore 如何排除檔案。遠端 Git、URL、Named Context 延後，COPY --from 留至 Chapter 4。

個別指令介紹時依實際行為應用前述判斷基準，不另設重複的 Layer 統整小節。分類以教學目的為主，不宣稱環境準備指令只在 Build 階段生效。

### 2.3 Defining Container Behavior
介紹 CMD、ENTRYPOINT、EXPOSE、VOLUME、HEALTHCHECK。
重點為 CMD 與 ENTRYPOINT 的用途、搭配與覆寫。EXPOSE、VOLUME、HEALTHCHECK 按一般指令介紹深度簡短說明即可，不額外強調 Port Mapping 或 Volume 機制；保持技術正確，不將 EXPOSE 說成發布 Port，也不將 VOLUME 說成完全無作用的宣告。

**正式教材補充資料（非口語教學）**：LABEL、SHELL、ONBUILD、STOPSIGNAL、已棄用的 MAINTAINER，移至正式教材附錄供自行查閱。Shell Form / Exec Form 已於 2.3 簡介。

銜接：既然 Image 可由一系列建構步驟形成，若只修改程式碼，前面未改變的建構步驟是否需要重新執行？

## Chapter 3 — Understanding Build Cache

### 3.1 What Is Build Cache?
解釋重用先前建構結果以避免重複執行，說明指令、前置建構環境與相關輸入對快取重用的影響，以及 COPY、ADD 的來源檔案檢查、Cache Hit、Cache Miss 與後續步驟失效的關係。

### 3.2 Optimizing Dockerfile
在維持建構步驟依賴關係的前提下，將變動頻率低且耗時的操作前移，變動頻率高的操作後移。沿用 Lesson 01 的 Python Dockerfile（python:3.12-slim），對照先 COPY . . 再安裝 Dependencies，以及先 COPY requirements.txt、安裝 Dependencies 再 COPY app.py 的寫法；只修改 app.py，觀察 Cache 命中差異。實驗尚待實測。
銜接：建構效率改善不代表最終 Image 的內容已最佳化，進一步探討如何避免將不必要的建構工具放進執行環境。

## Chapter 4 — Multi-stage Build & Image Optimization

### 4.1 Build Environment vs. Runtime Environment
以 C# 說明建構所需 SDK 與執行所需 Runtime、發佈產物的差異，解釋不必要的 SDK 如何增加 Image Size，以及 Layer Immutability 為什麼使後續移除 SDK 無法縮小 Image；以如何分離建構與執行環境的問題收尾。

### 4.2 Multi-stage Build — C# / ASP.NET Core
引入 Multi-stage Build、Stage、多個 FROM、命名 Stage 與 COPY --from 的產物傳遞，解釋最終 Image 不必繼承前一個獨立 Stage 的所有 Layers。
以單一 ASP.NET Core 專案為例：SDK Stage 先複製專案依賴描述、restore，再複製原始碼並 publish；ASP.NET Runtime Stage 只取得發佈產物並設定 ENTRYPOINT。說明 Cache 與 Image 內容最佳化的應用，範例尚待實測。

### 4.3 Multi-stage Build — Frontend
以 Vite 靜態前端為例：Node.js Stage 先複製依賴清單與 lockfile、npm ci，再複製原始碼並 build；NGINX Stage 只取得 dist 靜態產物。說明此案例不需要 Node.js Runtime，但不推廣至所有前端架構（例如 SSR）。範例尚待實測。

### 4.4 Key Takeaways — Dockerfile Optimization

- **Base Image**：重用既有的執行環境，避免重複建構
- **Build Context**：透過 `COPY` 與 `.dockerignore` 控制建構時所使用的檔案
- **Build Cache**：合理安排 Dockerfile 指令的順序，提高 Cache 的重用率
- **Multi-stage Build**：分離建構環境與執行環境，減少不必要的 Image Size
- **Runtime Permissions**：設定適當的應用程式執行權限
- **Dockerfile Design**：不刻意追求最少的指令或 Layer 數量，而是思考每個建構步驟需要什麼、會留下什麼，以及最終 Image 應該包含哪些內容

## 章節邊界與審查原則
Chapter 1 專注 Image 結構；Chapter 2 解釋建構行為；Chapter 3 最佳化建構效率；Chapter 4 最佳化建構產物並綜合應用。
Cache 與 Multi-stage Build 並非必然的先備依賴，順序基於單一 Stage 到多 Stage、建構效率到產物內容的教學進展。
Digest、Registry、Tag 與深入 Builder / BuildKit 架構延後。遵循 Sharing Materials Design Principles，先定義術語再使用，避免重複 Lesson 01，透過口語串講與反例審查知識依賴；實驗預期與實測結果須明確區分。
