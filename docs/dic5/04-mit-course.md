# 4. MIT 網課互動學習（配合 AI 教案）

> 白板第 4 項：MIT 網課（配合 ChatGPT 教案）互動。老師未指定課程，這裡選 **MIT 6.S191 Introduction to Deep Learning**。
> 課程網站：<http://introtodeeplearning.com>（投影片、影片、Colab 實作皆免費公開）

## 為什麼選 6.S191

- 課程從神經網路基礎一路講到序列模型、Transformer 與 LLM，剛好覆蓋本專題的**路線 B、路線 C**（見 [`01-success-path.md`](./01-success-path.md)）
- 每講約 1 小時，有 Colab 實作，最後一個 lab 是微調 LLM
- 每年更新內容；目前網站上是 2027 年 1 月的版本，舊版本有封存

## 課程與本專題的對應

| 講次 | 主題 | 對應本專題 | 建議 |
|---|---|---|---|
| 1 | Intro to Deep Learning | 成功路徑的起點：感知器、反向傳播 | 必看 |
| 2 | Deep Sequence Modeling | 路線 B：RNN → LSTM → Attention → Transformer | **必看**，對應 K 線序列與 Kronos |
| 3 | Deep Computer Vision | CNN；對照「讀 K 線圖」的多模態方法 | 選看 |
| 4 | Deep Generative Modeling | 生成模型；Kronos 也能生成合成 K 線 | 選看 |
| 5 | Deep Reinforcement Learning | 交易常見的另一條路線，本專題未採用 | 選看，可作為「為什麼不用 RL」的討論 |
| 6 | New Frontiers | LLM、代理人與目前的限制 | **必看**，對應路線 C |
| Lab 3 | Fine-Tune an LLM | LLM 的訓練與輸出控制 | 有時間再做 |

## 與 AI 互動的教案（看完每講後用）

把下列問題丟給 ChatGPT 或 Claude，並**先自己回答一次**，再比對 AI 的說法。這樣的對話紀錄就可以當作作業的「對話」繳交。

**第 2 講之後（序列模型）**
1. LSTM 的閘門解決了 RNN 的什麼問題？這個問題在 K 線這種低訊噪比的資料上會更嚴重還是更輕微？
2. Transformer 為什麼能取代 RNN？但為什麼 2025 年的研究發現，時間序列基礎模型在股票報酬預測上常輸給 XGBoost？
3. 如果要把 K 線「變成 token」，你會怎麼切？Kronos 的做法和你的想法有什麼不同？

**第 6 講之後（LLM 與代理人）**
1. LLM 的「幻覺」在交易情境中會造成什麼具體後果？本專題的 JSON Schema 約束能防止哪些、防不了哪些？
2. 為什麼 LLM 回測會有前視偏誤（記得歷史行情）？如果你是審查者，會要求作者做什麼實驗來排除？
3. ReAct 的「推理 + 行動」跟本專題的推理代理人有什麼差別？本專題的 LLM 有「行動」嗎？

**總結題**
1. 用一句話說明：本專題為什麼用 XGBoost 算勝率，而不是用 Transformer？
2. 畫出你心中的 AI 成功路徑，標出 2028 年你認為這個專題應該升級成什麼樣子。
