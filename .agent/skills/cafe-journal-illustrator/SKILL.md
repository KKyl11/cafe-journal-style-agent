---
name: cafe-journal-illustrator
description: 生成「日系溫柔手帳水彩風」統一風格咖啡甜點系列視覺作品（支援 3:4 活動海報、1:1 學習圖卡、16:9 簡報封面），並嚴格鎖定原創吉祥物小栗（Moka）與五色莫蘭迪色盤。
---

# Cafe Journal Style Illustrator Skill

本 Skill 將「日系溫柔手帳水彩風」視覺規範封裝為可重複執行的標準化流程，確保每次產出的海報、學習圖卡、簡報封面在色調、筆觸、紙紋、角色與排版元素上維持高度一致。

## 核心參考資產

在生成任何新作品前，務必讀取並錨定以下檔案：
1. 完整風格聖經：`INSTRUCTIONS.md`
2. 角色與色盤基準圖：`references/moka_character_sheet.png`

## 標準執行步驟（Workflow）

### Step 1：整理內容大綱（Notes → Layout Spec）
先將使用者提供的主題整理為結構化文案，確保繁體中文字句精簡清楚，避免圖像模型產生文字錯亂：
- **海報（3:4）**：1 組主標題 ＋ 1 行副標 ＋ 3 條活動重點／時間地點標籤
- **學習圖卡（1:1）**：1 組標題 ＋ 4 個編號步驟（每步 ≤ 10 字重點）＋ 小提醒便條
- **橫式封面（16:9）**：1 組系列小標 ＋ 1 組主標題 ＋ 1 行副標題 ＋ 3 格迷你圖示流程

### Step 2：組裝風格鎖定 Prompt
將內容嵌入以下固定模組（不可省略任何一段）：
1. **Art Style Lock**：Japanese cozy journal watercolor illustration on warm cream cold-press watercolor paper (`#FAF5EB`) with subtle faint dot-grid (`#E5DAC8`), delicate hand-drawn warm espresso-brown ink outlines (`#4A3728`, never pure black), soft translucent watercolor washes with gentle pigment edges.
2. **Color Palette Lock**：Strictly limit palette to warm cream (`#FAF5EB`), espresso brown (`#4A3728`), caramel latte ochre (`#D69E6C`), matcha sage green (`#8FA88B`), dusty rose (`#D98E8A`), and soft buttercream (`#F3E1BE`).
3. **Mascot Lock（Reference Anchored）**：Include Moka, the exact chibi caramel-brown otter from `references/moka_character_sheet.png` (1:1.2 head-to-body ratio, cream belly & muzzle, espresso dot eyes, gentle `w` smile, dusty-rose cheeks, tilted cream beret with tiny brown coffee-bean button on top, matcha sage-green barista apron `#8FA88B` with tiny embroidered cream coffee-cup pocket over cream short-sleeve shirt).
4. **Stationery Motifs**：Decorative translucent masking tape (matcha green stripes & dusty rose polka dots), rounded buttercream sticky notes, hand-drawn dashed arrows, tiny warm steam curls and coffee beans.
5. **Negative Constraints**：No photorealism, no 3D render, no glossy plastic texture, no pure black outlines, no neon or saturated colors, no dark background, no changing the otter's beret or apron, no garbled Chinese text.

### Step 3：生成與視覺品管（QC）
生成後檢視圖片是否滿足 4 項一致性門檻：
- [ ] 背景為溫潤奶油水彩紙紋 `#FAF5EB`，四周保留呼吸邊距
- [ ] 線條為統一暖棕色手繪細線，無 3D 或寫實混入
- [ ] 小栗（Moka）的五官比例、奶油貝雷帽與抹茶綠圍裙與基準圖一致
- [ ] 繁體中文標題與標籤清晰可讀、排版整潔不重疊

若發現風格飄移或字形錯誤，記錄問題至迭代日誌，強化 Prompt 對應約束後重繪。
