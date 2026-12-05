# Lesson 02 — Docker Image & Build

狀態：架構提案，尚未定案；不撰寫口語稿。

## 教學目標
從已理解 Dockerfile、Image、Container 基本關係，進階到能依 Image 結構與建構機制理解並設計 Dockerfile。

## Chapter 1 — Understanding Docker Images
Image 的檔案系統內容與執行設定、Layer 的組成與不可變性、Base Image、Layer 共用。以後續刪除檔案不一定縮小 Image 為機制應用。

## Chapter 2 — How Docker Images Are Built
Build Context、建構流程、Dockerfile Instructions 對檔案系統、Image 設定與建構流程的不同作用。

## Chapter 3 — Understanding Build Cache
快取本質、重複利用條件、失效與指令順序；以實驗推導設計策略。

## Chapter 4 — Multi-stage Build
建構與執行環境的差異、Stage 與產物傳遞、最終 Image 的內容控制。

## 章節邊界
Cache 與 Multi-stage Build 並非必然的先備依賴；目前順序以單一 Stage 到多 Stage 的自然銜接為理由。最佳實務融入各章，綜合案例可作收尾。Section 編排、深度及示範待討論，尚未實測。
