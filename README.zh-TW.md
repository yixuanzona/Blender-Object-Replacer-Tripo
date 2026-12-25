# Blender Object Replacer · Tripo

[English](README.md) · **繁體中文** · [新手指南](skills/blender-object-replacer-tripo/START-HERE.md) · [下載 ZIP](https://github.com/yixuanzona/Blender-Object-Replacer-Tripo/archive/refs/heads/main.zip)

**用 AI 生成的 3D 模型，直接替換目前開啟的 Blender 場景裡的物件。** 你只要提供參考圖，告訴 Codex 要換掉哪個物件、哪些部分要保留。Tripo Studio 會生成帶貼圖的模型，Codex 再透過 Blender MCP 把模型匯入場景，依照原物件的位置、大小和旋轉角度對齊。

你可以把場景裡的簡單幾何模型換成細節完整的物件，也可以只重做上次 AI 生成後不滿意的那一件。從 Tripo 匯出到 Blender 匯入都由 Codex 處理，不用手動搬檔案。還沒有場景時，也可以從一張圖開始搭建。

![在 Blender 視窗旋轉視角，檢查重建場景的立體效果](examples/demo.webp)

[觀看高畫質 MP4 示範影片](https://raw.githubusercontent.com/yixuanzona/Blender-Object-Replacer-Tripo/main/examples/demo.mp4) · 16 秒 · 1600 × 1152 · 7 MB

## 你可以控制哪些部分？

- **只換指定物件。** 相機、燈光和特效可以保留。新模型檢查通過後，Codex 會在視窗和渲染中隱藏舊物件，之後還能切換回來。
- **送出前先看圖和參數。** 你可以修改模型版本、面數和貼圖尺寸，再決定先試一件或整批生成。只說「拆圖通過」不會啟動生成。
- **每件物件都能獨立調整。** 可以單獨移動、換材質或重新生成。同款物件則可共用一份網格。

## 範例｜重建洗手台場景

| 原始插畫 | Blender 渲染 |
| :---: | :---: |
| ![花叢環繞的洗手台與水中的兩隻金魚](examples/reference.png) | ![以接近原圖的視角呈現 Blender 重建成果](examples/blender.png) |

這個範例把洗手台、花叢和魚分開製作。想換洗手台時，就能保留場景裡已經調好的水面與光斑。下方是準備送進 Tripo 的其中三張拆圖。

| 洗手台與水龍頭 | 右後方花叢 | 金魚 |
| :---: | :---: | :---: |
| ![補出盆底與盆緣的洗手台](examples/basin.png) | ![分離後的藍色花叢與垂葉](examples/flowers.png) | ![從插畫取出的一隻金魚](examples/goldfish.png) |

原圖裡的花叢擋住了一部分盆緣。拆圖時先把盆緣補完整，之後移開花叢，洗手台上就不會留下花朵的圖案。兩隻金魚則只需生成一隻，再到 Blender 複製並調整朝向。

## 第一次替換物件

1. 下載並解壓縮，把 [`skills/blender-object-replacer-tripo`](skills/blender-object-replacer-tripo/) 整個資料夾放進 `~/.agents/skills/`，確認檔案位於 `~/.agents/skills/blender-object-replacer-tripo/SKILL.md`。
2. 跟著[新手指南](skills/blender-object-replacer-tripo/START-HERE.md)設定 MCP，讓 Codex 連接 Tripo Studio 和 Blender。接著在 Blender 開啟要修改的場景。
3. 在 Codex 附上參考圖。以下**指令範例**用椅子示範，使用時把 `Chair_01` 換成 Blender 物件清單中要替換的名稱。

> 使用 $blender-object-replacer-tripo，把目前 Blender 場景的 Chair_01 換成參考圖裡的椅子。桌子、相機和燈光都不要動。上傳前先讓我看拆圖和生成參數。只試一張椅子，完成後先不要存檔。

已有 3D 模型時，直接提供檔案就能跳過生成。只想拆圖時，準備 Codex 和支援遮罩與補圖的工具即可。輸入 `啟動 $blender-object-replacer-tripo` 可以查看全部六種模式。

## 一次替換怎麼進行？

1. **核對場景。** Codex 先列出生成預設值和你指定的差異，再檢查連線、確認目標物件，記錄它的位置與需要保留的項目。
2. **驗收拆圖。** 保留原本視角，分離物件並補上被遮住的地方。你可以對照原圖，指定哪裡要修改。
3. **確認生成。** 核對實際送圖、模型、面數、貼圖尺寸、任務數及可查到的預估費用。Tripo 生成與匯出可能扣點，明確同意後才會上傳。
4. **檢查替換成果。** Codex 將生成的模型匯出、匯入目前場景並對齊。先從幾個角度看看效果，再決定是否繼續下一批。Blender 預設不會自動存檔。

## 參數怎麼選？

| 想達到的效果 | 建議做法 |
| --- | --- |
| 保留插畫原本的光影 | 預設使用 8K 貼圖，關閉去光處理和 PBR。若陰影太深，先對照原貼圖與渲染圖，看看同一處是否既有手繪陰影，又被場景燈光打出陰影。 |
| 讓場景操作更順暢 | 預設用單張圖、H3.5 高精度模型並開啟超清幾何。面數依物件調整，遠景貼圖可降到 2K 或 4K。匯入後再檢查實際三角面數。 |
| 讓零件能各自活動 | 預設關閉分部件生成和四邊面輸出。舉例來說，如果門需要開合，拆圖時就把門板和門框分開。匯出格式預設為 USDZ，也可改用 GLB。 |

### 實作小技巧

- **整批生成前，先挑一件試做。** 例如要做一組杯子，可以先生成一個馬克杯。在 Blender 裡把杯子轉到側面，看看杯耳中間的洞有沒有被填滿。如果洞不見了，先檢查拆圖裡的開口是否清楚，再決定怎麼修改。
- **記得看背面和底部。** 單張圖看不到的部分需要靠模型推估。如果鏡頭會繞到物件後方，先轉過去看看有沒有破面或貼圖拉長。
- **中斷後先查進度。** 回到同一個專案，請 Codex 核對已有的 Tripo 任務 ID，避免重複送出。

完整欄位請見 [Skill 參數表](skills/blender-object-replacer-tripo/SKILL.md)。流程以模型私有、關閉 AI 補全為目標。若這兩項是必要條件，請要求 Codex 在上傳前確認服務是否支援。

## 貢獻者

[@yixuanzona](https://github.com/yixuanzona) · 專案發起、流程設計與 Blender 示範影片
