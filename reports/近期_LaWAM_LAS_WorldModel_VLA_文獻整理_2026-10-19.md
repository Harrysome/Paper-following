# 近期 LaWAM、LAS、World Model 與 VLA 文獻整理

- **檢索區間**：2026-04-19～2026-10-19（近半年）
- **整理日期**：2026-10-19（Asia/Taipei）
- **涵蓋主題**：LaWAM、latent action space / latent action model（LAS / LAM）、world model、雙臂／多臂協作、VLA、action decoder / action head、視覺編碼器、latent space、物流／倉儲、長時序任務、模型長時間記憶
- **來源原則**：優先採用 arXiv、CVPR Open Access、期刊官網與可追溯的科技新聞；摘要為中文重述，不是原文逐字翻譯。

> 名詞註記：`LAS` 在相關文獻中不是唯一固定縮寫，本報告依上下文將它解讀為 **Latent Action Space**，並同時納入密切相關的 **Latent Action Model（LAM）**。使用者關鍵字中的 `action decorer` 依技術語境按 **action decoder** 處理。

## 一頁結論

1. **LaWAM 的核心價值是把「想像未來」從像素影片搬到視覺特徵空間。** 它以 latent visual subgoal 提供動力學前瞻，同時大幅降低像素式 WAM 的推論延遲。
2. **latent action 正從輔助表徵變成跨 embodiment 的控制介面。** RotVLA、LARA 與系統性實證研究都在處理 latent action 的連續性、物理結構、對齊方式與下游 action head 整合。
3. **長時序的主要瓶頸不是單步技能，而是狀態記憶、子任務銜接與錯誤累積。** τ₀-VLA、EvoMem-VLA 與 BATON 分別從 test-time search、狀態演化記憶、transition-aware memory 切入。
4. **雙臂／多臂協作開始從「共同輸出一串動作」走向結構化分工。** MA-VLA 的 per-arm atomic prompt 與 FurnitureVLA 的 progress prediction，都在降低角色綁定與長序列累積失敗。
5. **倉儲已有早期 VLA 生產部署，但逆物流仍是明顯空白。** 近半年找到倉儲導航資料集及商用揀選部署，卻未找到直接針對退貨辨識、拆包、檢測、分級與再入庫全流程的高相關新論文。

## 快速索引

| 類別 | 文獻／資訊 | 日期 | 最相關關鍵字 |
|---|---|---:|---|
| 核心 | LaWAM | 2026-06-14 | LaWAM、world model、latent space、視覺編碼器 |
| 綜述 | World-Action Models Survey | 2026-09-13 | WAM、VLA、長時序記憶 |
| LAS / LAM | RotVLA | 2026-05-13 | latent action、action head、跨 embodiment |
| LAS / LAM | LARA | 2026-06-05 | 表徵對齊、forward dynamics、VLA |
| LAS / LAM | What Matters for Latent Actions | 2026-08-20 | 41 項設計選擇、latent action 評估 |
| 效率 | ElegantVLA | 2026-05-28 | 視覺編碼器、LLM、action head、動態計算 |
| 效率 | FastVLA | 2026-10-15 | 視覺 token 壓縮、低延遲 |
| 雙臂綜述 | VLA Models for UAV and Bimanual Manipulation | 2026-05-26 | 雙臂、action representation、flow matching |
| 多臂 | MA-VLA | 2026-08-26 | 多臂協作、atomic action assignment |
| 雙臂長時序 | FurnitureVLA | 2026-07-01 | 雙臂組裝、長時序、進度預測 |
| 長時序規劃 | τ₀-VLA | 2026-08-17 | world-model-guided search、execution memory |
| 長期記憶 | EvoMem-VLA | 2026-10-04 | state-evolution memory、delta token |
| 長時序記憶 | BATON | 2026-08-17 | transition-aware memory、子任務交接 |
| 物流／倉儲 | WareFly-VLA | 2026-10-06 | 智慧倉儲、UAV、VLA、world-model dataset |
| 產業新聞 | Nomagic warehouse VLA deployment | 2026-07-08 | 倉儲揀選、生產部署、human intervention |

