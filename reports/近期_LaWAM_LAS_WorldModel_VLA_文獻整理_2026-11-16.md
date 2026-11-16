# 近期 LaWAM、LAS、World Model 與 VLA 文獻整理（2026-11-16）

## 範圍與判讀方式

- **時間窗**：最近半年（2026-05-16 至 2026-11-16）。本期採增量整理，優先收錄上次執行時間 **2026-11-09 01:55 UTC** 後的新稿、重要版本更新、正式錄用與部署消息。
- **LAS 解讀**：同時涵蓋 *Latent Action Space* 與 *Latent Action Model*；「action decoder / action head」分別視為動作表徵解碼與控制輸出模組。
- **去重**：已排除 2026-11-09 報告中的 PrimeSim、Spatial-UMI-Dream、La-JEPA、Concertina、Latent RL Priors、SLA、T3R、VLA-Tug、RoboARCade、OopsieRecover、CRISP、MABEL、H2RB、JADE 與 ID Logistics/Terra Robotics 消息。
- **證據層級**：arXiv 稿件不等同同儕審查；企業新聞中的「計畫、試驗、意向書」不等同已量產。下文分成預印本、已錄用正式論文與官方新聞。

## 本期摘要

本週最清楚的技術訊號不是單純把 VLA backbone 做得更大，而是把「預測、記憶、動作輸出與部署」拆成可控模組：`Σ-LeWM` 以逆動力與反向動力損失塑造 latent space；SALA 用語言語義對齊人類與機器人的 latent action；DASH 與 ActionCodec2 則分別從非同步 action head、可串流 action token 解決控制延遲。

長時序記憶方面出現一個重要反例：只按時間均勻取樣的 memory 會把等待或抖動錯當成任務進度，形成 *phantom progress*。相對地，STVLA 把幾何表徵加入時間記憶，強調「場景如何改變」而非僅記住外觀。雙臂方面，低成本移動雙臂清潔平台證明完整長時序任務可在可重製硬體上運行，但短期歷史與 task-progress 增強未必有效；Humanoids 2026 已錄用論文則顯示，顯式 pre/post-condition、階段驗證與局部重規劃仍是可靠雙臂協作的重要支架。

產業側有兩種不同成熟度：XInfer 論文宣稱已為數百台 VLA 機器人提供 production serving，且公開程式碼；GXO/Apptronik 則是帶有 KPI 門檻的擴大試驗與最多 1,000 台的條件式部署意向，不能解讀成已完成採購或上線。

## 一、預印本／技術報告（未確認正式同儕審查）

### 1. Library of Hands: Fix the Hands, Not the World Model

