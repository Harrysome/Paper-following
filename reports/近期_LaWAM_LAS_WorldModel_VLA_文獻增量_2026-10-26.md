# 近期 LaWAM／LAS／World Model／VLA 文獻整理（2026-10-26 增量）

## 範圍與名詞

- **檢索時間窗**：2026-04-26 至 2026-10-26。
- **本次增量**：優先收錄上次執行（2026-10-19）後公開的新論文與產業消息；不重複上一版 15 項基準清單。
- **LAS**：依研究脈絡解讀為 *Latent Action Space*／*Latent Action Model*。
- **action decorer**：視為拼字誤差，以下統一寫作 **action decoder**。
- **來源性質**：除特別註明外皆為 arXiv 預印本，尚不等同正式同儕審查期刊論文；新聞項目優先採用廠商官方發布。

## 一頁結論

1. **WAM 正從「預測影像」轉為「預測可控制的世界狀態」**：SkeLAM 將 latent action 拆成骨架運動與殘差動態；UniFlowWAM 把 3D scene flow 升格為與 vision/action 並列的模態；CW-WAM 再納入力與接觸歷史。
2. **長時序瓶頸已從單純規劃延伸到執行監控與記憶選擇**：WholeBodyMem 強調「保留正確關鍵幀」；Progress Probes 與 Echo 則分別從內部表徵與 action chunk 直接判斷進度、成功與失敗。
3. **雙臂協作形成兩條路線**：一條由 human video 學習 3D/接觸先驗（DONIC、SpatialDex），另一條用 world model 推斷柔性物體的隱藏形狀與材質，再規劃雙臂動作。
4. **逆物流不再只是研究假設**：Sereact Cortex VLA 已在 Zalando／CEVA 的歐洲物流中心處理退貨，且官方稱已有數百台 UR 機器人以雙臂系統部署。

## 快速索引

| 類別 | 文件 | 日期 | 最相關關鍵字 |
|---|---|---:|---|
| WAM / latent action | SkeLAM | 2026-10-22 | LAS、latent space、action adapter、world model |
| WAM / 4D geometry | UniFlowWAM | 2026-10-22 | world model、3D flow、action head、視覺編碼 |
| WAM / action decoder | FRED | 2026-10-21 | action decoder、future representation、長時序 |
| Agentic WAM | AW-0 | 2026-10-21 | 長時序、技能記憶、雙臂、規劃 |
| Force-aware WAM | CW-WAM | 2026-10-21 | 接觸力、長期記憶、action chunk |
| VLA monitor | Progress Probes | 2026-10-22 | 長時序、失敗偵測、內部 latent |
| VLA status head | Echo | 2026-10-22 | action head、停止／失敗訊號、復原 |
| 視覺路由 | FocusVLA | 2026-10-22 | 視覺編碼器、多視角、future intent |
| 長期記憶 | WholeBodyMem | 2026-10-22 | 模型長時間記憶、關鍵幀、VLA |
| 長時序 RL | AtomicRL | 2026-10-21 | 長時序任務、子任務、credit assignment |
| 雙臂 world model | Soft-Object World Model | 2026-10-22 | 雙臂協作、latent material、柔性物體 |
| 雙臂模仿 | DONIC | 2026-10-21 | 雙臂協作、接觸、human demonstration |
| 雙臂 visuomotor | SpatialDex | 2026-10-21 | 3D 視覺編碼、雙臂、human video |
| Whole-body VLA | HAF-VLA | 2026-10-19 | hierarchical action head、雙臂、長時序 |
| 執行監督 | FastHarness | 2026-10-22 | episodic experience、復原、VLA |
| 產業部署 | Sereact × Teradyne | 2026-10-21 | 物流、逆物流、雙臂、VLA |

## 論文詳目

### 1. Skeleton-Grounded Latent Action Model for Robot World Models（SkeLAM）

