# 2. 潛在技術與 Article Summary Table

> DIC5 第 2 項：Find potential techniques for you to use and article summary table
> 引用編號對應 [`references.md`](./references.md)。

## 2.1 篩選方式

從本專題的五個核心能力（C1–C5）出發，問「哪個環節最弱、有沒有更進階的技術可以補強」：

| 核心能力 | 目前做法 | 弱點 | 候選技術 |
|---|---|---|---|
| C2 機率估計 | XGBoost 輸出 W | 提升樹的機率常未經校準；W 是單一點估計，沒有不確定性 | 機率校準、Conformal prediction |
| C2 機率估計 | 只用手工特徵 | 沒有利用 K 線序列本身的資訊 | K 線基礎模型（Kronos）、TSFM |
| C3 LLM 解耦 | 用提示詞要求輸出 JSON | LLM 可能輸出格式錯誤或多出欄位 | JSON Schema 約束解碼 |
| C5 安全降級 | 只看資料延遲與中斷 | 市場狀態突變時（黑天鵝，Q3-10）模型會失準 | 市場狀態偵測（HMM） |
| C2 標籤 | Barrier 標籤 | 已有方向，需要更完整的框架 | Meta-labeling |

## 2.2 Article Summary Table（潛在技術）

| Ref. | Year | Problem | AI Method | Domain Knowledge | Dataset | Findings | Limitation | 判斷 |
|---|---|---|---|---|---|---|---|---|
| [P14] Shi et al.（Kronos） | 2025 | 通用 TSFM 用在 K 線上常輸給無預訓練模型，且忽略波動度預測等任務 | K 線專用 tokenizer + 自回歸預訓練的基礎模型 | K 線（OHLCV）、波動度 | 45 個交易所、逾 120 億筆 K 線 | 價格預測 RankIC 比最佳 TSFM 高 93%；波動度 MAE 低 9% | 結果多為作者自評；摘要未列基準資料集 | 🔍 **對照組**＋波動度特徵候選 |
| [P15] Rahimikia et al. | 2025 | TSFM 在金融報酬預測上是否有效 | Chronos、TimesFM 的零樣本、微調、從頭預訓練 | 跨國個股報酬 | 94 個國家與地區日報酬，1990–2023 | 現成 TSFM 普遍表現差，微調也無法追上；以金融資料預訓練在長窗口有幫助，但多數仍輸給 CatBoost | 未計交易成本（40 bps 下淨 Sharpe 為負）；單變量 | ✅ **支持保留 XGBoost** |
| [P16] Noguer i Alonso & Franklin | 2026 | 預訓練 TSFM 能否預測個股報酬 | TimesFM-2.5、Moirai-2.0、Chronos-2 等 vs. PatchTST 等 | 個股報酬 | 5 檔美股日資料，2014–2026 | 預訓練模型贏 10 項中的 8 項，但相對隨機漫步的增益小而零星，顯著者僅 2 項 | 測試期約 200 天；未評估交易績效與校準 | ✅ **支持保留 XGBoost** |
| [P20] Niculescu-Mizil & Caruana | 2005 | 分類器輸出的機率是否可信 | Platt scaling、Isotonic regression | — | 8 個二元分類問題 | 提升樹的機率會系統性偏移，校準後可得到最好的機率估計之一 | 經典研究，未涵蓋金融時序與分布漂移 | ✅ **採用**（W 校準） |
| [P18] Aich et al.（TCP） | 2025 | 非平穩金融時序下，如何得到校準過的預測區間 | 分位數預測 + 滾動 split-conformal 校準；線上 Robbins–Monro 調整 | VaR、風險管理 | 多種金融資產，對照 GARCH、歷史模擬、分位數迴歸 | 在分布漂移下仍維持校準的覆蓋率，能在 2020 年 3 月崩盤時自動調整 | 針對報酬區間，用在分類機率需要改寫 | ✅ **採用**（W 不確定性） |
| [P19] Geng et al.（JSONSchemaBench） | 2025 | 約束解碼在真實 JSON schema 上的實際效果 | Constrained decoding；比較 Guidance、Outlines、XGrammar、OpenAI、Gemini 等 6 種框架 | — | 1 萬個真實 JSON schema | 從效率、支援範圍、輸出品質三方面評估，各框架差異明顯 | 非金融領域；未評估推理品質 | ✅ **採用**（C3 落實） |
| [P21] Gupta et al. | 2025 | 偵測市場狀態轉換並用於交易 | Bagging / Boosting 集成 + HMM 投票 | 牛市、熊市、盤整；總經與技術指標 | 總經與技術指標（資料細節見原文） | 偵測到的市場狀態可用來建構可行的交易策略 | 主要目標不是獲利最大化 | 🔧 **選用**（降級條件） |
| [6] López de Prado | 2018 | 如何定義交易標籤、過濾既有訊號 | Triple-barrier 標籤、Meta-labeling | 停利、停損、持有期限 | — | 讓 ML 專注判斷「要不要執行」既有訊號 | 專書，非實證研究 | ✅ **採用**（已在 D5） |

**判斷說明**：✅ 採用＝納入 Proposed Scheme；🔍 對照組＝實驗中作為比較對象；🔧 選用＝時間允許再做。

## 2.3 歸納：Existing → Limitations → Gap → Our Use

- **Existing**：K 線基礎模型與 TSFM 快速發展 [P9], [P10], [P14]；機率校準與 conformal prediction 提供可信的不確定性 [P18], [P20]；約束解碼讓 LLM 的結構化輸出更可靠 [P19]。
- **Limitations**：TSFM 在金融報酬上的增益小且不穩定，常輸給樹模型 [P15], [P16]；conformal 方法多針對報酬區間，而不是交易勝率 [P18]。
- **Gap**：短線交易代理人很少同時處理「勝率是否可信」與「LLM 輸出是否受約束」這兩件事。
- **Our Use**：保留 XGBoost 作為勝率主模型，加上**校準與不確定性區間**；以 **JSON Schema 約束**落實 LLM 不碰數字；**Kronos** 作為對照組；**市場狀態偵測**作為選用的安全降級條件。
