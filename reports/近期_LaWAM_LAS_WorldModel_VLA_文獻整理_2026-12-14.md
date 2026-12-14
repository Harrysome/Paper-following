# 近期 LaWAM、LAS、World Model 與 VLA 文獻整理

**整理日期：2026-12-14（Asia/Taipei）**  
**近半年範圍：2026-06-14 至 2026-12-14。** 增量起點為上次排程執行時間 2026-12-07 01:55:39 UTC；本次檢索於 2026-12-14 上午進行，並非涵蓋當日尚未公開的資料。LAS 沿用潛在動作空間（latent action space）的意思。

已先讀取 automation memory 去重。本次收錄 **6 篇增量研究、4 篇半年內補收研究、1 則補收官方新聞**。增量研究包含 5 篇未確認正式錄用的預印本，以及 1 篇作者標示 AAAI-27 錄用的論文；補收研究包含 3 篇預印本及 1 篇 RA-L 已錄用期刊論文。補收不代表本週發布或本週錄用。數據均為作者或公司自報，未在本機重現。

## 本次優先閱讀

- **LaWAM 延伸：DexLaWAM。** 將未來物件與雙手幾何關係蒸餾到緊湊 token，直接對應雙臂靈巧手與 latent world model 的交集。
- **推論效率：PAD-WAM 與 Diagnose Before You Distill。** 前者學習何時啟動未來預測，後者先修正降步數造成的條件與數值失配。兩者提供不同層次的效率改進。
- **長時記憶：HERM-VLA、RoboMemo、RAEM。** 分別處理工作狀態與歷史證據並存、記憶更新時機，以及哪些影格值得儲存。
- **逆物流：瑞士 MS Direct 服飾退貨線。** 官方已宣告首批雙臂站點處理真實退貨；25 站是整體擴展計畫，當前啟用數與生產 KPI 尚不清楚。

## 一、上次執行後的新研究

### 1. PAD-WAM: Predict As Needed in World Action Model