## A. LaWAM、World Model 與 latent action

### 1. LaWAM: Latent World Action Models for Efficient Dynamics-Aware Robot Policies

- **類型／日期**：arXiv，2026-06-14
- **文件連結**：[arXiv 2606.15768](https://arxiv.org/abs/2606.15768)｜[專案頁](https://rlinf.github.io/LaWAM/)｜[程式碼](https://github.com/RLinf/LaWAM)
- **摘要**：傳統 World-Action Model 常生成未來影像或影片，造成像素層級冗餘與高延遲。LaWAM 改在預訓練視覺基礎模型的 latent feature space 中學習 action-conditioned world model，把預測出的未來觀測特徵當成 latent visual subgoal，再交給策略生成動作。
- **技術重點**：latent action model 的 forward decoder 被重用為 LaWM；不重建像素；在 LIBERO 平均成功率 98.6%、RoboTwin 91.22%，每個 action chunk 約 187 ms，作者報告相對像素式 WAM 最多 24× 低 wall-clock latency。
- **技術重點標籤**：`LaWAM` `Latent World Model` `latent visual subgoal` `vision foundation model` `forward decoder` `action chunking` `低延遲`

### 2. World-Action Models for Robot Learning and Control: A Survey

- **類型／日期**：arXiv 綜述，2026-09-13
- **文件連結**：[arXiv 2609.16074](https://arxiv.org/abs/2609.16074)｜[整理專案](https://rcl-robotics.github.io/Awesome-World-Action-Models/)
- **摘要**：以機器人控制為中心，區分 conventional world model、model-based RL、action-conditioned video generation、reactive VLA 與 WAM，並整理 representation、transition model、action interface、架構、訓練流程與 scaling 策略。
- **技術重點**：特別點出 action alignment、world/action factorization、多視角一致性、long-horizon memory、neural simulation 與高效率推論仍是主要問題；適合當整份題目的概念地圖。
- **技術重點標籤**：`World-Action Model` `taxonomy` `action alignment` `long-horizon memory` `closed-loop learning` `VLA`

### 3. RotVLA: Rotational Latent Action for Vision-Language-Action Model

- **類型／日期**：arXiv，2026-05-13
- **文件連結**：[arXiv 2605.13403](https://arxiv.org/abs/2605.13403)
- **摘要**：針對離散量化 latent action 容易退化成影格重建、表徵容量有限且缺少物理結構的問題，RotVLA 把 latent action 建模成 SO(n) 上的連續旋轉元素，強調連續性、可組合性與結構化幾何。
- **技術重點**：VLM backbone 搭配 flow-matching action head；下游控制時，action expert 同時去噪 latent action 與 robot action，使 latent action 扮演高階規劃器。作者報告 LIBERO 98.2%，RoboTwin2.0 clean/randomized 為 89.6%/88.5%。
- **技術重點標籤**：`Latent Action Space` `SO(n)` `flow matching` `action head` `latent planner` `cross-embodiment`

### 4. LARA: Latent Action Representation Alignment for Vision-Language-Action Models

- **類型／日期**：arXiv，2026-06-05
- **文件連結**：[arXiv 2606.07100](https://arxiv.org/abs/2606.07100)
- **摘要**：既有 LAM 與 VLA 常分開訓練，導致 LAM 在 VLA 訓練期缺乏真實動作 grounding，而 VLA 又被凍結的 latent representation 限制。LARA 以 plug-and-play representation alignment 聯合最佳化兩者。
- **技術重點**：用 action trajectory 抑制 LAM 捕捉無關視覺變化，再以 LAM 的 forward dynamics 正則化 VLA，降低產生「看似合理、實際無效」軌跡的風險；可用於 pre-training、post-training 與 LAM refinement。
- **技術重點標籤**：`LAM-VLA alignment` `representation alignment` `forward dynamics` `trajectory grounding` `hallucination reduction`

### 5. What Matters for Latent Actions in Robot Learning

- **類型／日期**：arXiv 實證研究，2026-08-20
- **文件連結**：[arXiv 2608.19613](https://arxiv.org/abs/2608.19613)
- **摘要**：在統一 autoencoding 框架下系統性比較 41 個 LAM 設計選擇，涵蓋 latent-action 建模、目標函數／正則化與整合策略，並檢驗四種 proxy metric 能否預測下游操控表現。
- **技術重點**：結果支持以 latent action 微調 VLM backbone，可為後續 policy learning 提供更好的初始化；也提醒只看重建品質或單一 latent metric，未必能代表真實控制效果。
- **技術重點標籤**：`Latent Action Model` `41 design choices` `VLM finetuning` `proxy metrics` `policy initialization` `benchmark`

## B. 視覺編碼器、action head 與推論效率

### 6. ElegantVLA: Learning When to Think for Efficient Vision-Language-Action Models

- **類型／日期**：arXiv，2026-05-28
- **文件連結**：[arXiv 2605.29438](https://arxiv.org/abs/2605.29438)
- **摘要**：不同控制階段需要的推理量並不相同。ElegantVLA 用輕量 scheduler 觀察時間表徵相似度、機器人運動線索與 episode progress，聯合配置 vision encoder、LLM 與 action head 的計算量。
- **技術重點**：Vision-LLM 有五級重算／重用模式；action generation 有三級 denoising 模式。在 GR00T 與 CogACT 上作者報告最高 2.55×／3.77× 加速，真實 GR00T 任務控制頻率從 13.8 Hz 提升至 26.3 Hz。
- **技術重點標籤**：`vision encoder` `action head` `dynamic compute` `temporal reuse` `denoising reuse` `real-time control`

### 7. FastVLA: Task-Conditioned and Temporally Adaptive Visual Token Compression for Efficient VLA Models

- **類型／日期**：arXiv，2026-10-15
- **文件連結**：[arXiv 2610.22146](https://arxiv.org/abs/2610.22146)｜[程式碼](https://github.com/jiuyixu25/FastVLA)
- **摘要**：VLA 每步要把高解析、多視角影像編碼成大量 visual tokens，這些 token 往往主導 transformer FLOPs 與延遲。FastVLA 以 task-to-vision attention 評估 token 重要性，並依重要性分布的均勻程度動態調整壓縮率。
- **技術重點**：training-free、任務感知、時間自適應；在多個 VLA 與模擬基準上降低 35%～59% LLM-backbone FLOPs，action latency 降低 9%～32%；實體 Franka 測試約降低 20% 端到端延遲且維持相近成功率。
- **技術重點標籤**：`visual token compression` `task-conditioned attention` `vision encoder` `training-free` `adaptive token budget` `edge deployment`

## C. 雙臂／多臂協作與長時序任務

### 8. Vision–Language–Action Models for Unmanned Aerial Robotics and Bimanual Manipulation: A Review

- **類型／日期**：期刊綜述，*Drones* 10(6), 412，2026-05-26
- **文件連結**：[期刊全文與 DOI](https://www.mdpi.com/2504-446X/10/6/412)
- **摘要**：整理 2017～2026 年共 183 篇工作，涵蓋 VLA 架構、訓練配方、action representation、雙臂協作、UAV、語言 grounding，以及 memory／world model 等跨領域議題。
- **技術重點**：指出雙臂控制正收斂至 continuous、chunked action generation，尤其是 flow matching 與 hybrid designs；也清楚拆解典型 VLA 為 visual encoder、VLM backbone 與 action head，適合快速建立系統架構觀念。
- **技術重點標籤**：`期刊綜述` `bimanual manipulation` `action representation` `flow matching` `vision encoder` `action head`

### 9. MA-VLA: Multi-Arm Vision-Language-Action Model for Collaboration and Compositional Generalization

- **類型／日期**：arXiv，2026-08-26
- **文件連結**：[arXiv 2608.25864](https://arxiv.org/abs/2608.25864)｜[程式碼／模型／資料](https://github.com/zhangzaibin/future-robots)
- **摘要**：多數 VLA 只接收單一全域語言指令，缺少把合作任務明確分派給每支手臂的機制。MA-VLA 將合作行為拆成中階 atomic prompts 並分配至個別手臂，使子目標可被明確描述與重新組合。
- **技術重點**：Arm Shuffle 在訓練時置換各臂的 observation、state 與 atomic prompt，避免固定角色依賴；研究重點是訓練時未見的協作模式之 compositional generalization。
- **技術重點標籤**：`multi-arm collaboration` `atomic action assignment` `per-arm prompt` `Arm Shuffle` `compositional generalization`

### 10. FurnitureVLA: Learning Long-Horizon Bimanual Furniture Assembly with VLA Model

- **類型／日期**：arXiv，2026-07-01
- **文件連結**：[arXiv 2607.01212](https://arxiv.org/abs/2607.01212)
- **摘要**：研究真實尺寸家具的雙臂組裝，任務最長包含 7 個子任務與約 1,550 個控制步。作者建立模擬資料管線與單人 VR 雙臂遙操作系統，並提出 progress-enhanced VLA。
- **技術重點**：策略同時預測 action 與連續 progress signal，用於自動切換子任務並降低誤差累積；模擬平均成功率由基準的 48% 提升至 80%，也在 Kinova Gen3 真機驗證。
- **技術重點標籤**：`bimanual assembly` `long-horizon` `progress prediction` `subtask transition` `VR teleoperation` `error accumulation`

### 11. τ₀-VLA: A Hierarchical Robot Foundation Model with World-Model-Guided Test-Time Computation

- **類型／日期**：arXiv，2026-08-17
- **文件連結**：[arXiv 2608.16885](https://arxiv.org/abs/2608.16885)
- **摘要**：針對長時序操控，高階策略不再只用一次 forward pass 決定下一子任務，而是透過 world-model-guided test-time computation，在困難或關鍵決策上搜尋替代方案後再提交。
- **技術重點**：高階 policy 使用 execution memory 產生／搜尋 subtask，低階 policy 跨多種 embodiment 執行；訓練資料達 40,115 小時，重點在以額外 test-time compute 換取更可靠的子任務序列。
- **技術重點標籤**：`hierarchical VLA` `world-model-guided search` `test-time compute` `execution memory` `subtask planning` `long-horizon`

### 12. EvoMem-VLA: State-Evolution Memory for Long-Horizon Robot Manipulation

- **類型／日期**：arXiv，2026-10-04
- **文件連結**：[arXiv 2610.05418](https://arxiv.org/abs/2610.05418)
- **摘要**：當重要物件或狀態離開視野，僅使用當前觀測的 VLA 容易失去任務證據；只保存稀疏 keyframe 也無法清楚表達「發生了什麼改變」。EvoMem-VLA 因此直接記憶歷史狀態間的演化。
- **技術重點**：conditional delta tokenization 將有序影格對編成具方向與來源條件的 delta token；一般任務走直接 action route，多階段任務則先產生可執行 subtask 再生成動作。
- **技術重點標籤**：`state-evolution memory` `delta tokenization` `long-term memory` `partial observability` `task progress` `routing`

### 13. Don't Drop the BATON: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory

- **類型／日期**：arXiv，2026-08-17
- **文件連結**：[arXiv 2608.16889](https://arxiv.org/abs/2608.16889)
- **摘要**：長時序失敗常發生在子任務交界：前一技能雖完成，卻留下下一技能無法接手的狀態。BATON 將探索單位由整條任務縮小為子任務，先分別探索並儲存解法，再組合成長序列。
- **技術重點**：transition-aware memory 包含 invocation、handoff、lookahead 三類 transition；將探索成本由近似乘法成長轉成加法成長，且不更新 VLA 參數。作者報告 RoboMemArena task success 提升 11.6 個百分點。
- **技術重點標籤**：`transition-aware memory` `subtask exploration` `handoff state` `lookahead` `frozen VLA` `long-horizon`

## D. 物流、倉儲與逆物流

### 14. WareFly-VLA: A Vision-Language-Action Framework for UAV Navigation and Human Tracking in Smart Warehouses

- **類型／日期**：arXiv，2026-10-06
- **文件連結**：[arXiv 2610.08526](https://arxiv.org/abs/2610.08526)｜[研究頁](https://www.max-robotics.com/en/research/publications/cmuy6jv5d000jqj1o8fwwfrbp)
- **摘要**：提出智慧倉儲中的 UAV VLA framework 與 photorealistic dataset，任務包含語言引導的人員搜尋、定位與追蹤。資料同步提供 video、language、action、pose 與 difficulty annotation。
- **技術重點**：雖然不是雙臂揀選，但它是近半年內與「VLA × 倉儲」最直接的學術成果之一；多模態同步標註也可支援 warehouse world-model 與長序列導航研究。
- **技術重點標籤**：`smart warehouse` `UAV VLA` `language-guided navigation` `human tracking` `multimodal dataset` `world model`

### 15. Nomagic’s warehouse robots got an AI brain, and it halved the calls for human help

- **類型／日期**：科技新聞，The Next Web，2026-07-08
- **文件連結**：[新聞全文](https://thenextweb.com/news/nomagic-vla-warehouse-robots-ai-brain)
- **摘要**：Nomagic 表示已把 VLA 放入付費客戶的實際倉儲作業，用於揀選場景，並把機器人卡住後需要人工介入的頻率大約降低一半。系統並非只靠端到端模型，而是用傳統軟體外層處理錯誤與安全限制。
- **技術重點**：這則資訊的重要性在於真實 production deployment 與資料飛輪，而非單一 benchmark；但「人工介入減半」及其他成效是公司自述，新聞也明確提醒尚未達到單靠 VLA 的 99.9% 可靠度，應視為產業訊號而非獨立學術驗證。
- **技術重點標籤**：`warehouse picking` `production VLA` `human intervention` `safety harness` `fleet data` `物流自動化`

## 研究缺口與選題建議

### 1. 逆物流是可切入的明顯空白

本次在指定半年內，沒有找到同時直接涵蓋 **VLA／world model + 雙臂 + 逆物流** 的高相關新論文。現有物流成果較集中在正向揀選、導航、追蹤與通用操控；退貨流程中的拆包、外觀／功能檢測、品項辨識、瑕疵分級、重新包裝與再入庫，仍缺少整合式 benchmark。

可考慮的研究題目：

- **雙臂退貨拆包與檢測 VLA**：一臂固定／翻面，另一臂拆封／取件；以 atomic per-arm prompt 處理分工。
- **逆物流狀態演化記憶**：用 EvoMem 式 delta token 記錄「已拆封、已檢查哪一面、附件是否齊全、分級結果」。
- **latent-space world model 進行處置預測**：以 LaWAM 式 latent subgoal 預測拆解或重包後的可行狀態，避免高成本影片生成。
- **transition-aware 長流程**：將收貨、拆封、辨識、檢測、分級、重包、入庫視為帶 entry/exit condition 的子任務鏈。
- **可靠度與 human escalation**：參考倉儲部署的 safety harness，明確建模信心、異常偵測與轉人工條件。

### 2. 建議閱讀順序

1. **先建立版圖**：World-Action Models Survey → 雙臂 VLA 期刊綜述。
2. **掌握核心方法**：LaWAM → RotVLA → LARA → What Matters for Latent Actions。
3. **對照系統瓶頸**：ElegantVLA／FastVLA（效率）＋ EvoMem-VLA／BATON（記憶與銜接）。
4. **落到雙臂與場域**：MA-VLA → FurnitureVLA → WareFly-VLA → Nomagic 倉儲部署新聞。

## 篩選說明

- 僅納入首次公開或正式刊出日期落在 2026-04-19～2026-10-19 的項目。
- `arXiv` 成果多數尚未經完整同儕審查；表中數值為作者報告，跨論文不可直接等同比較。
- 新聞中的商業成效可能缺乏第三方重現，因此另以「公司自述」標示。
- 未收錄日期超出半年範圍但高度相關的 Motus、World-VLA-Loop、SLAC 等工作，以維持時間條件一致。

