# 近期 LaWAM、LAS、World Model 與 VLA 文獻整理

**整理日期：2026-12-17（Asia/Taipei）**  
**近半年範圍：2026-06-17 至 2026-12-17。** 增量起點為上次報告整理日期 `2026-12-14`（上午 Asia/Taipei，約 `2026-12-14 04:00 UTC` 前）；本次檢索於 `2026-12-17` 下午進行。LAS 沿用潛在動作空間（latent action space）之定義。

已先讀取 GitHub 儲存庫 [`Harrysome/Paper-following`](https://github.com/Harrysome/Paper-following) `reports/` 目錄下全部 7 份歷史報告（`2026-10-19` 至 `2026-12-14`）及本機工作區檔案進行去重。本次共收錄 **8 篇增量研究（含 7 篇新提交預印本與 1 篇 v2 版本更新）、1 篇半年內已錄用論文補收、6 篇半年內未收錄高相關預印本補收，以及 2 則官方技術發布／產業新聞（1 則本週增量、1 則半年內補收）**。所有預印本、作者標示之正式會議錄用稿與官方新聞均已清楚區分；補收項目不代表本週發布或本週錄用。各項量化數據均為作者或企業官方自報，未於本機重現。

---

## 本次優先閱讀

- **任務失敗偵測、恢復與感測異常穩健性：`Glancer`、`RoboTouch` 與 `SnowBall`。** `Glancer` 以 29.0 ms（34.5 FPS）線上裁判補齊「子任務完成／失敗偵測」的即時閉環缺口；`RoboTouch` 實證 14 種觸覺故障下不可靠觸覺甚至可能劣於無觸覺；`SnowBall` 則讓代理累積成功與失敗條件記憶，避免每次從頭重試。
- **World Model 推論加速與解耦：`DAWN`、`RoboWorld4D` 與 `Steer-S1`（v2）。** 三者分別代表「訓練蒸餾後部署移除 World Model」、「單次前向 4D 公制目標流（10 Hz 實機）」與「外部 VLM 引導可操控 WAM」三條降低延遲與提升泛化的路線。
- **LaWAM 路線延伸與跨機構潛在動作空間：`Φ-WAM` 與 `LAXE`。** `Φ-WAM` 直擊未來預測含控制無關雜訊與遮擋誤導問題，導入證據校準殘差閘門；`LAXE` 則反過來將 WAM 作為跨機構通用 action decoder，把家用人手影片與多機型統一到單一潛在動作空間。
- **靈巧手、觸覺感測與記憶：`DexMem`、`TouchCompass（Touch in the Loop）` 與 `TouchWAM`。** 從基準（`DexMemArena`）、32K 含失敗恢復軌跡資料集（`TouchAtlas`）到 8,048 小時跨機構統一觸覺預訓練與觸覺反射早期重規劃，完整覆蓋接觸密集靈巧操作。
- **本週官方重大發布：Physical Intelligence `π₁`（2026-12-16）。** 放棄在既有 VLM 上外掛動作層的做法，改採動作原生多模態預訓練與客製 ViT-g/16 視覺編碼器，官方報告長時序任務時間跨度推升至 6 分 53 秒。

---

## 一、上次執行後的新研究與重要版本更新（2026-12-14 之後）

> 本節全數為 **arXiv 預印本**，提交或更新時間晚於 2026-12-14 上午（Asia/Taipei），目前均**未確認正式期刊或會議錄用**。

### 1. Glancer: Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents

- **類型與狀態：** 預印本（未確認正式錄用）。
- **來源與版本：** [arXiv:2612.24607v1](https://arxiv.org/abs/2612.24607)，2026-12-15 14:55:10 UTC 提交；作者：Xudong Li, Wenqi Guo, Yingxiang Xu, Xueyuan Wei, Kaiwen Song, Xijie Yang, Junting Dong, Haoyu Guo, Chunhua Shen, Mulin Yu, Tao Lu。作者聲明將於後續釋出模型權重、失敗資料集、評測套件與加速推論程式碼（本次查核未見公開下載連結，不計為本週程式碼釋出）。
- **中文摘要：** 結合大型 VLM 大腦與底層技能的閉環具身代理，在執行期間必須持續判斷「當前子任務是否完成」與「是否發生異常／失敗」。若每次檢查皆呼叫前沿 VLM，延遲動輒數秒至數分鐘，無法應付動態場景。本文提出政策無關的 4B 線上裁判模型 Glancer，透過串流推論加速以單一機率介面同時處理完成判定與失敗偵測。
- **技術重點：**
  - **高頻低延遲線上監控：** 單 GPU 串流推論加速下，每次檢查僅需 **29.0 ms（34.5 FPS）**，可銜接慢速高層規劃與快速底層異常反應。
  - **大規模跨機構監控語料：** 彙整來自 11 個機器人與第一人稱來源的 **280 萬筆**子任務完成查詢、逾 **5 萬筆**具時間標註的失敗事件（為既有時間標註失敗資料集的 30 倍以上）與對應成功軌跡，並加入空間、因果與純文字判斷資料。
  - **跨機構與閉環恢復表現：** 離線評測於分佈內與未見機器人／任務皆優於前沿決策 API、大型開源 VLM 與專用機器人獎勵模型，且零樣本遷移至實機時誤報顯著減少；於 Code-as-Policy 失敗恢復與即時動態操作中展現明顯增益。
- **研究判讀與限制：** 直接對應「任務失敗偵測與重新執行／恢復」痛點，適合作為 VLA 或 WAM 執行層外掛的輕量監督器；惟失敗後的恢復策略品質仍受限於上層重規劃器與底層恢復技能庫。
- **技術標籤：** `預印本` `任務失敗恢復` `閉環線上監控` `VLM裁判` `長時序任務` `即時推論`

### 2. DAWN: Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation

- **類型與狀態：** 預印本（未確認正式錄用）。
- **來源與版本：** [arXiv:2612.23828v1](https://arxiv.org/abs/2612.23828)，2026-12-15 06:17:59 UTC 提交；作者：Yajie Li, Bozhou Zhang, Chun Gu, Xiaofei Wei, Nan Song, Xiatian Zhu, Li Zhang。
- **中文摘要：** World Action Model 透過預測未來場景強化控制，但部署期執行大型影片世界模型成本高昂；即使部分方法略過影像重建，實機推論仍須跑完整影片骨幹。本文提出 DAWN（Decoupled Action from World kNowledge），將 World Model 嚴格限定為訓練期教師，部署時僅保留獨立輕量動作模型。
- **技術重點：**
  - **動態與外觀解耦蒸餾：** 教師模型的未來場景特徵同時混雜「夾爪／物件運動動態」與「背景紋理等與控制無關的外觀細節」，直接做特徵對齊會浪費動作模型容量。DAWN 在訓練期增設輔助影像生成分支專門吸收外觀資訊，由該分支與動作模型共同重建教師的未來特徵，迫使動作模型聚焦於操控相關變化。
  - **部署零世界模型開銷：** 訓練結束後同時移除 World Model 與輔助分支，僅憑當前觀測與語言指令直接預測動作。
  - **效率與基準表現：** 於 LIBERO、LIBERO-Plus、RoboTwin 2.0 及 6 項實機任務維持與完整 WAM 相近成功率；在 RTX 4090 上推論延遲自 **148.5 ms 降至 79.6 ms（減少 46.4%）**。
- **研究判讀與限制：** 屬於「訓練期以世界模型塑形潛在空間、推論期輕量 action model 執行」的明確範式；對於需要線上前瞻反事實推演的極端未見異常場景，完全移除推論期世界模型的代價仍需進一步實測。
- **技術標籤：** `預印本` `world model` `action decoder` `知識蒸餾` `動態外觀解耦` `雙臂基準` `推論加速`

### 3. RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation

- **類型與狀態：** 預印本（未確認正式錄用）。
- **來源與版本：** [arXiv:2612.23210v1](https://arxiv.org/abs/2612.23210)，2026-12-14 19:17:33 UTC 提交；作者：Penglin Li, Weihang Li, Wanli Ma, Qizhen Ying, Yuan Feng, Brian Sheil, Guangming Wang, Benjamin Busam；[專案頁](https://cnlintum.github.io/RoboWorld4D/)。
- **中文摘要：** 生成式影片或潛在世界模型往往計算沉重且缺乏公制 3D 精度，而點軌跡法要不是在靜態背景浪費算力，就是孤立追蹤各點而失去剛體協同運動的一致性。本文提出單次前向推論的 4D 世界模型 RoboWorld4D，即時預測任意查詢點的公制 3D 場景運動並作為 3D 目標流引導閉環策略。
- **技術重點：**
  - **編碼與軌跡解耦：** 將場景編碼與查詢點軌跡解碼分離，將算力集中於實際互動的物體區域，單次前向即可輸出預測。
  - **Rigid Motion Coupling（RMC）：** 不需物件分割遮罩，透過估計成對點的運動親和度並以可微配準（differentiable registration）將點預測拉向一致的共享剛體運動，捕捉物理協同位移。
  - **基準與實機速度：** LIBERO 成功率達 **96.1%**、ManiSkill3 達 **87.2%**，推論速度較 Diffusion Transformer（DiT）基線快近 **20 倍**；於 Franka 實機提供 **10 Hz** 即時 3D 目標流引導，實機成功率超過 DiT 基線 **2 倍以上**。
- **研究判讀與限制：** 剛體耦合假設對箱體、硬質容器與結構化零件非常契合，但在逆物流常見的服飾、塑膠袋等高度非剛性可變形物體上的適用邊界仍待驗證。
- **技術標籤：** `預印本` `4D world model` `視覺編碼器` `3D目標流` `剛體耦合` `即時閉環控制`

### 4. DexMem: Powering Dexterity with Visual and Tactile Memory

- **類型與狀態：** 預印本（未確認正式錄用）。
- **來源與版本：** [arXiv:2612.21537v1](https://arxiv.org/abs/2612.21537)，2026-12-14 05:53:03 UTC 提交（晚於 2026-12-14 上午排程視窗）；作者：Haiyang Sun, Haoxiao Wang, Junming Chen, Jingkun Yi, Minrui Huang, Wenyou Yi, Tianle Liang, Hao Chen, Zhou Zhao。作者表示計畫釋出程式碼與基準（目前 arXiv 原頁尚未提供公開連結）。
- **中文摘要：** 靈巧手操作過程中，手指運動常遮擋目標物件且接觸訊號轉瞬即逝，使策略必須同時保留視覺線索與過往觸覺接觸事件。現有機器人記憶基準多側重視覺回憶與流程追蹤，缺乏手指互動與觸覺歷史評測。本文建立 DexMemArena 基準並提出輕量視觸覺記憶策略 DexMemer。
- **技術重點：**
  - **DexMemArena 評測基準：** 涵蓋 **18 項模擬任務**、**4 種靈巧手構型**與 **720 條示範軌跡**，系統設計跨狀態（state）、序列（sequence）與身份（identity）三大類共 **7 種記憶模式**，並提供標準設定與顯式文字標註之 Ground Truth Memory 對照。
  - **輕量視觸覺記憶策略 DexMemer：** 結合視覺歷史與採樣指尖力或接觸區間摘要來預測靈巧手動作。
  - **量化結果與瓶頸揭露：** DexMemer 模擬平均成功率達 **34.6%**（五種基線最佳為 30.7%），7 項實體任務平均達 **37.1%**（最佳基線 32.4%）；作者明確指出「觸覺計數」與「物件身份追蹤」仍是現有策略最困難的瓶頸。
- **研究判讀與限制：** 直接串聯「靈巧手、觸覺感測、模型長時間記憶、長時序任務」四項核心需求；不足 40% 的絕對成功率亦顯示跨接觸遮擋的長時序靈巧操作仍遠未成熟。
- **技術標籤：** `預印本` `靈巧手` `觸覺感測` `模型長時間記憶` `長時序任務` `評測基準`

### 5. RoboTouch: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures

- **類型與狀態：** 預印本（技術報告，未確認正式錄用）。
- **來源與版本：** [arXiv:2612.24575v1](https://arxiv.org/abs/2612.24575)，2026-12-15 14:39:00 UTC 提交；作者：Lei Yang, Ziyang Liu, Ziying Song, Lei Ye, Jiangtao Su, Zhuoran Xu, Jian Jin, Zhengxian Chen, Shaoqing Xu, Yulu Gao, Haibao Yu, Yuanpei Chen；[專案頁](https://yanglei18.github.io/RoboTouch-Project/)、[開源程式碼](https://github.com/yanglei18/RoboTouch)（本次未另行核對 GitHub commit 歷史，以 arXiv 原頁揭露為準）。
- **中文摘要：** 觸覺感測器直接暴露於物理接觸介面，在真實部署中極易發生磨耗、表面污染、訊號延遲與通道錯置，且多半不會觸發明顯錯誤代碼。既有基準僅評測理想無損條件，無法反映系統可靠性。本文提出系統性的視觸覺操控故障穩健性基準 RoboTouch。
- **技術重點：**
  - **14 種受控觸覺故障分類：** 依據真實感測與部署失效機制，橫跨「觀測可用性（Observation Availability）」、「訊號保真度（Signal Fidelity）」、「時間完整性（Temporal Integrity）」與「情境一致性（Contextual Consistency）」四維度，於不改變物理任務前提下注入模型輸入端。
  - **大規模閉環故障評測：** 於 **8 項操控任務**、**406 組「模型—任務—故障」條件**下閉環評測 4 類代表性視觸覺模型，觸覺故障造成平均相對成功率下降 **8.5% 至 41.2%**。
  - **三項關鍵警訊：** (1) 不可靠觸覺可能不如無觸覺（有 2 種模型在故障條件下表現跌破無觸覺基線）；(2) 不同架構對故障類型敏感度差異極大（最致命故障涵蓋串流中斷、訊號飽和至過期影格）；(3) 效能退化高度集中於特定任務（例如單一模型在提舉任務損失 43% 成功率，於插接任務僅降 2%）。
- **研究判讀與限制：** 對物流與產線導入觸覺感測極具工程警示價值：部署視觸覺 VLA／WAM 時，必須同步設計觸覺健康檢查與降級回退（fallback）機制，不能僅看理想實驗室分數。
- **技術標籤：** `預印本` `觸覺感測` `感測異常與失敗` `穩健性基準` `閉環評測` `開源連結`

### 6. INSIDE: Identifying Embodiment Gaps as Context for Cross-Embodiment Robotic Policy Learning

- **類型與狀態：** 預印本（未確認正式錄用）。
- **來源與版本：** [arXiv:2612.24804v1](https://arxiv.org/abs/2612.24804)，2026-12-15 16:23:33 UTC 提交；作者：Zhaolong Shen, Chenyu Su, Xiaopeng Lin, Shijie Lian, Bin Yu, Haipeng Cao, Zishen Zhuang, Cong Huang, Kai Hu, Zhirui Zhang, Kai Chen, Quan Quan。
- **中文摘要：** 跨機構機器人示範雖蘊含互補任務知識，但該知識與個別機構特有的觀測視角及動力學特性緊密糾纏，即使採用統一動作表徵仍難以順利遷移。本文借鏡系統辨識（System Identification）提出 INSIDE，從機器人互動中推斷系統脈絡以條件化共享生成策略。
- **技術重點：**
  - **以實測運動為共同參考：** 將指令—回應（command-response）與運動—影像（motion-image）關係分別編碼為互補的「動態上下文」與「觀測上下文」，注入共享生成式策略，使動作生成能自適應當前硬體的物理與視覺偏差。
  - **模擬與實體雙臂驗證：** 於涵蓋 5 種構型與多樣觀測／動態設定的跨機構模擬基準，INSIDE 三個隨機種子平均成功率達 **52.0%**（最強評估基線 40.0%）；在 **3 座實體雙臂平台**上，使用相同示範資料相較混合池化訓練，平均成功率自 **42.6% 提升至 60.7%**。
  - **零樣本與上下文複用：** 額外實驗展示可遷移至未見硬體配置與未見任務—構型組合，並支援跨任務上下文重複利用。
- **研究判讀與限制：** 對擁有多品牌、不同世代雙臂工作站的倉儲營運商具高參考價值，有助緩解異質硬體重複採集示範的成本；仍需驗證在高度接觸力變化與工具磨耗下的長期線上辨識穩定度。
- **技術標籤：** `預印本` `雙臂協作` `跨機構遷移` `系統辨識` `動態編碼器` `上下文適應`

### 7. ScaleMore: Scaling Object Motion Representations for Robotic Manipulation

- **類型與狀態：** 預印本（未確認正式錄用）。
- **來源與版本：** [arXiv:2612.22658v1](https://arxiv.org/abs/2612.22658)，2026-12-14 16:44:34 UTC 提交；作者：Shouwang Huang, Zihui Zhang, Jinxi Li, Hao Li, Yafei Yang, Peng Yun, Jianan Wang, Bo Yang；[專案頁](https://vlar-group.github.io/ScaleMore.html)。
- **中文摘要：** 既有 World Action Model 常將大量模型容量消耗在合成冗餘像素，而非真正學習物件物理動態。ScaleMore 將建模焦點由像素生成轉向以物件為中心的時空運動生成，藉此提升跨資料源的擴展效率與操控泛化能力。
- **技術重點：**
  - **跨機構無關的時空運動表徵：** 直接從 3D 基礎模型擷取物件動態表徵，無需顯式跨機構動作對齊。
  - **大規模無標註影片預訓練：** 於無動作標註的多源影片上進行運動預訓練，呈現可預測的經驗擴展律（scaling laws）。
  - **運動—動作聯合後訓練：** 透過雙向注意力（bidirectional attention）將預期物件運動先驗整合進下游機器人策略，由未來物件動態引導動作生成。
- **研究判讀與限制：** 與 LaWAM、RoboWorld4D 一樣朝向「去像素冗餘」收斂，核心差異在於押注 3D 基礎模型之物件運動先驗；arXiv 摘要未列出具體基準百分數，須進一步查閱全文確認跨基準對照細節。
- **技術標籤：** `預印本` `world model` `視覺編碼器` `3D基礎模型` `物件運動表徵` `影片預訓練`

### 8. Steer-S1: Scaling World-Action Models via Steerability Pretraining（v2 版本更新）

- **類型與狀態：** 預印本（**v2 版本更新於本週**，先前未收錄，未確認正式錄用）。
- **來源與版本：** [arXiv:2612.15277v2](https://arxiv.org/abs/2612.15277)，v1 2026-12-09、**v2 2026-12-15 13:14:06 UTC**；作者：Hanyang Yu, Haitao Lin, Qijin She, Wun Lam Yeung, Yu Liu, Yutong Wang, Jingbo Zhang, Zeyu Huang, He Zhang, Zeming Li, Ping Tan。
- **中文摘要：** VLM 具備強大高層任務推理能力但直接控制成本高且不精準；WAM 與 VLA 仰賴動作先驗執行高效卻難泛化至新任務。Steer-S1 提出「可引導式（steerable）WAM」，由外部 VLM 指定做什麼、互動哪個物件與如何移動，再由 WAM 轉譯為精準且高效的連續動作。
- **技術重點：**
  - **6,500 小時 SteerData 可引導性預訓練：** 將異質機器人示範對齊至「子任務指令、目標邊界框、2D 末端執行器軌跡」三層引導訊號；隨預訓練資料擴增，下游成功率提升 **55 個百分點**（對比標準 WAM 預訓練僅升 11 個百分點）。
  - **Guidance Progress Modeling（GPM）：** 聯合預測動作與未來視覺狀態，同步捕捉場景動態與朝向引導目標的任務進度。
  - **效能與 VLM 成本節省：** RoboTwin 2.0 整體成功率達 **80.1%**（隨機化場景結合 VLM 引導再增 **+13.8 個百分點**），於 RoboDojo 領先，同時較直接以 VLM 控制減少 **96% 以上** VLM token 消耗、每回合牆鐘時間縮短最高 **22 倍**；實機複雜推理與上下文學習任務成功率逾 **85%**。
- **研究判讀與限制：** 提供「慢速高層 VLM 規劃＋快速可操控 WAM 執行」的清晰分工介面，極具長時序多步驟流程潛力；雙層架構的整體錯誤傳播（若外部 VLM 框錯目標或路徑）仍需搭配線上驗證器把關。
- **技術標籤：** `預印本` `版本更新v2` `WAM` `VLM引導` `長時序任務` `雙臂基準` `進度建模`

---

## 二、新增已錄用論文補收（半年內先前未收錄）

### 9. AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models

- **類型與狀態：** **已錄用會議論文（作者聲明）**；作者於 arXiv Comments 標示 **Accepted to AAAI 2027**。本次已核對 arXiv 原頁錄用聲明，未獨立查閱 AAAI 2027 正式論文集與實際錄用通知日期；屬近半年未收錄文獻補收，並非本週錄用消息。
- **來源與版本：** [arXiv:2612.07450v1](https://arxiv.org/abs/2612.07450)，2026-12-04 13:20:59 UTC 提交；作者：Shichao Fan, Kun Wu, Zhuo Zhou, Wenxi Huang, Ensong Liu, Xinhua Wang, Chengshi Shi, Hongxi Yan, Yifei Li, Xiang Cheng, Zhengping Che, Qingjie Liu, Min Wan。
- **中文摘要：** 將預訓練 VLA 適配至更豐富的感測配置時，輸入變多未必帶來正向收益：單視角有時反勝多視角融合，加入預訓練階段稀缺的觸覺模態甚至可能拉低表現。本文指出均勻處理全部感測 token 並非最優，進而提出專家選擇式多模態 Token 路由框架 AM-TEC。
- **技術重點：**
  - **常駐共享專家＋Expert-Choice Token Router（ECTR）：** 採混合專家（MoE）架構，由常駐 Shared Expert 處理完整多模態序列，並由 ECTR 依當前任務階段動態挑選與動作最相關的子集合 token 進行額外專家運算。
  - **時間運動顯著性引導（Temporal Motion-Saliency Guidance）：** 利用時間維度的運動訊號引導 ECTR 優先聚焦運動顯著的 token，抑制靜態或干擾模態雜訊。
  - **跨基準與實體人形驗證：** 於長時序與視觸覺模擬基準以及實體人形機器人任務上，均優於既有基線並更有效利用觸覺感測進行接觸密集操控。
- **研究判讀與限制：** 為「視覺編碼器輸出 token 冗餘」與「導入觸覺後負遷移」提供了結構化的 MoE 解法；arXiv 摘要未揭露具體任務成功率數字，導入前應檢視全文於多視角與觸覺故障場景下的消融實驗。
- **技術標籤：** `AAAI-27 已錄用（作者標示）` `VLA` `多模態Token路由` `MoE` `觸覺感測` `視覺編碼器` `長時序任務`

---

## 三、半年內高相關補收預印本（早於上次執行、先前未收錄）

> 本節為 2026-12-03 至 2026-12-10 期間提交、先前歷次報告未收錄之 **arXiv 預印本**，用以補齊 LaWAM 延伸、跨機構潛在動作空間、視觸覺 WAM、顯式幾何 Action Decoder 與跨回合失敗記憶等關鍵字拼圖。

### 10. Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation

- **類型與狀態：** 預印本（半年內補收，未確認正式錄用）。
- **來源與版本：** [arXiv:2612.06836v1](https://arxiv.org/abs/2612.06836)，2026-12-04 04:13:08 UTC 提交；作者：Shuaiyang Xie, Jingyi Zhang, Yuxi Wang, He Guan, Xiuze Xia, Mingren Jia, Junyu Dong。
- **中文摘要：** 現有 WAM 預測像素或通用潛在表徵時，常混入背景與光照變化等與控制無關的雜訊；且在遮擋、接觸歧義與分佈偏移下，失真的未來預測反而會誤導動作輸出。Φ-WAM 同時回答「該預測什麼」與「預測該如何影響動作」兩個核心問題。
- **技術重點：**
  - **控制相關潛在轉換規格：** 由 VLM 依據當前觀測與語言指令預測「與控制相關的潛在轉換規格」，引導 Latent World Model 免去 RGB 重建，直接預測對齊下一個動作區塊的未來表徵。
  - **證據校準動作模組（Evidence-Calibrated Action Module）：** 保留「當前觀測表徵」作為主要控制路徑，再透過具一致性監督的殘差閘門（consistency-supervised residual gate）選擇性融合未來預測證據，避免錯誤想像蓋過真實觀測。
  - **長時序與分佈外驗證：** 於 LIBERO、LIBERO-Plus Long 及實機操控展現強健的分佈內表現與分佈外泛化，尤其在分佈偏移與長時序、接觸敏感任務增益最明確。
- **研究判讀與限制：** 是原 LaWAM 路線在「抗雜訊潛在預測＋防幻覺融合」上的直接深化，與上週收錄的 PAD-WAM 形成互補（PAD-WAM 決定「何時預測」，Φ-WAM 決定「預測什麼與注入多少」）。
- **技術標籤：** `預印本` `LaWAM延伸` `latent world model` `action decoder` `殘差閘門` `長時序任務` `抗遮擋`

### 11. LAXE: Learning a Unified Latent Action Space across Embodiments

- **類型與狀態：** 預印本（半年內補收，未確認正式錄用）。
- **來源與版本：** [arXiv:2612.17745v1](https://arxiv.org/abs/2612.17745)，2026-12-10 22:40:04 UTC 提交；作者：Xinxuan Lu, Zhe Wang, Shanlin Sun, Yuanhao Zhai, Wenyi Wu, Mengmeng Xu, Wei Liu, Charless Fowlkes。
- **中文摘要：** 跨機構訓練單一策略（並納入無動作標註的人類影片）時，既有作法常須為每種機器人維護獨立 action head，或為每個機構單獨訓練潛在動作解碼器。LAXE 訓練單一潛在動作編碼器並將 WAM 改適為通用解碼器，建立跨所有機器人與人類影片的統一潛在動作空間。
- **技術重點：**
  - **WAM 作為跨機構通用 Action Decoder：** 潛在動作編碼器將任意構型的影片影格壓縮為潛在動作，WAM 則將這些潛在碼解碼為影片與各機構專屬動作。
  - **跨視角與人手影片遷移：** 學得的潛在動作可跨相機視角、跨不同機器人構型遷移，甚至可從家用錄製的人手影片遷移至實體機器人。
  - **單一共享潛在動作頭之擴展優勢：** 僅預測該潛在碼的潛在策略在 RoboLab-120 上超越既有開源 SOTA；多機構預訓練下，單一共享潛在頭表現優於為各機構分設獨立 action head。
- **研究判讀與限制：** 強化了「先學統一 LAS，再由通用 WAM 解碼器落地各機型」的技術路徑；惟將高維多指靈巧手精細接觸力壓縮至跨機構共享潛在碼時的資訊耗損仍待觀察。
- **技術標籤：** `預印本` `latent space` `LAS` `WAM解碼器` `action decoder` `跨機構遷移` `人類影片預訓練`

### 12. Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation（TouchAtlas & TouchCompass）

- **類型與狀態：** 預印本（半年內補收，未確認正式錄用）。
- **來源與版本：** [arXiv:2612.13532v1](https://arxiv.org/abs/2612.13532)，2026-12-08 17:13:06 UTC 提交；作者：Moyang Liu, Chen Gao, Yuhang Zheng, Yujie Zang, Qingda Hu, Yupeng Zheng, Yizhou Hong, Zhiwei Yang, Shuicheng Yan, Si Liu, Wenchao Ding；[專案頁](https://bl9cksheep.github.io/touch-in-the-loop/)（頁面標示包含資料、程式碼與模型入口，本次未單獨核對釋出日期，不列為本週釋出）。
- **中文摘要：** 針對接觸密集操控缺乏大規模多模態視觸覺資料與即時閉環觸覺調控的問題，本文同時提出大規模資料集 TouchAtlas，以及跨三種時間尺度閉合觸覺回饋迴路的階層視觸覺 World Action Model 框架 TouchCompass。
- **技術重點：**
  - **TouchAtlas 資料集：** 包含 **32,081 條**多模態視觸覺語言動作軌跡，涵蓋 **105 項任務**與 **26 種接觸行為**，且完整收錄「成功、恢復（recovery）、部分成功與失敗」四類執行結果。
  - **三時間尺度階層閉環（TouchCompass）：** (1) 慢速視觸覺 WAM 聯合預測未來視覺、觸覺與動作；(2) 快速模組依據即時觸覺即時修正當前動作；(3) 中速模組彙整即時觸覺與修正量形成 Interaction State，動態調變下一個動作區塊的去噪過程。
  - **實機增益：** 實機實驗平均任務分數達 **73.75**（領先最強基線 **23 分**）；加入 TouchAtlas 預訓練後進一步提升至 **79.75**，並展現對接觸擾動的穩健性與未見物件／初始位置泛化。
- **研究判讀與限制：** 少數同時結合「WAM、觸覺多時間尺度控制、與明確收錄失敗／恢復軌跡」的研究，對易滑、變形或高接觸摩擦之包裝與拆解操作具高參考價值。
- **技術標籤：** `預印本` `WAM` `觸覺感測` `多時間尺度控制` `任務失敗恢復` `資料集TouchAtlas`

### 13. TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models

- **類型與狀態：** 預印本（半年內補收，未確認正式錄用）。
- **來源與版本：** [arXiv:2612.09653v1](https://arxiv.org/abs/2612.09653)，2026-12-06 11:55:08 UTC 提交；作者：Jianyi Zhou, Yunhao Li, Jiangbo Pei, Feiyang Hong, Maosheng Sun, Kai Tang, Junyu Qu, Daoxuan Zhang, Yujie Wei, Yongjue Cen, Xushi Wang, Weisheng Dai, Ziteng Gao, Kaiyu Hu, Weili Guan, Shuo Yang。作者於摘要宣告釋出資料、權重、基礎設施、格式規範與編碼器（arXiv 原頁未附連結，本次未核對公開庫）。
- **中文摘要：** 觸覺靈巧操控受困於資料昂貴稀缺與不同靈巧手、觸覺感測器格式高度碎片化。TouchWAM 建立三項跨機構統一格式，並由無感測器的第一人稱人類影片估計掌部觸覺，將觸覺流整合進影片—動作擴散骨幹，打造具「預測與反應」能力的觸覺靈巧手 WAM。
- **技術重點：**
  - **三層統一跨機構表徵：** (1) 統一觸覺潛在空間（整合觸覺影像、變形圖與力訊號於共享區域）；(2) 統一手部槽位（對齊多款多指靈巧手）；(3) 統一手臂座標系（delta 末端運動）。搭配視覺觸覺估計器自無感測器人手影片預測掌部接觸與強度，將預訓練資料擴增至 **8,048 小時**。
  - **觸覺反射與提前重規劃（Tactile Reflex）：** 影片—動作擴散骨幹同步預測未來影片、動作與觸覺潛在碼；當實測觸覺與預測觸覺出現分歧時，觸覺反射機制即時修正當前動作並觸發早期重規劃。
  - **四基準與實機表現：** HandsOn Core-50 達 **43.0%**（基線 29.1%）、Bench2Dex **69.3%**（基線 65.4%）、UniVTAC **93.0%**（基線 90.3%）、DexJoCo **80.4%**（基線 65.3%）；10 項實機任務成功率 **60.1%**（對比基線 45.8%）。
- **研究判讀與限制：** 「實測觸覺 vs. 預測觸覺分歧即提前重規劃」的設計，直接把世界模型預測誤差轉化為低延遲異常恢復觸發器；惟由純 RGB 人手影片估計出的虛擬觸覺在精細力矩控制上的保真度限制需搭配 `RoboTouch` 類故障測試檢驗。
- **技術標籤：** `預印本` `WAM` `靈巧手` `觸覺感測` `latent space` `跨機構統一格式` `提前重規劃`

### 14. GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models

- **類型與狀態：** 預印本（半年內補收，未確認正式錄用）。
- **來源與版本：** [arXiv:2612.14599v1](https://arxiv.org/abs/2612.14599)，2026-12-09 08:57:29 UTC 提交；作者：Jiahui Zhang, Dingran Dong, Yanfang Li, Jianhui Zhang, Liqi Yan, Bin Lin, Chao Yang, Pan Li。
- **中文摘要：** 傳統 VLA 的動作專家必須隱式學習如何把視覺特徵中的目標位移翻譯成機器人關節或末端動作，導致生成動作過度依賴示範佈局、難以適應執行期的目標位移。GeoAct 改造動作專家的輸出表徵與解碼流程，使動作顯式相對於互動目標生成。
- **技術重點：**
  - **任務相關目標選擇（TTS）：** 從語言指令與觀測中選出互動目標，建立動作生成的參考位置。
  - **幾何動作解碼（GAD）：** 在影像平面定義相對於互動目標的運動方向，由動作專家預測移動幅度，再透過相機內外參數將影像位移與深度變化轉換為 3D 控制指令。
  - **輕量且抗佈局擾動：** 於多個模擬基準與實機任務中，顯著改善物件擺放佈局改變及機器人初始姿態擾動下的表現，同時維持輕量化模型設計。
- **研究判讀與限制：** 直接切中「action decoder 空間泛化」難題，對料箱／輸送帶目標位置漂移特別有啟發；其精度高度仰賴相機內外參標定品質與 TTS 目標定位準確度。
- **技術標籤：** `預印本` `VLA` `action decoder` `3D幾何解碼` `相機標定` `抗佈局擾動`

### 15. SnowBall: Robots Should Not Start Over

- **類型與狀態：** 預印本（半年內補收，未確認正式錄用）。
- **來源與版本：** [arXiv:2612.05284v1](https://arxiv.org/abs/2612.05284)，2026-12-03 09:03:11 UTC 提交；作者：Zeyu Lou, Yanhong Zeng, Shaohan Yu, Yong Wang, Ken Li, Jiazhe Wei, Wende Tan, Yujun Shen, Yukang Cao, Chenyang Si。
- **中文摘要：** 機器人每次面對新回合任務時往往從零開始，忽略過往成功策略與失敗教訓。SnowBall 為凍結的 VLM 建立遞迴經驗記憶迴路，將過往成敗紀錄轉化為附帶適用條件的可重用經驗，讓執行與經驗持續相互迭代。
- **技術重點：**
  - **條件式案例記憶代理：** 記憶代理將歷史執行紀錄提煉為「條件案例（conditional cases）」與可重用知識，連同適用條件與支持證據提供給凍結 VLM。
  - **經驗指導執行、執行修訂經驗：** VLM 判斷過往經驗對當前場景的適用性並在必要時採取新量測以調整動作，隨後將動作結果回饋給記憶代理修訂記憶庫。
  - **基準與實機成效：** RoboDojo 平均成功率達 **56.50%**；在保留測試設定（held-out settings）下，固定經驗庫將任務平均成功率自 **27.3% 提升至 35.5%**；Franka 實機測試顯示後續成功嘗試所需控制決策數更少，並具跨任務與跨機構複用能力。
- **研究判讀與限制：** 屬於無需重新微調骨幹的跨回合長期記憶與失敗學習框架，與 `Glancer`（單回合即時偵測）具高度互補性；記憶庫長期擴張後的檢索衝突與過期條件清理仍須工程驗證。
- **技術標籤：** `預印本` `模型長時間記憶` `任務失敗恢復` `經驗累積` `凍結VLM` `跨任務複用`

---

## 四、官方技術發布與產業新聞

> 本節明確區分為 **官方技術發布／企業新聞**（非同儕審查論文）。

### 16. 【本週增量官方發布】Physical Intelligence 發布 π₁（*π₁: Expanding the Horizon of Physical Autonomy*）

- **類型與狀態：** 官方技術發布（商業閉源基礎模型，無公開同儕審查錄用資訊；權重未開源，透過 Pi API Beta 提供合作夥伴存取）。
- **來源與日期：** [Physical Intelligence 官方部落格](https://www.pi.website/blog/pi1)、[官方技術報告 PDF](https://pi.website/download/pi1.pdf)，**2026-12-16**。（註：`pi.website` 對自動抓取回傳 HTTP 429，以下架構與評測數據係由檢索索引交叉核對官方摘要頁與多家科技媒體報導，未直接解析 PDF 原始附表。）
- **中文摘要：** Physical Intelligence 發布新一代機器人基礎模型 π₁，從過去「在既有 VLM 上疊加動作控制層（如 π₀、π₀.₇）」轉向「動作原生多模態預訓練」，將機器人動作與影像、影片、文字並列為第一級模態，主打長時序多步驟推理與靈巧操作。
- **技術重點：**
  - **動作原生 MoT 架構與客製視覺編碼器：** 結合 8B 語言骨幹與自頭訓練、支援可變解析度（NaViT 風格）的 **ViT-g/16 視覺編碼器**，採 Mixture-of-Transformers 設計，包含高層視覺語言骨幹、以 Flow Matching 生成連續動作與未來影片影格的「生成專家」，以及支援強化學習評分的「價值專家」。
  - **長時序「任務時間跨度」評測：** 借鏡 METR 時間跨度方法，以專家遙操作耗時衡量模型維持 50% 以上累計進度的自主執行長度；於 300+ 項程序化生成之複雜未見指令（逾 10,000 回合、600 小時評測）中，π₁ 達 **6 分 53 秒**，遠高於 π₀.₇（39 秒）與 π₀.₅（8 秒）。
  - **展示場景與跨機構遷移：** 涵蓋多步驟備餐、依偏好分揀與整理衣物、拆解整理雜貨及電子線束組裝，並展示對 FANUC、Dexmate 等預訓練未見機械臂之零樣本遷移。
- **部署判讀：** 展現動作原生預訓練與「生成動作＋未來影片＋價值評估」統一骨幹對長時序任務跨度的數量級推進；但模型為封閉 API 服務，企業端於倉儲／逆物流實測的延遲、單件成本、失敗恢復率與資料主權條件均尚未公開驗證。
- **技術標籤：** `官方技術發布` `動作原生預訓練` `視覺編碼器` `ViT-g/16` `Flow Matching` `長時序任務` `多專家架構`

### 17. 【半年內官方新聞補收】Kawasaki Robotics × Dexterity 擴大倉儲物流合作（RL030N 8-DoF 雙臂平台＋Foresight World Model）

- **類型與狀態：** 官方企業新聞（**2026-06-23** 發布，位於近半年 2026-06-17 至 2026-12-17 範圍內，先前歷次報告未收錄，屬半年內補收而非本週新聞）。
- **來源與日期：** [Kawasaki Robotics 官網](https://kawasakirobotics.com)、[Dexterity 官網](https://www.dexterity.ai)，官方聯合公告日期 **2026-06-23**（RL030N 平台前於 2026-06-16 Automate 2026 首次亮相）。（註：因企業官網防爬限制未能直接擷取單篇新聞稿全文深層連結，本文僅連結官網並依據檢索索引整理可交叉確認之事實，未引用未經證實的產線 ROI 數字。）
- **中文摘要：** Kawasaki Robotics 與 Physical AI 企業 Dexterity 宣布擴大合作，將雙方共同開發的工業級 **RL030N 8 自由度（8-DoF）機械臂平台**整合至 Dexterity 的雙臂超級人形機器人 **Mech** 與包含 **Foresight World Model** 的完整軟體堆疊，鎖定高吞吐倉儲物流貨櫃裝卸等複雜場域。
- **技術重點：**
  - **工業級 8-DoF 雙臂硬體與開放控制介面：** RL030N 針對狹窄與動態貨櫃環境提供額外自由度、輕量化結構與工業可靠度，並透過 Kawasaki 開放即時控制 API（KRNX）對接外部 AI 軟體與 ROS／排程系統。
  - **物理一致性世界模型落地倉儲：** 以 Dexterity 專有 **Foresight World Model** 進行 4D 裝箱與貨牆穩定度即時推理規劃（產業報導指稱規劃推論低於 400 ms），因應變形、滑動或尺寸不一的紙箱變化。
- **部署判讀：** 與先前已收錄的 Sereact（歐洲服飾退貨雙臂線）形成對照：前者聚焦柔性服飾逆物流，本案聚焦高負載、剛性／半剛性紙箱貨櫃裝卸之世界模型落地；實際長期稼動率、人工介入率與跨站點量產數量仍待後續公開披露。
- **技術標籤：** `官方新聞` `物流與倉儲` `雙臂協作` `world model` `8-DoF機械臂` `貨櫃裝卸`

---

## 五、LaWAM 狀態複查與研究判讀

### 1. 既有 LaWAM 狀態複查（截至 2026-12-17）

- **arXiv 版本無更新：** 直接查核 [arXiv:2606.15768](https://arxiv.org/abs/2606.15768) 原頁，最新提交仍為 **v2（2026-10-25 02:54:12 UTC）**，Comments 標示 **Accepted at CoRL 2026**，目前無 v3 版本。
- **專案頁 2026 年 12 月動態：** 直接查核 [LaWAM 專案頁](https://rlinf.github.io/LaWAM/)，News 區於 **2026 年 12 月**更新指出：LaWAM 在 2026 年發表的 10,308 篇機器人學習論文中，為僅 45 篇達成 100+ Semantic Scholar 引用之論文之一（前 0.44%，屬專案頁自報引用里程碑；既有的 CoRL 2026 錄用、程式碼與 checkpoints 已於前期報告收錄，本次不重複計為新釋出）。
- **路線演進觀察：** 本週與 12 月上旬密集出現 `Φ-WAM`（控制相關潛在轉換＋殘差閘門）、`DAWN`（世界模型蒸餾至無世界模型部署）與 `LAXE`（WAM 轉作跨機構統一潛在動作解碼器），顯示「避開昂貴像素重建、以緊湊潛在或幾何表徵驅動控制」已成為 2026 年底 WAM 的主流分支。

### 2. 技術介面對照與物流／逆物流切入點

| 研究焦點 | 本次對應來源 | 對物流／逆物流的研究切入點 | 尚待驗證之關鍵缺口 |
|---|---|---|---|
| **失敗偵測、重試與跨回合記憶** | `Glancer`、`SnowBall`、`RoboTouch` | 拆袋／驗貨異常即時中斷與重新執行；跨班次累積難纏 SKU 處理經驗；觸覺異常自動降級 | 恢復技能庫覆蓋度；多 SKU 長期記憶庫衝突與清理；異常停機對節拍的影響 |
| **WAM 推論效率與部署架構** | `DAWN`、`RoboWorld4D`、`Steer-S1` | 依作業節拍選擇「零世界模型蒸餾部署」、「10 Hz 3D 目標流」或「外部 VLM 引導 WAM」 | 柔性包裝／衣物之非剛體預測；VLM 高層錯誤規劃向底層傳播的防呆機制 |
| **LaWAM 延伸與潛在動作空間** | `Φ-WAM`、`LAXE`、`ScaleMore` | 過濾倉儲光照／背景雜訊；用單一共享潛在空間整合多廠牌手臂與人手示範影片 | 強遮擋與深料箱堆疊下之潛在表徵失真；高自由度精細接觸壓縮損耗 |
| **Action Decoder 與幾何泛化** | `GeoAct`、`INSIDE` | 應對輸送帶／工作台目標偏移；跨不同世代雙臂工作站快速適配動力學差異 | 產線震動造成相機外參漂移；跨機構系統辨識於接觸負載劇變時之穩定性 |
| **靈巧手、觸覺與多模態路由** | `DexMem`、`TouchCompass`、`TouchWAM`、`AM-TEC` | 處理易滑／易損退貨件之接觸感知與多指操作；避免觸覺雜訊拖累視覺策略 | 觸覺計數與物件身份追蹤（絕對成功率仍低）；觸覺感測器工業磨耗壽命 |
| **商業系統與長時序標竿** | `π₁`（官方）、`Kawasaki × Dexterity` | 評估動作原生長時序模型與工業 8-DoF＋世界模型在真實作業的節拍與泛化上限 | 商業黑盒模型的延遲、誤判率、人工介入率、WMS 整合與單件經濟性 |

> **判讀說明：** 上表之物流／逆物流切入點係本報告針對研究介面所作的工程分析；除 `Kawasaki × Dexterity` 外，多數論文並未直接於真實逆物流產線驗證。若要建構具「失敗恢復＋觸覺穩健」的雙臂實驗基線，建議優先串聯 **`Glancer` 類高頻線上異常裁判＋`Φ-WAM`／`DAWN` 輕量預測控制＋`RoboTouch` 故障注入測試**，並同步量測全流程成功率、異常恢復耗時與感測退化後的降級表現。

---

## 六、檢索與查核說明

- **去重依據：** 已比對 `Harrysome/Paper-following` 儲存庫 `reports/` 全部 7 份歷史報告（`2026-10-19`、`2026-10-26`、`2026-11-09`、`2026-11-16`、`2026-11-30`、`2026-12-07`、`2026-12-14`）及本機工作區檔案，確認本次 15 篇 arXiv 文獻與 2 則官方新聞均未重複收錄；已排除先前已涵蓋之 Sereact × CEVA／Zalando／MS Direct、Nomagic 舊報導及既有 LaWAM 重複項目。
- **一級來源核實：** 全部 15 篇收錄論文及 `LaWAM（2606.15768）` 均已直接下載 `arxiv.org/abs/<id>` 原頁，逐篇核對精確標題、作者、UTC 提交與修訂時間戳、Comments（錄用聲明／專案頁／開源連結）及摘要原文；`LaWAM` 專案頁亦已直接檢視原頁文字。
- **查核邊界與信心評估：**
  - **高信心（直接核實一級原頁）：** 15 篇 arXiv 論文之編號、版本、UTC 時間、作者、摘要數據與錄用聲明狀態，以及 `LaWAM`（`2606.15768v2`）與專案頁 2026 年 12 月引用公告。
  - **中信心（受限於目標站點 HTTP 429／防爬，未直接解析原文全文）：** `Physical Intelligence π₁`（2026-12-16）與 `Kawasaki Robotics × Dexterity`（2026-06-23）係經多筆檢索來源交叉核對官方摘要與報導；`AM-TEC` 之 AAAI 2027 錄用係依作者 arXiv Comments 聲明，未另行查核 AAAI 正式論文集。
- **比較限制：** 不同論文在 LIBERO、LIBERO-Plus、RoboTwin 2.0、DexJoCo、RoboDojo 與自建實機任務上的骨幹規模、訓練資料量、評估設定與成功定義並不一致，本文數據僅呈現原論文相對其對照基線之結果，不作跨論文直接排行。
