# 近期 LaWAM、LAS、World Model 與 VLA 文獻整理（2026-11-09）

## 執行摘要

- **檢索區間**：最近半年（2026-05-09 至 2026-11-09）；本期採增量整理，重點是上次報告後、亦即 **2026-11-02 之後**的新稿、版本狀態、程式碼與部署消息。
- **本期新增**：12 篇預印本、1 篇已獲 CoRL 2026 workshop oral 接受的預印本、1 則官方物流消息；另列 1 則撤稿警示。
- **去重原則**：未重複收錄截至 2026-11-02 已整理的 LaWAM、WAM survey、RotVLA、LARA、FastVLA、EvoMem-VLA、BATON、Prime W0、RoboSeed、CoRE-VLA、Sereact／Zalando 退貨部署等內容，除非狀態有實質變化。
- **名詞範圍**：本報告將 LAS 解讀為 **Latent Action Space／Latent Action**；`action decoder` 與 `action head` 均納入。
- **本期最值得追蹤的三條線**：
  1. **控制導向 latent world model**：La-JEPA 顯示未來特徵預測可只在訓練時使用，推論僅輸出 action，且 JEPA feature 優於 video-VAE latent。
  2. **action interface 重構**：Concertina 將連續 action token 直接放入 diffusion VLM backbone；Latent RL Prior 則把 RL 控制知識封裝在可跨手臂共享的 frozen action decoder。
  3. **長時序可靠性**：PrimeSim 用 fast-video／slow-memory 維持長 rollout；RoboARCade 測試記憶與 in-context adaptation；VLA-Tug 與 OopsieRecover分別處理失敗預警與少樣本修正。

## 一、預印本（arXiv；尚未視為正式期刊／主會議論文）

### 1. PrimeSim: A Generalist World Model Simulator from Large-Scale Cross-Embodiment Demonstrations