- **文件**：[arXiv:2611.12678](https://arxiv.org/abs/2611.12678)｜2026-11-09 16:45 UTC，晚於上次執行截止。
- **中文摘要**：當相機位置或控制器映射改變時，同一 action command 可能產生完全不同的實際運動。作者保持 world model 與 planner 凍結，只校正「命令到實際動作」的映射，並把已辨識的映射存入 Library of Hands。方法不需額外感測器，僅由前後影像反推最能解釋狀態變化的 action mapping。
- **技術重點**：控制命令旋轉 90° 時，LeWM planner 成功率由 77.5% 降至 7.8%；LoH 在三個模擬任務把平均成功率由 28.6% 提升至 62.3%。概念上它把 embodiment/controller drift 從 world model 中抽離，形成可重用的「手／控制介面記憶」。目前主要證據仍是模擬與既有預訓練模型，尚非完整實機部署驗證。
- **技術標籤**：`world model` `inverse action inference` `controller adaptation` `embodiment memory` `training-free`

### 2. Σ-LeWM: Learning World Models via S-Information for Robot Control

- **文件**：[arXiv:2611.12732](https://arxiv.org/abs/2611.12732)｜2026-11-09 17:18 UTC，晚於上次執行截止。
- **中文摘要**：延伸無 decoder 的 LeWorldModel，在 latent forward dynamics 與 entropy regularization 之外，加入 backward dynamics predictor 與 inverse-dynamics action predictor，使 latent embedding 同時保留可預測性、時間可逆關係與動作可辨識性。
- **技術重點**：重點不是重建像素，而是透過多個互資訊／S-information 相關目標，讓 latent space 更適合規劃與即時控制。作者報告標準 world-model benchmark 與兩個模擬 manipulation 任務上的效能、規劃效率提升；尚未提供真實機器人結果。
- **技術標籤**：`world model` `latent space` `inverse dynamics` `backward dynamics` `decoder-free JEPA`

### 3. DASH: Latency-Agnostic Scaling of VLA Models for Humanoid Manipulation

- **文件**：[arXiv:2611.11854v2](https://arxiv.org/abs/2611.11854)｜v1 為 2026-11-09 04:23 UTC；**v2 於 2026-11-12 更新**，屬本期重要版本更新。
- **中文摘要**：DASH 把慢速 vision-language backbone（System 2）與快速 flow-matching action head（System 1）拆成並行程序。Action head 一方面接收可能稍舊的語義特徵，另一方面用自己的 ResNet 讀取最新畫面；訓練時刻意製造不同步，並用 temporal aggregator 對齊重疊 action chunks。
- **技術重點**：在把推論延遲計入模擬時間的 RoboTwin 非同步 benchmark 上，0.8B 至 8B backbone 均維持 20 Hz，傳統同步管線則由 9.7 Hz 降至 4.1 Hz。這直接支持「action head 應有新鮮視覺支路」的設計，而非讓整個 VLM 位於控制 critical path。
- **技術標籤**：`VLA` `action head` `flow matching` `asynchronous control` `fresh visual encoder` `humanoid`

### 4. SALA: Semantically Aligned Latent Actions Enable Dual-Axis Scaling

- **文件**：[arXiv:2611.17110](https://arxiv.org/abs/2611.17110)｜2026-11-12。
- **中文摘要**：傳統 latent action model 常以影片重建學習，latent 容易按外觀而非真正動作聚類。SALA 利用未配對的人類與機器人影片之語言描述估計語義相似度，把它轉成 soft neighborhood supervision，使人類動作 latent 靠近語義相符的 robot latent，同時用 robot action reconstruction 將空間錨定到可控制動作。
- **技術重點**：形成跨 embodiment 的 shared latent action space；一般人類影片規模可推動預訓練，任務特定人類影片則可推動後訓練，作者稱為 dual-axis scaling。相較 WAM，這條路避免顯式像素未來生成，可能更省訓練與推論成本。
- **技術標籤**：`LAS` `latent action model` `cross-embodiment` `semantic alignment` `human video` `action decoder`

### 5. STVLA: Spatial-aware and Temporal-memory for VLA Models

- **文件**：[arXiv:2611.16589](https://arxiv.org/abs/2611.16589)｜2026-11-12。
- **中文摘要**：STVLA 將預訓練 visual geometry foundation model 的幾何特徵與一般視覺特徵共同寫入 temporal memory，使策略不只回想「看過什麼」，也能回想場景結構如何變化；歷史選擇兼顧與當前觀察的相關性及互補證據。
- **技術重點**：在 LIBERO、LIBERO-Mem、MIKASA-Robo 與 SimplerEnv Bridge 的比較中取得最高平均成功率；真實方塊堆疊、物件整理與手機包裝相較 π0.5 分別提升 58.33、30.00、35.00 個百分點。它對物流包裝很直接，但仍需注意任務規模與基線設定。
- **技術標籤**：`VLA` `long-term memory` `visual geometry encoder` `temporal retrieval` `packaging`

### 6. ActionCodec2: A Streaming Action Tokenizer

- **文件**：[arXiv:2611.15490](https://arxiv.org/abs/2611.15490)｜2026-11-11。
- **中文摘要**：多數自回歸 VLA 的 action chunk 必須整段解碼後才可執行。ActionCodec2 是非神經式串流 tokenizer，逐步釋放動作；每步相對 decoder 已重建狀態量化，用 residual correction 避免獨立量化誤差累積，再以 Set-BPE 合併跨座標與時間的共現 primitive。
- **技術重點**：在 24 種 embodiment、2 萬小時資料上，15 Hz 末端運動平均只需 8.8 token/s；串流表示可在 chunk 中途納入新狀態回饋，面對隨機動力學、外擾與移動物體時優於 open-loop chunk execution。相同 token 還能被 VLM agent 組成可重用 action macros。
- **技術標籤**：`action tokenizer` `streaming decoder` `action chunk` `closed-loop feedback` `cross-embodiment`

### 7. Is Your Robot's Memory Just a Clock?

- **文件**：[arXiv:2611.14488](https://arxiv.org/abs/2611.14488)｜2026-11-10。
- **中文摘要**：作者發現 memory-augmented VLA 若按時間均勻取樣並附 time-step，會把等待或手腕無效抖動視為工作進度，產生 *phantom progress*：機器人提早停止或重複操作。即使移除顯式時間編碼，無效事件仍會占用 memory slots，因此問題在索引方式，而非只有 timestamp。
- **技術重點**：RoboMME 計數任務成功由 47/50 降至 16/50、44/50 降至 10/50；改用 event-indexed memory 可在不重訓下回復一半以上損失。這是長時間記憶設計的重要負面證據：記憶應按因果事件／狀態變更，而非時鐘刻度。
- **技術標籤**：`VLA memory` `temporal shortcut` `phantom progress` `event-indexed memory` `long-horizon`

### 8. Low-Cost Mobile Bimanual Manipulation for Long-Horizon Toilet Cleaning

- **文件**：[arXiv:2611.15381](https://arxiv.org/abs/2611.15381)｜2026-11-11。
- **中文摘要**：以 TurtleBot 4、兩支 LeRobot SO-101 與 LeRobot-ROS 2 組成低成本移動雙臂平台，蒐集 250 次真實示範，在相同 embodiment 與長時序清潔任務比較 π0、π0.5、SmolVLA、GR00T，並測試 task-progress 與短期 observation memory 增強。
- **技術重點**：π0 達 60% strict、70% relaxed autonomous success，有限人工介入可到 90%；但 progress／memory 增強並未改善相應基線。對雙臂長時序研究很有價值，因為它同時提供可重製硬體與負面結果，提醒「多一個記憶模組」不等於更可靠。
- **技術標籤**：`bimanual` `mobile manipulation` `long-horizon` `VLA benchmark` `human intervention` `negative result`

### 9. Scaling VLA Serving Under Robotic Execution Constraints

- **文件**：[arXiv:2611.14969](https://arxiv.org/abs/2611.14969)｜2026-11-11；[XInfer 程式碼](https://github.com/X-Square-Robot/xinfer)。
- **中文摘要**：XInfer 是面向機器人 fleet 的 VLA serving 系統，聯合調度異質 VLA 計算與控制回饋期限，在提高 GPU 使用率的同時保護 time-critical response。作者明確稱其已用於 production，服務數百台真實環境中的 VLA 機器人。
- **技術重點**：以三種 VLA 與 production-derived workloads 評估，相較現有 serving 系統提升 1.26–3.75 倍 effective robot capacity。這是目前少見把 VLA 推論延遲、資源干擾與 fleet capacity 放在同一指標下的公開案例；但論文未公開每台機器人的任務、地點、故障率與商業 KPI。
- **技術標籤**：`VLA deployment` `production serving` `GPU scheduling` `robot fleet` `latency SLO` `open source`

### 10. One Policy for 100 Household Tasks: 2026 BEHAVIOR Challenge

- **文件**：[arXiv:2611.14432](https://arxiv.org/abs/2611.14432)｜2026-11-10；[程式碼](https://github.com/Robot-Learning-Collective/behavior-1k-solution-2026)。
- **中文摘要**：以單一 π0.5 系 VLA checkpoint 處理 OmniGibson 中 100 個長時序家務任務，重點包含以 skill annotation 建立 semantic stages、相似舊任務 warm-start 新 task/stage embedding、21 維 action space，以及 variance-reduced multi-sample flow matching。
- **技術重點**：50 個沿用任務的 Q 由 0.260 升至 0.371，100 任務總分 0.392；公開 submission 的 full-task success 為 27.3%。結果顯示長時序仍是瓶頸，單步／分段品質提升尚不足以等比例轉成整體任務成功。
- **技術標籤**：`VLA` `100 tasks` `long-horizon` `flow matching` `semantic stages` `simulation benchmark`

### 11. MOSAIC: Obstacle- and Spatial-Aware Manipulation in Clutter

- **文件**：[arXiv:2611.15937](https://arxiv.org/abs/2611.15937)｜2026-11-11。
- **中文摘要**：MOSAIC 在預訓練 VLA 上加入輔助 semantic grounding，分別預測目標物、目的區與障礙物 mask；再結合 3D reconstruction 的深度建立 role-specific geometric tokens，注入 action expert，並以 obstacle-aware attention 強調靠近機器人本體的障礙物。
- **技術重點**：RoboPRO 雜亂場景成功率提升 5.1 個百分點、視覺擾動下提升 9.7 點，最困難環境最高提升 25 點。設計上把視覺編碼器的語義、幾何與 action expert 連接得更明確，適合高密度料箱、揀選與逆物流拆包，但目前尚無逆物流實場數據。
- **技術標籤**：`visual encoder` `3D geometry token` `action expert` `clutter` `logistics picking`

## 二、已錄用正式會議論文

### Bridging Task Planning and Execution for Language-Conditioned Bimanual Manipulation

- **文件**：[arXiv:2611.12409](https://arxiv.org/abs/2611.12409)｜作者註明 **Accepted at IEEE-RAS Humanoids 2026**；2026-11-09 13:43 UTC 上傳，晚於上次執行截止。
- **中文摘要**：面向家務與物流雜亂環境，以結構化場景表徵同時描述語義關係與執行限制，將相容動作排成平行雙臂 stages，並為各 stage 設定明確 pre-/post-conditions。階層式 validator 在感知不確定性下檢查條件，利用 stage-level execution history 進行局部恢復或針對性重規劃。
- **技術重點**：在 CENTAURO 混合輪腿人形平台的九個語言條件任務上，優於不考慮執行可行性的 baseline；刻意失敗情境中，以較少模型 query 完成恢復。這是本期最直接連結「雙臂協作、物流、長時序任務與執行記憶」的已錄用工作。
- **技術標籤**：`bimanual planning` `execution-aware` `pre/post-condition` `hierarchical validation` `local recovery` `Humanoids 2026`

## 三、官方新聞／部署訊息

### 1. GXO × Apptronik 擴大 Apollo 倉儲試驗（意向書，非已完成量產）

- **官方來源**：[GXO 新聞稿，2026-11-12](https://investors.gxo.com/news-releases/news-release-details/gxo-and-apptronik-expand-partnership-scale-humanoid-deployment)。
- **中文摘要**：雙方簽署 LOI，將 Apollo 人形機器人的 live-operation trials 擴大到 goods-to-person／person-to-goods picking、case/tote 搬運、packing 與 sortation。2027 年起以安全、資安、技術、產能與營運 KPI 驗證，若達標，才朝四年內全球最多 1,000 台、首批 2027 年底北美部署的 RaaS 架構前進。
- **技術／商業判讀**：官方稱 2026 年已完成小型消費品自主揀選 pilot，並在 Robot Park 對 50 多種物流任務做資料蒐集與自主評估；但「最多 1,000 台」是條件式意向，不是已採購、已交付或已產生 ROI 的數字。
- **技術標籤**：`warehouse humanoid` `picking` `packing` `sortation` `RaaS` `KPI-gated pilot`

### 2. DHL 將 adaptive robotics 與 AI orchestration 推進 live warehouse operations

- **官方來源**：[DHL 新聞稿，2026-11-09](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-doubles-down-on-digitalization-strategy-pilots-adaptive-robotics-and-ai-orchestration.html)。
- **中文摘要**：DHL 正測試以目標為導向、可感知環境變更並調整動作的 adaptive AI robotics，同時把 AI orchestration 部署到 live warehouse operations，作為連接資料、人員、AMR、包裝自動化與 WMS 的協調層。
- **技術／商業判讀**：官方累計數字為全球 9,000 多台機器人、15 億次 robotic picks、1,000 萬次 Stretch 卸箱，以及超過 95% 倉庫具進階數位化方案；這些是整體自動化規模，不能全部歸因於 VLA。新聞稿未披露 adaptive robotics 的型號、模型架構、任務成功率或逆物流 KPI。
- **技術標籤**：`logistics orchestration` `adaptive robotics` `WMS` `AMR` `live operations` `deployment caveat`

## 四、跨文獻技術脈絡

| 主題 | 本期訊號 | 對物流／逆物流的含意 |
|---|---|---|
| LaWAM / world model | LoH 把 controller drift 與 world model 分離；Σ-LeWM 用 inverse/backward dynamics 塑造 latent | 同一策略跨不同夾具、相機與控制介面時，可先校正 action mapping，而不是重訓完整模型 |
| LAS / action decoder | SALA 以語義對齊跨人／機器人 latent；ActionCodec2 串流解碼、chunk 中途回饋 | 人類作業影片可成為拆包、檢驗、分級資料來源；串流 action 可減少移動物件與外擾造成的 stale command |
| Action head / latency | DASH 讓 action head 取得 fresh vision，XInfer 從 fleet 層管理 latency SLO | 單機控制頻率與多機 GPU capacity 必須一起設計；否則更大 backbone 會降低現場反應性 |
| 視覺編碼器 / latent space | STVLA 加入幾何記憶，MOSAIC 將 3D role tokens 注入 action expert | 雜亂料箱、退貨拆包與包裝需要顯式障礙／目的區表徵，純 2D appearance 容易失誤 |
| 長時間記憶 | time-indexed memory 會產生 phantom progress；event indexing 較穩健 | 退貨流程中的等待掃碼、人工查驗與重試，不應被模型誤算為完成一個處理步驟 |
| 雙臂長時序 | 可重製雙臂平台顯示 memory augmentation 可能無效；正式論文支持 stage validator 與局部恢復 | 工業流程需以明確事件、條件與可恢復節點包住 VLA，而非只靠端到端 policy 記住整條流程 |

## 五、值得持續追蹤的缺口

1. **逆物流端到端 benchmark 仍缺**：本期有包裝、揀選、排序與一般倉儲部署，但尚未找到公開涵蓋「退貨拆包 → 外觀／功能檢驗 → 分級 → 重新包裝／報廢 → 例外升級」的 VLA/WAM benchmark。
2. **事件式記憶需要實場驗證**：phantom progress 的診斷很關鍵，下一步應在含等待、掃碼、人工插單與返工的真實物流流程測試 event-indexed memory。
3. **production claims 缺少任務級 KPI**：XInfer 的數百台機器人與 DHL 的整體規模很重要，但仍需成功率、人工接管率、P95/P99 latency、每小時處理件數、品質錯誤與 TCO/ROI。
4. **雙臂協作不宜只看末端成功率**：應另外量測手臂互擾、物件交接失敗、stage transition error、局部恢復成本與人工介入時間。

## 六、建議優先閱讀順序

1. **架構與即時性**：DASH → ActionCodec2 → XInfer。
2. **latent action / world model**：SALA → Σ-LeWM → Library of Hands。
3. **長時序記憶**：Is Your Robot's Memory Just a Clock? → STVLA → One Policy for 100 Household Tasks。
4. **雙臂與物流落地**：Humanoids 2026 bimanual planning → Low-Cost Mobile Bimanual Cleaning → GXO/Apptronik → DHL。

---

整理日期：2026-11-16（Asia/Taipei）。連結與狀態均於本次執行時核對；企業前瞻性聲明依其原文條件解讀。