- **連結**：[arXiv 2610.31474](https://arxiv.org/abs/2610.31474)
- **摘要**：傳統 latent action 由影像重建學得，容易把機器人運動、物體反應與背景變化混在同一潛在向量。SkeLAM 將 latent action 拆成由機器人骨架監督的運動學分量，以及保留其餘視覺動態的 residual 分量；再用輕量 adapter 把真實 robot action 映射進運動學空間。
- **技術重點**：DROID 上相較 DreamDojo，end-effector ADE 降低 19.5%，LPIPS 降低 11.1%；亦展示 zero-shot human-to-robot motion transfer。
- **標籤**：`#LaWAM` `#LAS` `#latent-action` `#world-model` `#action-adapter` `#cross-embodiment`

### 2. UniFlowWAM: A Unified World-Action Model with Visual Semantics and 4D Geometry

- **連結**：[arXiv 2610.30991](https://arxiv.org/abs/2610.30991)
- **摘要**：把 3D scene flow 視為與 vision、action 同等的一級模態，而不是外掛模組或附加 head。三個 diffusion-transformer experts 透過 joint attention 交換資訊，單一模型可同時扮演 policy、forward/inverse dynamics，以及 future visual feature／3D flow predictor。
- **技術重點**：以「target／condition／absent」十種訓練目標配置整合多功能；4D geometry 讓 latent state 更直接描述物體在動作下如何移動。
- **標籤**：`#WAM` `#3D-scene-flow` `#4D-geometry` `#diffusion-transformer` `#action-head` `#visual-semantics`

### 3. Self-Distilling Future Video Representations for World Action Models（FRED）

- **連結**：[arXiv 2610.30320](https://arxiv.org/abs/2610.30320)
- **摘要**：針對「單步去噪取得 future video representation，再交給獨立 action decoder」的高效率 WAM 路線，FRED 用 self-distillation 讓噪聲中的單步未來表徵對齊真實未來觀測特徵，並加入歷史影像作為 temporal context。
- **技術重點**：在 long-horizon、out-of-domain 與 human-to-robot transfer 上增益明顯；僅由 human video 示範、robot training data 未見的任務成功率達 50.0%，對照最佳競品為 19.4%。
- **標籤**：`#WAM` `#action-decoder` `#future-representation` `#self-distillation` `#visual-encoder` `#long-horizon`

### 4. Agentic World Action Models（AW-0）

- **連結**：[arXiv 2610.30136](https://arxiv.org/abs/2610.30136)
- **摘要**：把 code-based planning 與 video/action prediction 合成一個 mixture-of-transformers。程式碼 expert 生成可參數化技能與控制邏輯；video、action experts 生成未來視覺狀態與低階動作，使同一模型能組合技能、預測物理結果並執行。
- **技術重點**：自動將人類與機器人影片標註成對齊程式，並將重複流程濃縮成可重用 skill library；在 RoboTwin 2.0 與實體雙臂任務優於 VLA/WAM baseline。
- **標籤**：`#agentic-WAM` `#code-planning` `#skill-library` `#long-horizon` `#bimanual` `#memory`

### 5. CW-WAM: A Structured Contact-Wrench World Action Model for Force-Sensitive Manipulation

- **連結**：[arXiv 2610.30117](https://arxiv.org/abs/2610.30117)
- **摘要**：聯合預測 video、motion 與 contact wrench；用 pair-causal attention 建模運動—力的依賴，固定長度 wrench memory 保存過去接觸資訊，並把預測力作為 20 Hz admittance controller 的參考。
- **技術重點**：1 mm 間隙方形插銷成功率由 25% 提升至 70%，電源轉接頭插入由 40% 提升至 95%；顯示 WAM 若只有視覺不足以處理高精度接觸任務。
- **標籤**：`#WAM` `#force-control` `#contact-wrench` `#action-chunk` `#long-term-memory` `#insertion`

### 6. Progress Probes P²: Lightweight Runtime Monitoring for VLA Models

- **連結**：[arXiv 2610.31613](https://arxiv.org/abs/2610.31613)
- **摘要**：不另叫大型 VLM 監督，而是在 VLA（π0.5）的內部 activations 上訓練線性 probe 估計任務進度；當實際進度偏離示範的預期進度即標記失敗。
- **技術重點**：模擬與真實任務上，失敗偵測可達到或超過外部 VLM monitor 與需要 failure data 的方法；對物流長流程的異常偵測特別實用。
- **標籤**：`#VLA` `#runtime-monitoring` `#latent-activation` `#failure-detection` `#long-horizon`

### 7. Echo: Coupled Action and Task Status Signal Denoising for VLA Models

- **連結**：[arXiv 2610.31569](https://arxiv.org/abs/2610.31569)
- **摘要**：將 stop 與 failure 兩個 task-status 訊號直接加進每個 action chunk，與機器人動作共同去噪。狀態訊號比動作更快去噪，讓後續 action generation 能以較乾淨的成功／失敗判斷作條件。
- **技術重點**：不需逐幀進度標註；成功、失敗與 recovery trajectories 提供互補監督，可支持自動停止、復原或重規劃。
- **標籤**：`#VLA` `#action-head` `#action-chunk` `#task-status` `#failure-recovery` `#flow-matching`

### 8. FocusVLA: Future-Intent Guided Dynamic View Routing

- **連結**：[arXiv 2610.31423](https://arxiv.org/abs/2610.31423)；**狀態**：CoRL 2026 接受
- **摘要**：發現多視角 VLA 往往長期偏重 wrist camera，沒有依任務階段切換全域／局部視角。FocusVLA 從歷史動作預測 future interaction intent，再用它動態路由各視角特徵。
- **技術重點**：RoboTwin 2.0 較 π0.5 提升 10.10 個百分點；真實機器人成功率由 71.7% 提升至 85.0%。
- **標籤**：`#VLA` `#visual-encoder` `#multi-view` `#future-intent` `#dynamic-routing` `#CoRL2026`

### 9. Memory before Goal: Role of Pre-History Memory for Humanoid Loco-Manipulation

- **連結**：[arXiv 2610.31166](https://arxiv.org/abs/2610.31166)
- **摘要**：WholeBodyMem 用物件事件選擇 goal 執行前的關鍵幀，並以 object appearance、geometry、time tokens 與 action expert cross-attention。核心不是保存更長影像，而是保存會在走動、轉身或遮蔽後消失的正確證據。
- **技術重點**：HuMeGo 上，模擬成功率由 29.1% 升至 72.6%，實機由 36.7% 升至 88.3%。
- **標籤**：`#VLA` `#long-term-memory` `#keyframe-memory` `#object-tracking` `#humanoid`

### 10. AtomicRL: Atomic Reinforcement Learning for Long-Horizon Robotic Manipulation

- **連結**：[arXiv 2610.30097](https://arxiv.org/abs/2610.30097)
- **摘要**：將長任務切成 atomic subtasks；SAPO 阻止失敗子任務的 TD residual 汙染其他任務邊界，BATE 則依各子任務熟練度把探索集中到瓶頸。
- **技術重點**：LIBERO-LONG 相較 PPO 絕對提升 3.6%／4.0%，CALVIN ABC-D 完整任務最高提升 9.5%；Real2Sim2Real 後實機平均提升 21.3%。
- **標籤**：`#VLA-RL` `#long-horizon` `#subtask` `#credit-assignment` `#Real2Sim2Real`

### 11. In-Context Learning World Models for Robot Dual-Arm Manipulation of Soft Garment

- **連結**：[arXiv 2610.30988](https://arxiv.org/abs/2610.30988)
- **摘要**：以大量模擬柔性物體互動訓練 transformer world model，從可變長度、部分點雲歷史在 context 中推斷隱藏形狀與材質，完成 full-state reconstruction 與 action-conditioned dynamics prediction，再交給 goal-conditioned planner。
- **技術重點**：可跨 robot embodiment、材質參數、衣物類型／形狀與雙臂協調模式泛化，無需針對每種情況更新權重；同時做模擬與真實雙臂摺衣驗證。
- **標籤**：`#world-model` `#bimanual` `#soft-object` `#latent-properties` `#point-cloud` `#in-context-learning`

### 12. DONIC: Generalist Dexterous Bimanual Tracking Control from Human Demonstrations

- **連結**：[arXiv 2610.29997](https://arxiv.org/abs/2610.29997)
- **摘要**：提出 generalist 雙手追蹤器與 BiHOI 資料集（1,575 序列、229 物件）。以 PPO + behavioral cloning 回饋迴圈，把驗證成功的執行重新加入示範；object-centered per-hand reward 依左右手接觸角色監督。
- **技術重點**：單一 checkpoint 不微調，訓練物件的新軌跡成功率 86.79%，未見物件 57.32%，大幅超過既有雙臂 tracking baselines。
- **標籤**：`#bimanual` `#dexterous-control` `#human-demonstration` `#contact-role` `#PPO` `#behavior-cloning`

### 13. SpatialDex: Reconstruction-Augmented Visuomotor Pre-Training of 3D-Grounded Bimanual Dexterity

- **連結**：[arXiv 2610.29716](https://arxiv.org/abs/2610.29716)
- **摘要**：從 RGB-only human video 重建場景幾何與手部運動，把幾何同時當成 policy input 與 prediction target；用 gated residual fusion 把預訓練 VLM token grid 對齊 3D，並預測未來幾何、手腕與手指動作。
- **技術重點**：先以 100 萬段 human-video clips 預訓練，再用少量 robot demos 微調；九個模擬任務提升 16.5 點，六個真實雙臂任務提升 38.3 點。
- **標籤**：`#bimanual` `#3D-grounding` `#visual-encoder` `#human-video` `#future-geometry` `#VLM`

### 14. HAF-VLA: Hierarchical Action Flow for Humanoid VLA Control

- **連結**：[arXiv 2610.26584](https://arxiv.org/abs/2610.26584)
- **摘要**：把高維全身 action generation 分成三個累進 stage：移動與頭部、加入腰部、最後加入雙臂與雙手；前一階段的乾淨動作經 shared action expert 編碼成 KV cache，供下一階段條件化。
- **技術重點**：重用預訓練 VLA 的 vision-language prefix encoder 與 action expert，不需從零訓練；在兩種全尺寸人形機器人、六個真實任務驗證。
- **標籤**：`#VLA` `#hierarchical-action-head` `#flow-matching` `#KV-cache` `#bimanual` `#whole-body`

### 15. FastHarness: Experience-Driven Review Scheduling for VLA Policies

- **連結**：[arXiv 2610.31427](https://arxiv.org/abs/2610.31427)
- **摘要**：以 stage memory 與已審核結果決定何時需要高成本 reviewer；熟悉階段走 fast path，偵測錯誤時切到 recovery path，復原成功後回到一般執行，並保留 failure experience。
- **技術重點**：四個模擬任務中 reviewer token 使用量平均下降 57.2%，每 episode 時間由 85.5 分鐘降至 52.0 分鐘，成功率由 80% 升至 97.19%。
- **標籤**：`#VLA` `#agentic-robotics` `#experience-memory` `#adaptive-supervision` `#failure-recovery`

## 產業新聞

### Sereact × Teradyne Robotics：VLA 進入退貨處理與雙臂量產部署

- **連結**：[Universal Robots 官方新聞稿，2026-10-21](https://www.universal-robots.com/news-and-media/news-center/teradyne-robotics-and-sereact-partner-to-scale-physical-ai-solutions-for-retail-and-logistics/)
- **摘要**：Sereact Cortex VLA 與 Universal Robots／MiR 建立正式合作，將同一 production model 用於退貨、補貨、piece-picking、sortation、kitting、packing 等作業。官方稱雙方已向歐洲客戶現場出貨數百台、以雙臂系統運作的 UR 機器人。
- **逆物流案例**：CEVA Logistics 為 Zalando 在德國 Greven 與波蘭 Świebodzin 的 fulfillment centers 自動處理服飾退貨；物品形狀、方向與包裝高度不一致，正好是 VLA／generalist manipulation 相較傳統固定程式的價值點。
- **技術堆疊**：NVIDIA Isaac Sim 訓練、Cosmos world models、Isaac Lab RL post-training；部署時用 Jetson Thor 做 cell-level 即時推論，DGX Spark 做站點級驗證與更新。
- **標籤**：`#物流` `#逆物流` `#VLA` `#雙臂協作` `#returns-processing` `#production-deployment` `#physical-AI`

## 技術趨勢對照

| 問題 | 近期解法 | 對物流／逆物流的意義 |
|---|---|---|
| Latent action 不可控 | 骨架運動與視覺殘差解耦（SkeLAM） | 可把 human video 的動作先驗映射到不同機器手臂 |
| 純視覺 world state 不足 | 3D flow、contact wrench、future geometry | 處理袋裝、衣物、插接與未知包裝更可靠 |
| 長任務錯誤累積 | 進度 probe、stop/failure head、atomic RL | 能提早停止、復原、重規劃，而非讓整批流程失敗 |
| 記憶成本持續增長 | 物件事件導向關鍵幀、固定長度力記憶 | 保留退貨檢查中的關鍵證據，不必重送完整影像歷史 |
| 多視角沒有真正融合 | future-intent dynamic routing | 在箱內／腕部近景與工作站全景間依階段切換 |
| 雙臂資料稀缺 | human-video 3D 重建、角色化 per-hand reward | 適合拆包、展開衣物、檢查與重新包裝等協作動作 |

## 建議優先閱讀順序

1. **要做 LaWAM／LAS 架構**：SkeLAM → UniFlowWAM → FRED → AW-0。
2. **要做長時序可靠性**：WholeBodyMem → Echo → Progress Probes → AtomicRL。
3. **要做雙臂物流／逆物流**：SpatialDex → DONIC → Soft-Object World Model → Sereact 退貨部署。
4. **要選 action head／decoder 設計**：FRED（future feature + decoder）、Echo（status 與 action joint denoising）、HAF-VLA（hierarchical action flow）。

## 仍然存在的研究缺口

- 直接針對**逆物流完整長流程**（拆包→辨識→瑕疵檢查→分級→重新包裝→異常升級）的公開 benchmark 仍少。
- 現有雙臂論文多聚焦 dexterity、衣物或 humanoid；與 WMS／WES、工單狀態、人工覆核和追溯紀錄的系統整合仍缺少公開評測。
- 建議建立包含「物件身份記憶、歷史檢查證據、左右臂角色、失敗復原、退貨去向決策」的長時序 benchmark，並同時評估 task success、cycle time、人工介入率與錯誤成本。

