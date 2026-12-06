# Lesson 02 — Docker Image & Build

狀態：Chapter 1 架構已討論確認，Chapter 2–4 尚待細化；暫不撰寫口語稿

## 教學目標
從已理解 Dockerfile、Image、Container 基本關係，進階到能依 Image 結構與建構機制理解並設計 Dockerfile

## Chapter 1 — Understanding Docker Images

### 1.1. What Is a Docker Image?
承接 Lesson 01 正式教材 Section 3.3 的定義：一份唯讀、可以重複使用的執行環境樣板，包含應用程式需要的各種依賴與預設啟動指令等設定

區分檔案系統內容與執行設定，提出檔案系統內容如何組織與儲存的問題，此時不提前使用尚未定義的 Layer 概念

### 1.2. Understanding Image Layers
從空的檔案系統開始，以新增、修改、刪除檔案建立不同的檔案系統狀態，再引入 Layer

每個 Layer 記錄相對於前面所有 Layer 疊加後的檔案系統狀態之差異，而非完整檔案系統

**Required Visual — Layer Diff & Filesystem Stacking**
- 必須在正式教材加入圖片，並於後續口語稿對應段落保留必要素材標記，供 Oral-to-Docs 使用
- 並排呈現各 Layer 實際記錄的 Diff 與依序疊加後的完整檔案系統狀態
- 以空檔案系統為起點，示範新增、修改、刪除檔案，讓學員直觀理解差異與累積狀態的關係

接續說明 Layer 的不可變性：後續變更由新的 Layer 記錄，不回頭修改既有 Layer；刪除檔案不會移除下層既有資料，因此不一定能縮小 Image

### 1.3. Layer Sharing
由不可變性引出不同 Image 可以共用相同 Layer、避免重複儲存的能力

此處以不同 Image 共用既有 Layer 的例子說明價值，不提前引入 Base Image 或 Build Cache 的機制

### 1.4. Image and Container Filesystem
簡短引入 Writable Layer，說明 Container 如何在不修改原有 Image Layer 的前提下維持獨立的根檔案系統變更

暫保留獨立 Section，後續依實際教學深度決定是否合併；不深入 OverlayFS 或 Copy-on-Write 實作

## Chapter 2 — How Docker Images Are Built
從已理解的 Image 結構出發，探討如何建構 Image

正式引入 Base Image 與 FROM：Base Image 是既有的 Image，包含可沿用的 Layers 與相關設定，並非特殊種類；使用既有 Image 並非必要，也可透過 FROM scratch 從空檔案系統開始

必要對照範例：使用 FROM python:3.13 並加入應用程式依賴與設定，對照自行準備等效 Python 執行環境後加入相同應用程式內容的 Dockerfile；說明 Base Image 重用既有建構成果的本質。不得將省略既有 Base Image 說成省略 FROM，也不得宣稱兩種方式必然產生相同 Layer、Metadata 或 Digest。具體範例尚待設計與實測

其餘範圍：Build Context、建構流程、Dockerfile Instructions 對檔案系統、Image 設定與建構流程的不同作用；ADD/COPY、ENTRYPOINT/CMD 的比較待細化

## Chapter 3 — Understanding Build Cache
快取本質、儲存位置、重複利用條件、失效與指令順序；以實驗推導設計策略

承接 Chapter 1 的 Layer 特性及 Chapter 2 的建構過程，明確區分 Layer Sharing（重用檔案系統層）與 Build Cache（重用建構結果）

## Chapter 4 — Multi-stage Build
建構與執行環境的差異、Stage 與產物傳遞、最終 Image 的內容控制

## 章節邊界
Chapter 1 專注 Image 結構及 Layer 機制；Base Image 完整移至 Chapter 2，透過 FROM 與實例延伸 Layer 可重用性的應用

Cache 與 Multi-stage Build 並非必然的先備依賴；目前順序以單一 Stage 到多 Stage 的自然銜接為理由

最佳實務融入各章，綜合案例可作收尾。Chapter 2–4 的 Section 編排、深度及示範待討論，尚未實測