- **文件**：[arXiv:2611.04870](https://arxiv.org/abs/2611.04870)｜2026-11-03｜預印本
- **中文摘要**：PrimeSim 是 action-conditioned、多視角 robot world model，從預訓練 video generator 出發，以 22 種平台、30,110 小時機器人示範進行中期訓練。它要解決的不只是影像逼真度，而是動作遵循、多視角一致性與長時序 rollout 的可用性。
- **技術重點**：
  - 統一 cross-embodiment action representation，並以 frame-aligned dual-path conditioning 強化 action-frame 對應。
  - 以 view-aware interleaved attention 顯式編碼 camera identity，維持多視角一致性。
  - `fast-video, slow-memory`、self-rollout training 與 hierarchical temporal memory 抑制長 rollout 誤差累積。
  - 報告 10.1 FPS，對未見平台僅需 100–200 個 gradient steps；作者聲稱已釋出 weights、inference code 與 training code。
- **技術標籤**：`world model` `cross-embodiment` `action conditioning` `hierarchical memory` `long-horizon` `multiview`

### 2. Spatial-UMI-Dream: Scaling World Action Models with Metric Geometry for UMI Manipulation

- **文件**：[arXiv:2611.07229](https://arxiv.org/abs/2611.07229)｜2026-11-04｜預印本
- **中文摘要**：此工作以 605 小時 RGB-D UMI 資料預訓練 5B spatial WAM，同時預測 future RGB、與 fisheye 對齊的 metric depth 及 actions，目的在解除近距離腕部相機中「相機移動／物體移動」的糾纏。
- **技術重點**：
  - world-only adaptation 後再 joint world-action learning。
  - 雙夾爪 RGB-D representation 將尺度與空間關係明確化，與雙臂操作資料收集高度相關。
  - 新增 RoboTwin-UMI 20 任務基準，分離環境變化與 embodiment shift。
  - 報告 in-domain 79.10%、環境加 embodiment 聯合位移 72.15%，六項實機任務平均 85.0%。
- **技術標籤**：`WAM` `UMI` `RGB-D` `metric geometry` `dual-gripper` `embodiment transfer`

### 3. La-JEPA: Compact Robot Policies with Latent World Modeling

- **文件**：[arXiv:2611.08156](https://arxiv.org/abs/2611.08156)｜2026-11-05｜預印本；arXiv 頁面附程式碼連結
- **中文摘要**：La-JEPA 不沿用大型 video generator 或 VLM 作為 policy backbone，而是在 V-JEPA 2.1 feature space 中從頭訓練較小的 policy transformer。訓練時聯合預測 future features 與 actions，推論時只產生 actions。
- **技術重點**：
  - 可視為更貼近 LaWAM／Fast-WAM 路線的控制導向 latent world model。
  - 設計實驗顯示 JEPA feature 對 OOD 的效果優於 video-VAE latent。
  - 即使推論時不生成未來，訓練期的 future-prediction 設計仍顯著影響 policy。
  - 作者同時修正 LIBERO-Plus evaluator 的 instruction corruption，重新評估多個 baseline，值得後續比較時採用。
- **技術標籤**：`latent world model` `JEPA` `future feature prediction` `Fast-WAM` `action-only inference` `visual encoder`

### 4. Concertina: Embodying Manipulation and Cognition in One Diffusion Vision-Language Model

- **文件**：[arXiv:2611.07513](https://arxiv.org/abs/2611.07513)｜2026-11-05｜預印本；[程式碼](https://github.com/lose4578/Concertina)／模型連結見 arXiv 頁面
- **中文摘要**：Concertina 反對把 action expert 外掛在 VLM 之外，改將連續 trajectory representation、blockwise generation 與實體座標監督放在同一個 diffusion VLM backbone 的參數路徑上。
- **技術重點**：
  - 每個 control timestep 由一個 continuous latent action token 表示。
  - 不需要獨立 action generator layer；active action projection 僅佔 4.46B 模型的 0.21%，相較代表性 continuous VLA 的 action expert 約佔 16.5%–35.1%。
  - Action Interface Audit 顯示跨時間 trajectory coupling 形成於 backbone 中後層，而非 action interface 本身。
  - 報告 LIBERO 98.15%、LIBERO-Plus 85.9%，CALVIN ABC-D 平均完成鏈長 4.142。
- **技術標籤**：`VLA` `diffusion VLM` `latent action token` `action head` `action interface` `continuous control`

### 5. Latent RL Priors for Data-Efficient Dexterous Manipulation

- **文件**：[arXiv:2611.08458](https://arxiv.org/abs/2611.08458)｜2026-11-05｜預印本
- **中文摘要**：此方法先用大規模模擬 RL rollout 蒸餾出 flow-matching action decoder，再凍結 decoder，只訓練視覺介面把影像映射到 latent task context。目標是以少量視覺示範重用 RL 學到的接觸與精細控制知識。
- **技術重點**：
  - action decoder 以 proprioception 與 latent task context 為條件，視覺端不需 privileged label 或 latent target。
  - 同一 decoder 可跨左右手共享，只需學習協調的雙臂 visual contexts。
  - 在 door lifting 與 bimanual assembly 上，分別以 10 倍與 5 倍更少示範超越 full-data baseline。
  - decoder representation 中的 contact-force information 更具線性可讀性，顯示 RL 控制先驗被保留。
- **技術標籤**：`action decoder` `flow matching` `latent task context` `bimanual` `RL prior` `low-data`

### 6. SLA: Scaling Spatial-Language-Action Model via Continual Pre-training

- **文件**：[arXiv:2611.08373](https://arxiv.org/abs/2611.08373)｜2026-11-05｜預印本；arXiv 頁面附 project／GitHub
- **中文摘要**：SLA 從 π0.5 policy 初始化，在 continual pre-training 階段將中間視覺 embedding 對齊 frozen 3D perception model 的空間表徵，使空間能力不只在下游 task-specific adaptation 才加入。
- **技術重點**：
  - feature-dependent gates 自多個 VLA layer 聚合 visual embeddings 接受空間監督。
  - teacher 可利用不完整的 depth 與 camera calibration，適配異質資料來源。
  - probabilistic state dropout 迫使模型依賴視覺線索，降低對示範軌跡的過擬合。
  - 所有輔助元件只在訓練時使用，不改原始 VLA 推論架構。
- **技術標籤**：`VLA` `visual encoder` `3D representation` `continual pre-training` `spatial alignment` `π0.5`

### 7. T3R: Training-Free Two-Stage Token Refinement Towards Efficient and Robust VLA Models

- **文件**：[arXiv:2611.08413](https://arxiv.org/abs/2611.08413)｜2026-11-05｜預印本
- **中文摘要**：T3R 是不需再訓練的 VLA 視覺 token 精簡方法：先用 segmentation 移除無關 patch，再用 saliency 將 attention 偏向動作關鍵區域與語言指令。
- **技術重點**：
  - 在 LIBERO-Spatial 刪除 85% scene-camera tokens，成功率幾乎不降。
  - OOD object placement 下最高提升 7 個百分點；高解析度 LLM forward 最多 3.3 倍加速。
  - 多相機場景獲益最大，適合雙臂與物流工作站的多視角視覺管線。
- **技術標籤**：`visual token pruning` `attention` `visual encoder` `multi-camera` `efficient VLA` `OOD robustness`

### 8. Failure Prediction and Classification in VLA Models via Calibrated Latent Probing（VLA-Tug）

- **文件**：[arXiv:2611.08425](https://arxiv.org/abs/2611.08425)｜2026-11-05｜預印本；程式碼、影片及 3,180 段標註 episode 已連結
- **中文摘要**：VLA-Tug 在 VLA backbone 的 latent layers 上訓練輕量 probe，用於執行中提前預測與分類失敗，並校準 missed-detection 與 false-alarm bounds。
- **技術重點**：
  - 對 pre-failure trajectory segment 加監督，在相同 false-positive rate 下，early detection 最多提升 30%。
  - 未見任務分布位移下，統計界限最多在 86% runs 仍有效，baseline 最高僅 21%。
  - 除失敗機率外還輸出 failure mode，為物流現場的 fallback、人工接管與 fault recovery 提供 action signal。
- **技術標籤**：`latent probe` `failure prediction` `runtime monitor` `calibration` `VLA safety` `deployment`

### 9. RoboARCade: Benchmarking Agentic Robot Control

- **文件**：[arXiv:2611.08209](https://arxiv.org/abs/2611.08209)｜2026-11-05｜預印本；程式碼、影片與完整 traces 已公開
- **中文摘要**：RoboARCade 用三種 embodiment 的長時序 manipulation tasks，測試 agent 直接作為 robot policy 時的 in-context adaptation、memory、reasoning 與精細控制。
- **技術重點**：
  - 失敗主因多為策略選擇不佳或執行不精確，而非看不懂場景。
  - agent 在 24%–39% 子任務中會錯誤宣稱成功，說明 progress／success verifier 是長時序系統的必要元件。
  - 單一成功 demonstration 放入 context，可在五任務子集把分數由 53.5% 提至 73.0%。
- **技術標籤**：`long-horizon` `memory` `in-context learning` `agentic control` `benchmark` `self-evaluation`

### 10. OopsieRecover: Learning Transferable VLA Corrections from Semantic Interventions

- **文件**：[arXiv:2611.08462](https://arxiv.org/abs/2611.08462)｜2026-11-05｜預印本
- **中文摘要**：OopsieRecover 從少量 corrective demonstrations 反推修正意圖，將其編碼為 dense spatial representation 與 conditional costs，讓 correction 能泛化到新物體、姿態、場景與相關任務。
- **技術重點**：
  - 把「失敗原因／何時不應做某動作」變成可轉移語意，而非只記住失敗畫面與對應 action。
  - 可補足長時序任務的 local recovery；對退貨、揀選與包裝中高變異例外尤其相關。
  - 目前只報告六項任務與少量修正示範，尚需更長鏈任務及現場 throughput 驗證。
- **技術標籤**：`VLA recovery` `corrective demonstration` `semantic intervention` `spatial cost` `long-horizon`

### 11. CRISP: Constraint-Resolved Interactions between Subsystems for Predictive Whole-Body Cooperation

- **文件**：[arXiv:2611.07268](https://arxiv.org/abs/2611.07268)｜2026-11-05｜預印本
- **中文摘要**：CRISP 把 humanoid 拆成 torso、雙臂與下肢等動態子系統，用 holonomic constraints 表示肩部連結與雙手形成的 closed kinematic chain，再以 NMPC 聯合最佳化動態交互力。
- **技術重點**：
  - 同時最佳化 subsystem state trajectories、arm torques、ground reaction forces 與 interaction wrenches。
  - 在 Unitree G1 進行硬體實驗，展示雙臂協作軌跡追蹤及 whole-body stability。
  - 雖非 VLA，本工作提供雙臂 VLA action head 之下可用的 model-based whole-body execution layer。
- **技術標籤**：`dual-arm cooperation` `bimanual` `NMPC` `whole-body control` `interaction wrench` `Unitree G1`

### 12. MABEL: An Open Anthropomorphic Mobile Bimanual Platform for Teleoperation and Learning

- **文件**：[arXiv:2611.04083](https://arxiv.org/abs/2611.04083)｜2026-11-02（UTC；上次執行後公開）｜預印本
- **中文摘要**：MABEL 是開源、56-DoF、可移動的擬人雙臂平台，材料成本約 8,100 美元，整合雙 7-DoF arms、雙 17-DoF hands、升降／俯仰 torso、3-DoF neck 與全向底盤。
- **技術重點**：
  - Apple Vision Pro 提供免手持控制器的 head／hand tracking，平均 glass-to-glass stereo latency 137 ms。
  - head 與 torso 相較固定相機約擴大三倍模型化視野。
  - 展示從 teleoperation 資料收集到 imitation policy deployment 的端到端管線，可作為物流雙臂研究的低成本 embodiment。
- **技術標籤**：`mobile bimanual` `teleoperation` `imitation learning` `open hardware` `active perception` `data collection`

## 二、已接受／正式發表狀態

### H2RB: Human-to-Robot Transfer via Bridging Representation and Action Space in VLAs

- **文件**：[arXiv:2611.04391](https://arxiv.org/abs/2611.04391)｜2026-11-03
- **狀態**：**Accepted for Oral Presentation at the CoRL 2026 Workshop on Scaling H2R**。這是 workshop oral 接受，不等同 CoRL 主會議 archival paper 或期刊論文。
- **中文摘要**：H2RB 以 geometry-anchored alignment 對齊人類與機器人視覺表示，並用 decoupled-decoder tokenizer 共享 action latent，但不強迫兩個 embodiment 使用同一套 action mapping。
- **技術重點**：
  - 使用未配對 human／robot demonstrations 共同訓練。
  - object transfer 分數由 8.0 升至 51.8，skill transfer 達 62.7；物體擺位 OOD 由 6.0 升至 45.3。
  - 對 LAS 的啟示是：可共享 latent action semantics，同時保留 embodiment-specific decoder。
- **技術標籤**：`human-to-robot` `latent action` `decoupled decoder` `representation alignment` `cross-embodiment` `CoRL workshop`

> **本期正式期刊／主會議新錄用**：除上述 workshop oral 外，未找到可由官方來源確認、且在 2026-11-02 後新增的正式期刊或主會議錄用資訊。

## 三、官方新聞／部署消息

### ID Logistics × Terra Robotics：德國物流中心 humanoid 現場試點

- **官方文件**：[ID Logistics 官方新聞稿（PDF）](https://www.id-logistics.com/media/2026/11/PR-ID-Logistics-Humanoid-Robots-Germany.pdf)｜官方網站列示日期 2026-11-04
- **中文摘要**：雙方自 2026-11-01 起建立策略合作，已用兩台 Unitree G1 EDU6 在 Griesheim 與 Löhne 並行開發包材分揀展示；接下來六個月內將在德國一處 ID Logistics 據點進行真實營運條件 pilot。
- **技術／營運重點**：
  - 目前機器人能區分紙箱與 mailer bags，並用具觸覺感測的五指手將其分類至 shipping boxes。
  - 將先評估 4–5 個情境，再決定任務與 robot model；候選廠牌包含 UBTECH 與 Unitree。
  - 潛在流程包含 order picking、sorting、packing 與其他 value-added services。
  - **重要界線**：這是已完成 demo 後的試點計畫，尚非規模化生產部署；官方未公布 throughput、錯誤率、人工介入率、TCO 或 ROI。
- **與逆物流的關係**：此案目前偏一般包材／貨物流分類，並非完整退貨逆物流鏈。仍需觀察是否涵蓋拆包、品檢、分級、再包裝與異常升級。
- **技術標籤**：`logistics` `warehouse` `humanoid` `sorting` `tactile hand` `pilot deployment`

## 四、版本／撤稿警示

### JADE: Vision-Language Models Are Joint Denoisers in Robotic Action Generation

- **文件**：[arXiv:2611.01215](https://arxiv.org/abs/2611.01215)
- **狀態變更**：v1 於 2026-10-31 提交；v2 在 **2026-11-05 撤稿**，arXiv 註明原因為 `formatting error`，目前沒有 PDF。
- **處理方式**：概念上與 joint VLM/action-expert denoising、structured action latent 和雙臂任務相關，但在作者重新上傳有效版本前，不應把其實驗數字當作可核驗證據或正式收錄成果。
- **技術標籤**：`withdrawn` `joint denoising` `action expert` `structured action latent` `bimanual VLA`

## 五、技術整合觀察

1. **LaWAM／WAM 的核心正由 pixel future 轉向 control-relevant latent future**：La-JEPA 直接比較 JEPA feature 與 video-VAE latent；Spatial-UMI-Dream 則補入 metric depth；PrimeSim 仍生成影像，但把長時序 memory 與 action fidelity 放在首位。
2. **action head 不再只有「離散 token 或外掛 diffusion expert」二選一**：Concertina 把 action token 內生到 backbone；Latent RL Prior 將 action decoder 當成可凍結、可跨手臂共享的控制知識；H2RB 採共享 latent、分離 embodiment decoder。
3. **視覺編碼器開始同時追求空間性、效率與可監測性**：SLA 在 continual pre-training 對齊 3D teacher；T3R 動態精簡 tokens；VLA-Tug 直接從 latent layer 擷取可校準的失敗訊號。
4. **長時序問題被拆成三層**：world model 的 temporal memory（PrimeSim）、agent 的 episodic／in-context memory（RoboARCade）、以及執行中失敗偵測與修正（VLA-Tug、OopsieRecover）。單純延長 context window 已不足以涵蓋這三層。
5. **雙臂研究正在形成上下層分工**：上層由 latent action／WAM 或 VLA 產生意圖與 action chunk；下層由 CRISP 類 model-based controller 保證交互力與 whole-body constraint。這對物流搬運、雙手拆包與協同裝配比純端到端控制更實際。
6. **逆物流仍是研究缺口**：本期物流消息證明 humanoid sorting 正走向場域 pilot，但尚未出現涵蓋「退貨拆包→辨識→品檢→分級→再包裝／報廢→異常交接」完整長鏈、並公開可靠度與經濟指標的 benchmark 或正式論文。

## 六、下次追蹤清單

- JADE 是否重新上傳有效版本，以及是否保留原先雙臂與 RoboDojo 結果。
- PrimeSim 的 weights／training code 實際可用性、license 與硬體需求。
- La-JEPA、Concertina、SLA 的程式碼是否可完整重現 benchmark，特別是 LIBERO-Plus evaluator 修正。
- CoRL 2026（2026-11-09 至 11-12）期間是否新增正式錄用、camera-ready、talk video 或 code release。
- ID Logistics／Terra Robotics 是否公布 pilot 任務、驗收標準、throughput、failure／intervention rate 與部署成本。
- 是否出現真正針對 reverse logistics 的多階段雙臂 benchmark 或公開資料集。

## 來源與驗證說明

- 學術狀態與日期以各 arXiv abstract／submission history 為準；workshop 接受狀態以 arXiv comments 為準。
- 物流消息以 ID Logistics 官方新聞稿為主，未將二手媒體報導當成官方部署證據。
- 報告僅摘要來源宣稱；成功率與效能數據尚未經本次整理者獨立重現。
- 本期未找到 2026-11-02 後 LaWAM 原論文的正式錄用或重要版本更新，因此未重複收錄。
