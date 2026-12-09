# 3. 期末專題段落：Intro／Related Work／Proposed Scheme（加入進階核心技術）

> DIC5 繳交項目 2：Part of your Intro / related work / proposed scheme for your final project
> 本文件的段落可直接併入 `docs/proposal/` 與 `paper/main.tex`。引用編號對應 [`references.md`](./references.md)。
> ⚠️ 本文件提出的是**候選升級（v2）**，尚未寫入 OpenSpec 規格；小組確認後，再以新的 OpenSpec change 更新 `add-hybrid-tpa-agent-core` 的規格。

---

## 3.1 Introduction（補充段落，接在 1.3 In literature 之後）

> 在技術選擇上，本專題依資料型態選擇各自最成熟的技術路線。對表格化的技術與空間特徵，樹模型至今仍普遍優於深度學習 [P4]；近期研究也發現，現成的時間序列基礎模型（TSFM）在金融報酬預測上多數不如 CatBoost 等樹模型 [P15]，相對隨機漫步的增益也小而零星 [P16]。因此本專題以 XGBoost 估計勝率，並加上機率校準與不確定性區間，使勝率門檻建立在可信的機率上 [P18], [P20]。對語言推理，本專題沿著 LLM 代理人的發展路線 [P13], [P17]，但只讓 LLM 輸出受 JSON Schema 約束的情境判斷 [P19]，從結構上排除 LLM 產生數值的可能。

## 3.2 Related Work（新增小節：2.9 Advanced Core Techniques）

**(a) 時間序列與 K 線基礎模型。** 受 LLM 啟發，Chronos 與 TimesFM 將時間序列視為語言進行大規模預訓練，支援零樣本預測 [P9], [P10]。Kronos 進一步為 K 線設計專用 tokenizer，以超過 120 億筆、來自 45 個交易所的 K 線預訓練，報告其價格預測與波動度預測優於既有 TSFM [P14]。然而獨立評估顯示，現成 TSFM 在 94 個市場的日報酬預測上普遍不如樹模型 [P15]，在個股報酬上相對隨機漫步的增益也僅零星顯著 [P16]。

**(b) 機率校準與不確定性量化。** 提升樹輸出的分數常偏離真實機率，需要以 Platt scaling 或 isotonic regression 校準 [P20]。Conformal prediction 可在不假設分布的情況下提供具覆蓋保證的區間；TCP 進一步以滾動校準與線上調整處理金融時序的非平穩性 [P18]。

**(c) 結構化輸出。** 約束解碼在生成過程中遮蔽不合 schema 的 token，使輸出符合 JSON Schema；JSONSchemaBench 以 1 萬個真實 schema 比較 6 種框架，顯示各框架在效率、支援範圍與輸出品質上差異明顯 [P19]。

**(d) 市場狀態偵測。** 自 Hamilton 的狀態轉換模型以來 [P22]，隱馬可夫模型（HMM）常用來辨識牛市、熊市等市場狀態；近期研究結合集成學習與 HMM 投票偵測狀態轉換，並用於建構交易策略 [P21]。

**小結**：這些技術各自成熟，但尚未被整合進「確定性結構 + 校準機率 + 受約束 LLM」的短線交易代理人中。

## 3.3 Proposed Scheme v2：加入進階核心技術

### 升級總覽

| 模組 | v1（DIC3／DIC4） | v2 升級 | 依據 | 對應 Core |
|---|---|---|---|---|
| 2.2 勝率引擎 | XGBoost → W | XGBoost → **isotonic 校準** → **conformal 不確定性區間** [W_lo, W_hi] | [P20], [P18] | C2 |
| 2.3 市場狀態濾網（新增，選用） | — | HMM 判斷 calm／trending／turbulent，turbulent 時停止出訊號 | [P21], [P22] | C5 |
| 2.4 K 線基礎模型對照（新增，實驗用） | — | Kronos 零樣本波動度預測，作為 ATR 緩衝的替代與實驗對照組 | [P14], [P15] | C2, C4 |
| 3.2 推理代理人 | 提示詞要求輸出 JSON | **JSON Schema 約束輸出**：schema 中沒有任何數值欄位 | [P19] | C3 |
| 4.1 決策規則 | W ≥ 0.55 且 RR ≥ 2.0 | **W_lo ≥ 0.55** 且 RR ≥ 2.0 且狀態 ≠ turbulent | — | C4 |

### (1) 校準且帶不確定性的勝率（C2）

```text
訓練集（最早）  →  XGBoost 訓練
校準集（中間）  →  Isotonic regression 校準 W；計算 conformal 分數
測試集（最晚）  →  輸出 W 與 [W_lo, W_hi]
```

- 三段資料**依時間先後切分**，延續 DIC3 的「不使用未來資料」原則。
- 決策改用**下界 W_lo**：只有在「保守估計」也達到 0.55 時才出手，降低模型過度自信造成的虧損。
- 將 conformal 方法從報酬區間改寫到分類機率，是本專題需要自行驗證的部分 [P18]。

### (2) 結構上排除 LLM 產生數值（C3）

推理代理人的輸出 schema（草案）：

```json
{
  "type": "object",
  "properties": {
    "context_label": { "enum": ["confirmed_retest", "suspected_false_breakout", "sr_flip", "unclear_structure"] },
    "reasoning":     { "type": "string", "maxLength": 800 },
    "cited_rules":   { "type": "array", "items": { "type": "string", "pattern": "^KB-[0-9]{3}$" }, "minItems": 1 }
  },
  "required": ["context_label", "reasoning", "cited_rules"],
  "additionalProperties": false
}
```

Schema 中**沒有任何價格或機率欄位**，LLM 即使「想」輸出停損價也無處可放。這把 DIC3 規格中「LLM 不得產生數值」的要求，從事後檢查升級為**事前結構保證**。

### (3) 市場狀態濾網（C5，選用）

- 以報酬與已實現波動度訓練 3 狀態 HMM，只使用過去資料逐日更新。
- 狀態為 turbulent 時，報告狀態直接設為 WAIT，原因註明「市場狀態異常」。
- 這補上原 Proposal Q3-10（黑天鵝下 ML 失準）目前缺少的處理方式。

### (4) Kronos 對照實驗

- **不取代 XGBoost**：[P15], [P16] 顯示 TSFM 在金融報酬上不穩定。
- 用法一：以 Kronos 預測的波動度取代 ATR 計算停損緩衝，比較兩者的 MDD。
- 用法二：在消融實驗中加入「Kronos 方向預測」作為對照組。

### Algorithm 1 的修改（相對於 DIC4 論文）

```text
 7: x ← ExtractFeatures(D, z); s ← XGBoost(x)
 7a: W ← IsotonicCalibrate(s); [W_lo, W_hi] ← ConformalInterval(s)        ← 新增
 7b: g ← RegimeHMM(D)                                                     ← 新增（選用）
 9: c ← LLMReason({p, Z, W, K}) under JSON Schema                         ← 修改
15: if W_lo ≥ 0.55 and RR ≥ 2.0 and g ≠ turbulent then                    ← 修改
```

### 需要小組決定的事

1. v2 的四項升級要全部做，還是只做 ✅ 採用的三項（校準、conformal、JSON Schema）？
2. 確定後，是否開新的 OpenSpec change（建議名稱 `add-advanced-core-techniques`）更新規格與論文？
