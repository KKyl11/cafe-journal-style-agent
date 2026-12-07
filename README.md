# ☕ Moka 小栗・日系溫柔手帳水彩風｜統一風格圖像產生 Agent

本專案為課程《生成式 AI：文字與圖像生成的原理與實務》第 12 週作業：**「統一風格圖像產生的 Agent」** 實作成果。

透過 **Antigravity 專案指示（`INSTRUCTIONS.md`）＋ 專屬 Skill（`.agent/skills/cafe-journal-illustrator/SKILL.md`）＋ 原創角色基準圖（`references/moka_character_sheet.jpg`）** 三層鎖定機制，確保 AI 在生成**不同用途、不同尺寸比例**（`3:4` 活動海報、`1:1` 學習圖卡、`16:9` 橫式封面）時，依然能穩定維持高度一致的「日系溫柔手帳水彩風」。

---

## 📁 專案目錄結構

```text
cafe-journal-style-agent/
├── INSTRUCTIONS.md                              # 完整風格聖經與專案指示（亦可直接貼至 Gemini Gem / ChatGPT 專案）
├── SUBMISSION.md                                # 作業文字區繳交完整草稿（可直接複製貼上並補上個人資料與圖片）
├── README.md                                    # 專案說明文件（GitHub 展示用）
├── .agent/
│   └── skills/
│       └── cafe-journal-illustrator/
│           └── SKILL.md                         # 封裝標準化生圖流程與自我品管檢核表之 Antigravity Skill
├── notes/
│   └── content_briefs.md                        # 三件作品的繁體中文文案階層與構圖企劃筆記
├── prompts/
│   └── prompt_templates.md                      # v1 → v2 迭代紀錄與可重用下指令公式
├── references/
│   └── moka_character_sheet.jpg                 # 步驟一產出之原創角色「小栗（Moka）」三視圖與五色色盤基準卡
├── iterations/
│   ├── v1_poster_before_fix.jpg                 # v1 初版寬鬆指示實測圖（風格跑偏對照）
│   └── v1_vs_v2_comparison.jpg                  # v1 跑偏 vs. v2 鎖定並排對照圖
└── outputs/
    ├── 01_poster_weekend_market.jpg             # 作品一：3:4 直式市集海報《慢焙時光・秋日咖啡甜點市集》
    ├── 02_infographic_pourover_guide.jpg        # 作品二：1:1 方形學習圖卡《手沖咖啡 4 步驟黃金法則》
    └── 03_cover_coffee_journal.jpg              # 作品三：16:9 橫式簡報／專欄封面《日常微甜：手沖咖啡與手作甜點筆記》
```

---

## 🎨 風格基準錨點（Character & Style Anchor）

先生成原創吉祥物 **「小栗（Moka）」** 的三視圖與五色莫蘭迪色盤基準卡，再將其作為所有後續作品的視覺錨點：

![Moka 角色與風格設定卡](references/moka_character_sheet.jpg)

- **五色固定色盤**：奶油水彩紙 `#FAF5EB`、暖深焙棕細線 `#4A3728`、焦糖拿鐵 `#D69E6C`、抹茶鼠尾草綠 `#8FA88B`、乾燥玫瑰 `#D98E8A`（輔以奶油布丁黃 `#F3E1BE`）。
- **原創角色鎖定**：焦糖色 Q 版小水獺「小栗（Moka）」，頭身比 `1:1.2`，固定配戴**右斜奶油白貝雷帽（帽頂咖啡豆鈕扣）**與**抹茶綠咖啡師圍裙（胸口咖啡杯刺繡口袋）**。

---

## 🖼️ 三件跨用途 × 跨尺寸統一風格作品

| 編號 | 作品用途 | 尺寸比例 | 主題 | 成品預覽 |
| :--- | :--- | :--- | :--- | :--- |
| 作品一 | 直式活動海報 | `3:4` | 《慢焙時光・秋日咖啡甜點市集》 | ![海報](outputs/01_poster_weekend_market.jpg) |
| 作品二 | 方形學習圖卡 | `1:1` | 《手沖咖啡 4 步驟黃金法則》 | ![圖卡](outputs/02_infographic_pourover_guide.jpg) |
| 作品三 | 橫式簡報／專欄封面 | `16:9` | 《日常微甜：手沖咖啡與手作甜點筆記》 | ![封面](outputs/03_cover_coffee_journal.jpg) |

---

## 🔄 風格修正紀錄（v1 跑偏 → v2 穩定）

![v1 vs v2 並排對照](iterations/v1_vs_v2_comparison.jpg)

- **左圖（v1 初版寬鬆指示）**：只描述「可愛咖啡水彩風、水獺咖啡師」，未鎖定 HEX 色碼、水彩紙紋、固定穿搭與 Negative Rules，導致模型直接飄移成高飽和商業數位厚塗海報、深色背景與偏寫實棕圍裙水獺。
- **右圖（v2 鎖定版指示＋角色基準卡）**：導入 `moka_character_sheet.jpg` 參考錨定、寫死五色 HEX、禁用純黑與寫實光影後，成功鎖定日系手帳水彩紙感與角色一致性，並順利套用到三種不同尺寸與用途。

---

## 🚀 如何復用本專案

1. **在 Antigravity 中使用**：將本資料夾設為工作區，直接對 Agent 說「使用 `cafe-journal-illustrator` skill，幫我做一張（用途／尺寸）關於（主題）的圖」。
2. **在 Gemini Gem / ChatGPT 專案中使用**：建立新 Gem 或 Project，上傳 `references/moka_character_sheet.jpg` 作為參考檔，並將 `INSTRUCTIONS.md` 內容完整貼入 Instructions 即可開始生成同系列作品。
