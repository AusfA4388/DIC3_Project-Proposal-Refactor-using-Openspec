# DIC5：Proposed Scheme with Advanced Core Techniques

> 物聯網數據分析與應用 · 個人作業 · 侯佳旻（7114056115）
> 繳交期限：2026-12-12

![DIC5 資訊圖表](./infographic.png)

## 作業對照

| 作業要求 | 完成內容 | 位置 |
|---|---|---|
| 1. Identify which success path for AI techniques | 樹模型、序列模型、語言模型三條成功路徑；本專題定位與 2026 → 2028 發展方向 | [01-success-path.md](./01-success-path.md) |
| 2. Find potential techniques + article summary table | 依核心能力的弱點篩選技術；8 篇文獻的 Article Summary Table，附「採用／對照／選用」判斷 | [02-potential-techniques.md](./02-potential-techniques.md) |
| 繳交 2：Intro／Related Work／Proposed Scheme（含文獻表與資訊圖表） | Introduction 補充段、Related Work 新小節、Proposed Scheme v2（模組升級、JSON Schema、決策規則、演算法修改） | [03-paper-sections.md](./03-paper-sections.md)、[infographic.png](./infographic.png) |
| 白板：MIT 網課互動 | MIT 6.S191 與本專題的對應講次，以及每講後與 AI 互動的教案題目 | [04-mit-course.md](./04-mit-course.md) |
| 繳交 1：對話 | 本次與 Claude 的完整對話（另行繳交連結） | — |
| 參考文獻 | 新增 22 筆；2024–2026 年條目已查核 | [references.md](./references.md) |

## 重點結論

1. **技術選擇有文獻支持**：勝率用樹模型（XGBoost），因為時間序列基礎模型在金融報酬預測上普遍不如樹模型；推理用受約束的 LLM；決策用確定性風控。
2. **三項採用**：機率校準、Conformal 不確定性區間、JSON Schema 約束輸出。
3. **一項對照**：Kronos（K 線基礎模型）。**一項選用**：HMM 市場狀態濾網。
4. **待小組決定**：v2 升級範圍確定後，以新的 OpenSpec change 更新系統規格與 DIC4 論文。

## 資訊圖表原始檔

`infographic.html` 為圖表原始檔（A4 橫式），以瀏覽器開啟即可修改；`infographic.png` 為 2 倍解析度輸出。