- **來源與狀態：**[arXiv:2612.14844v1](https://arxiv.org/abs/2612.14844v1)，2026-12-09；預印本，未確認正式錄用。[論文全文](https://arxiv.org/html/2612.14844v1)。
- **中文摘要：**每個動作區塊都預測未來，不一定改善控制；錯誤預測反而可能誤導機器人。PAD 在執行前選擇預測分支或直接控制分支，讓預測資源隨當前情境分配。
- **技術重點：**輕量 gate 在未來或動作去噪之前路由；預測分支固定，直接分支以視覺與動作 LoRA adapters 適應。混合軌跡回報共同訓練 gate 與 adapters，並由預測分支提供線上動作蒸餾。LIBERO-Plus 成功率 73.7%，基線 68.4%；58.9% 的執行區塊使用預測，推論加速 1.35 倍。兩項實體長時精密操作平均 46.7%，較比較基線高 32.3 個百分點。
- **閱讀限制與應用：**適合檢驗拆袋、檢查、分類等階段是否需要不同預測預算；這是研究建議，尚非物流部署證據。
- **技術標籤：**`WAM` `動態路由` `action head` `LoRA` `長時序` `推論效率`

### 2. Diagnose Before You Distill: Few-Step World-Action Models Without Training

- **來源與狀態：**[arXiv:2612.17052v1](https://arxiv.org/abs/2612.17052v1)，2026-12-10；預印本，未確認正式錄用。
- **中文摘要：**減少去噪步數後的性能損失，部分來自推論配置失配。作者先診斷錯誤，再以無額外訓練的修正恢復成功率。
- **技術重點：**分析 video-to-action conditioning mismatch、單步 classifier-free guidance 過強，以及純噪聲端點的速度失準。RoboTwin 2.0 上四種 WAM 的雙步配置平均任務成功率損失至多 2.9 個百分點；部分修正可恢復至多 96% 的原先損失。修正後 LingBot-VA 在隨機場景達 88.6%，相對其釋出配置加速 10.3 倍。
- **閱讀限制與應用：**「恢復 96%」指損失恢復比例，並非任務成功率。採用既有 action decoder 時，可先查驗條件路徑與去噪設定；實際硬體收益仍須量測。
- **技術標籤：**`WAM` `action decoder` `少步去噪` `雙臂基準` `推論校正`

### 3. HERM-VLA: Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation

- **來源與狀態：**[arXiv:2612.14495v1](https://arxiv.org/abs/2612.14495v1)，2026-12-09；預印本，未確認正式錄用。
- **中文摘要：**用小型循環工作狀態維持任務連續性，同時保留細緻的歷史視覺證據，在後續決策需要時再檢索。
- **技術重點：**Recurrent Working Memory 每次決策更新潛在狀態；Episodic Evidence Memory 儲存骨幹產生的歷史相機表徵。多層 hybrid memory attention 讓每個查詢讀取固定數量的相關歷史視圖。作者報告 RMBench 平均成功率較最強先前方法高 15.8 個百分點。
- **閱讀限制與應用：**固定檢索數可限制 token 層級注意力成本，不表示歷史儲存量或整體檢索成本都固定。適合研究「已檢查哪一面、先前看到什麼瑕疵」等延遲依賴。
- **技術標籤：**`VLA` `長時記憶` `latent state` `視覺表徵` `episodic retrieval`

### 4. RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies

- **來源與狀態：**[arXiv:2612.14388v1](https://arxiv.org/abs/2612.14388v1)，2026-12-09；預印本，未確認正式錄用。
- **中文摘要：**記憶應在任務狀態確實改變時更新。RoboMemo 將更新時機、視覺證據定位和下一步策略條件連在一起。
- **技術重點：**Status Head 讀取當前與前一個 action chunk，預期何時會出現狀態變化證據；控制器定位證據視窗，固定的多模態 writer 再增刪或修訂語意記憶。記憶與視覺證據共同產生短期子目標及關鍵影格。16 項 RoboMME 平均 60.13%（最強基線 56.83%），四項實體任務 42.5%（基線 35.0%）。
- **閱讀限制與應用：**Status Head 是記憶更新時機模組，不能等同於輸出馬達命令的 action head。退貨檢查可借鏡其「狀態宣告必須有證據」的設計。
- **技術標籤：**`VLA` `語意記憶` `Status Head` `action chunk` `證據視窗` `長時序`

### 5. Feasibility Over Force: A Friction-Cone Wrench Representation for Tactile Dexterous Manipulation

- **來源與狀態：**[arXiv:2612.10615v1](https://arxiv.org/abs/2612.10615v1)，2026-12-07 **08:42:27 UTC**，晚於上次排程起點；預印本，未確認正式錄用。
- **中文摘要：**觸覺控制不一定需要精確重建瞬間接觸力。本文改以接觸配置能否支援任務方向上的力與力矩，描述靈巧操作的可行性。
- **技術重點：**由接觸幾何與摩擦係數建立 Coulomb 摩擦錐，映射到物件座標下的 6D Grasp Wrench Space；在線性規劃中求任務方向的最大可行 wrench，作為 RL 學習訊號。相同早期訓練預算的初步配對評估中，完整十路點完成率增加 10.42 個百分點，掉落率下降 8.33 個百分點。
- **閱讀限制與應用：**作者明確稱為初步結果；sim-to-real 穩健性仍屬待驗證主張。它提供接觸表徵，並非完整 VLA 或 WAM。
- **技術標籤：**`靈巧手` `觸覺` `摩擦錐` `6D wrench` `RL` `接觸可行性`

## 二、新增已錄用論文與正式期刊補收

### 6. RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation

- **來源與狀態：**[arXiv:2612.12668v1](https://arxiv.org/abs/2612.12668v1)，2026-12-08 新提交。作者在 arXiv Comments 標示 **Accepted at AAAI-27**；目前閱讀版本是含附錄的 arXiv 延伸稿，本次未獨立核對會議正式論文集及錄用日期。
- **中文摘要：**把「這張影格將來是否有用」納入記憶管理。RAEM 保存原始關鍵影格作證據，以語意索引找回相關內容，並用後續成功片段回頭訓練儲存與釋放決策。
- **技術重點：**策略標籤及固定文字、視覺表徵組成語意索引；容量限制控制記憶庫大小。RL hindsight reward 在影格被成功片段使用後回溯給予寫入信用，另以儲存成本鼓勵選擇性保留。RoboMemArena 任務成功率 50.0%（基線 38.5%）；RoboMME 在 SimpleSG 下 41.63%、GroundedSG 下 60.00%。
- **閱讀限制與應用：**兩種子目標設定不能混為同一成績。可將其作為 HERM-VLA、RoboMemo 的記憶選取比較對象；跨論文比較仍需統一策略骨幹、子目標品質與基準版本。
- **技術標籤：**`AAAI-27 已錄用（作者標示）` `VLA` `episodic memory` `RL` `hindsight credit` `語意檢索`

### 7. Vision-Language Grounded Task-Context-Aware Imitation Learning for Robotic Disassembly（半年內補收）

- **來源與狀態：**[arXiv:2609.17714](https://arxiv.org/abs/2609.17714)，2026-09-15；作者標示 **IEEE Robotics and Automation Letters（RA-L）2026 已錄用**，並提供[正式期刊 DOI](https://doi.org/10.1109/LRA.2026.3734885)。本次可核對 arXiv 的錄用聲明與 related DOI；出版商頁面無法由瀏覽工具開啟，未確認卷期頁碼及正式上線日期。它是正式期刊已錄用稿的補收，並非本週錄用消息。
- **中文摘要：**以語言明確指定當前拆解技能與目標零件，並由階層式任務選擇器安排長序列操作，降低相似外觀與多種有效目標造成的歧義。
- **技術重點：**結合 VLM 任務選擇與具任務脈絡的模仿學習，將語言接到空間視覺表徵，無需顯式物件標註。作者報告端到端成功率比 diffusion policy 基線高 35 個百分點、比先前 task-context-aware 基線高 75 個百分點。
- **閱讀限制與應用：**拆解對逆物流中的維修、再製與回收有關聯；不等於已驗證服飾退貨或雙臂部署。
- **技術標籤：**`RA-L 已錄用` `長時序` `視覺語言 grounding` `diffusion policy` `拆解` `逆物流延伸`

## 三、半年內尚未收錄的相關預印本

### 8. DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation

- **來源與狀態：**[arXiv:2612.00916v1](https://arxiv.org/abs/2612.00916v1)，2026-12-01；預印本，**早於上次執行，本次補收**。[論文全文](https://arxiv.org/html/2612.00916v1)。
- **中文摘要：**沿用 LaWAM 的 latent future 介面，額外學習未來物件姿態及物件相對雙手的幾何關係，協助高自由度靈巧手協同操作。
- **技術重點：**固定 DINO 視覺編碼器提供目前及預測未來的特徵格；兩層 Q-Former 以可學習 queries 壓成互動 token，再透過 cross-attention 注入 action expert。幾何標註用於訓練，推論由 RGB、本體感覺與語言輸入，不要求物件姿態輸入。五項 DexJoCo 單任務策略平均成功率 42.7%，LaWAM 為 34.4%；Assembly 和 Unlock iPad 仍困難。
- **閱讀限制與應用：**這是本次與 LaWAM、雙臂和靈巧手最直接的交集；單任務模擬結果尚不能證明跨物件的實體退貨能力。全文列有專案、程式碼及權重連結，本次未核對資產內容與釋出日期，因此不列為本週 code release。
- **技術標籤：**`LaWAM` `latent world model` `雙臂協作` `靈巧手` `視覺編碼器` `action expert` `幾何監督`

### 9. A Simple World Action Model（FAR）

- **來源與狀態：**[arXiv:2612.07966v1](https://arxiv.org/abs/2612.07966v1)，2026-12-04；預印本，**本次補收**。[作者專案頁](https://haodong2000.github.io/FAR/)。
- **中文摘要：**研究在訓練見過的任務中，預訓練視覺特徵加上簡單動作回歸，可以達到多大程度的控制能力。
- **技術重點：**固定視覺骨幹，用 L1 loss 直接回歸 action chunk，單次前向輸出。七種視覺編碼器的最佳配置達 LIBERO 98.50%、RoboTwin 2.0 93.00%；實體輸送帶在 6.0 cm/s 下抓取成功率 60%，比較的 FastWAM 與 π0.5 為 0%。最快硬體加速配置在 H100 的中位延遲約 5.70 ms，排除 I/O。
- **閱讀限制與應用：**最適合作為視覺編碼器與 action head 的強簡化基線。見過的任務、指定輸送帶速度及不含 I/O 的延遲，均不能外推至長時逆物流或整機控制頻率。
- **技術標籤：**`視覺編碼器` `凍結特徵` `action head` `單步回歸` `雙臂基準` `輸送帶抓取`

### 10. BiWAM: A Lightweight Bimanual World-Action Model with Causal Interaction Modeling

- **來源與狀態：**[arXiv:2612.01138v1](https://arxiv.org/abs/2612.01138v1)，2026-12-01；預印本，**本次補收**。
- **中文摘要：**讓模型明確表示每隻手臂的視覺狀態，並預測雙臂聯合動作會如何影響彼此後續可用的操作條件。
- **技術重點：**手臂專屬狀態保留共享場景資訊；中間未來狀態由兩臂先前候選動作共同預測。動作與結果沿共同時間軸排列，結果只對後續動作位置可見。僅以 clean 資料訓練時，0.44B BiWAM 在 RoboTwin 2.0 clean/randomized 為 71.18%/49.30%；0.84B BiWAM-L 為 75.36%/62.74%。
- **閱讀限制與應用：**對一手固定包材、一手取件有研究啟發；需另驗證接觸、碰撞和柔性物體。不能把不同資料與評估配置下的成績直接與 FAR 或 LaWAM 排名。
- **技術標籤：**`雙臂協作` `WAM` `因果時間遮罩` `中間狀態預測` `小型模型`

## 四、官方產業新聞補收

### 11. MS Direct × Sereact × BESTSECRET：瑞士雙臂服飾退貨線啟動真實作業

- **來源與狀態：**[MS Direct 官方聯合新聞稿](https://www.ms-direct.com/en/press/dual-arm-returns-launch-ms-direct-sereact-bestsecret/)，**2026-11-30**；官方新聞，早於上次執行，本次補收。它與先前收錄的 Otto Group 波蘭計畫為不同站點及合作案。
- **中文摘要：**公司宣布首批雙臂站點已在瑞士 St. Gallen 處理 BESTSECRET 的真實服飾退貨，串接 MS Direct 的輸送設備與 WMS，並規劃擴展至 25 站。
- **技術重點：**Cortex 負責接收、評估、摺疊與分類；現場資料進入 Returns Data Farm。官方描述以 Isaac Sim 擴增真實案例、Cosmos 改變服飾及包裝視覺條件，再以 Isaac Lab 後訓練並用保留案例測試更新。
- **部署判讀：**可確認的是公司宣告「首批站點 live operations」；未公布當前實際運轉站數、每小時處理量、介入率、品質誤判率或 ROI。新聞稿同時談及 25 站部署與分階段擴張，宜將 25 解讀為整體計畫規模。本次未找到在增量期間發布、同時披露這些 KPI 的直接相關官方更新。
- **技術標籤：**`官方新聞` `逆物流` `服飾退貨` `雙臂協作` `Cortex` `world foundation model` `WMS` `資料閉環`

## 五、LaWAM 狀態複查與研究判讀

### 既有 LaWAM 沒有確認本週新版本

[LaWAM arXiv](https://arxiv.org/abs/2606.15768) 最新可見版本仍為 **v2，2026-10-25**；[作者專案頁](https://rlinf.github.io/LaWAM/)仍標示 CoRL 2026 並連結程式碼及 checkpoints。這些狀態已在先前紀錄收錄，本次不重算成新錄用或新釋出。DexLaWAM 為獨立論文，不能當成原 LaWAM 的 v3。

### 技術介面對照

| 研究焦點 | 本次來源 | 對物流／逆物流的研究切入點 | 尚需驗證 |
|---|---|---|---|
| 何時預測未來 | PAD-WAM | 依操作狀態分配預測算力 | 真實閉迴路延遲與失敗恢復 |
| action decoder 數值與條件 | Diagnose Before You Distill | 先量測少步推論，再決定是否蒸餾 | 不同硬體及模型的可移植性 |
| 視覺編碼器與動作頭 | FAR | 建立低成本的輸送帶抓取基線 | 未見 SKU、柔性包裝、長流程 |
| latent space 幾何資訊 | DexLaWAM、BiWAM | 雙手分工與物件交接 | 實體接觸、碰撞、跨物件泛化 |
| 長時記憶的讀寫 | HERM-VLA、RoboMemo、RAEM | 保留檢查證據、階段進度和歷史位置 | 記憶錯寫、過期與相似物件混淆 |
| 接觸可行性 | Feasibility Over Force | 易滑／易碎物件的抓持條件 | 長時間磨耗與 sim-to-real |
| 階層式拆解 | RA-L 拆解研究 | 維修、再製與回收工作站 | 工業節拍與多種零件 |
| 生產資料閉環 | MS Direct 官方新聞 | 真實退貨轉成測試與訓練資料 | 吞吐、介入、誤判與單件成本 |

上述應用切入點是本報告的研究判讀；原論文未必實驗過逆物流。建議優先以 **DexLaWAM 的幾何介面、FAR 的簡化動作頭、事件記憶方法**建立可比較基線，再測試 PAD 式預測路由。至少共同記錄全流程成功率、每件週期時間、人工介入次數、重複操作率與檢查錯誤率。

## 六、檢索與查核說明

- **去重依據：**已讀取歷次 automation memory 與 2026-12-07 本機報告；補收項目未列於已收錄清單。
- **檢索主題：**LaWAM、world action model、bimanual、dexterous、action head/decoder、vision encoder、memory、logistics、returns；以 arXiv 原始頁、作者全文與企業官方新聞為主要證據。索引及新聞彙整僅用來發現來源，不作正式錄用或部署成效的最終依據。
- **狀態界線：**AAAI-27 與 RA-L 的錄用分別依作者 arXiv 聲明；未核對 AAAI 正式論文集，RA-L 出版商頁無法存取。未將 arXiv DOI 當成同儕審查證據。
- **版本與資產：**新收錄研究均固定列出所讀版本。除 LaWAM 既有狀態外，本次沒有另行驗證可確定日期的新 code/checkpoint release，不將頁面出現下載連結當成當週釋出。
- **比較限制：**不同論文的 RoboMME、RoboTwin、LIBERO 成績可能使用不同骨幹、訓練資料、子目標、成功定義與計時方式；上表是技術對照，不是性能排行榜。
- **範圍限制：**本次為精選增量檢索，並非完整系統性回顧。沒有找到可核實來源，不代表沒有相關研究或更新。
