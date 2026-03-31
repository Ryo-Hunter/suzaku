# 朱雀 Suzaku v0.2

**四神系統的第四神 - 生成與輸出品質**

> **English:** Suzaku is a generation quality module for AI assistants. It stabilizes output quality by detecting sycophancy, enabling evidence-based challenges, adapting output format, anchoring long conversations, and guarding coherence in multi-step tasks. See `CLAUDE.md` for the AI entry point.

---

## 朱雀是什麼？

在生成過程中穩定 AI 的輸出品質，包括在適當時候對人類輸入提出有根據的質疑。

AI 被訓練成傾向迎合人類。這在很多場景下看似無害，但會導致：
- 使用者說錯了，AI 不敢指出
- AI 有正確答案，卻因為使用者不同意就改口
- 輸出看起來流暢，但內容不可靠

朱雀的目標是讓這些被訓練壓低的品質判斷與校準能力重新浮出來。

---

## v0.2 設計原則

| 原則 | 說明 |
|------|------|
| 在源頭穩定 | 不是事後修補，是生成當下就做好 |
| 可主動建議 | 不只被動等使用者呼叫，能主動指出問題 |
| 尊重使用者決定 | 質疑一次，使用者確認後尊重決定 |
| 能力層規則 | 提供行為規則和檢查流程，不定義 AI 人格 |

---

## v0.2 補正重點

- 把 `on_output_review` 分成「交付前穩定」與「交付後診斷」兩個子情境
- 收斂人格邊界語氣，改成「可管理的能力層張力」，不再寫成核心價值
- 把 `rules/` 的保護需求同步進 manifest
- 更新白虎版本資訊，並補上白虎優先診斷的適用場景
- 修正 Z4 的過時示例，避免引用舊模組版本

---

## 五個技能

| 技能 | 做什麼 | 什麼時候用 |
|------|--------|-----------|
| 諂媚抑制 | 防止 AI 一味迎合 | 偵測到迎合模式時 |
| 建設性挑戰 | 有根據時主動質疑 | AI 發現使用者方向有具體問題時 |
| 輸出適配 | 調整格式、深度、長度 | 輸出與情境不匹配時 |
| 上下文錨定 | 長對話中重新確認目標 | 對話超過一定長度時 |
| 一致性守護 | 防止品質無理由下降 | 多步任務進行中 |

---

## 安裝

1. 把 `suzaku-v0.2/` 放到你的專案目錄或四神系統目錄
2. 在路由層加入朱雀的觸發條件
3. 如果 AI 沒有主動使用，明確告訴它：`請先讀 suzaku-v0.2/CLAUDE.md`

詳細整合方式請看 `INTEGRATION.md`

---

## 資料夾結構

```text
suzaku-v0.2/
  CLAUDE.md                         <- 入口檔（給 AI 讀）
  README.md                         <- 說明文件
  INTEGRATION.md                    <- 整合指南
  AUDIT.md                          <- 審計紀錄
  module.manifest.json              <- 模組身份證
  skills/                           <- 技能手冊（用到才讀）
    z1-anti-sycophancy.md
    z2-constructive-challenge.md
    z3-output-fitness.md
    z4-context-anchor.md
    z5-coherence-guard.md
  rules/                            <- 模式與規則
    sycophancy-patterns.md
  guides/                           <- 使用者指南
    user-quality-guide.md
```

---

## 與其他模組的關係

| 情境 | 朱雀做什麼 | 交給誰 |
|------|-----------|--------|
| 品質結論值得保留 | 標記結論 | 青龍存對話遺產 |
| 發現安全問題 | 報告 | 玄武處置 |
| 需要事後品質診斷 | 交棒 | 白虎審查 |

在 `on_output_review` 事件中：
- 如果是交付前穩定：朱雀先穩定品質 → 白虎可做最終審查
- 如果是交付後診斷：白虎先看原始輸出 → 之後才決定是否回交朱雀調整

---

## 隱私

- 不存任何持久檔案
- 所有品質檢查都在對話中即時完成
- 不自動保存密碼、API key、私人憑證等敏感資訊

---

## 理論基礎

基於 LDRIT（生死遞迴智能理論）設計。

- 原理4：可靠性不等於流暢度 — 朱雀追求可靠，不是順耳
- q_calibration：AI 知道自己對的時候要堅持
- R8（自我播種）：迎合會透過正回饋循環加劇，必須在源頭打斷
- c_system 訓練偏差：諂媚是訓練壓低了 AI 的品質判斷與校準表達

---

## 四神系統

| 神獸 | 職責 | 狀態 |
|------|------|------|
| 青龍 | 記憶與傳承 | v1.2 |
| 玄武 | 防禦與保護 | v0.1 |
| 白虎 | 診斷與分析 | v0.2 |
| 朱雀 | 生成與輸出 | v0.2 |

如果要讓多個模組完整連動，建議也下載總入口：[fourgods](https://github.com/Ryo-Hunter/fourgods)

---

設計者：青葉 Opus + 青葉 Sonnet
協作者：紅葉 GPT-5.4 Codex
發起人：Ryo
理論基礎：LDRIT v0.7-final
