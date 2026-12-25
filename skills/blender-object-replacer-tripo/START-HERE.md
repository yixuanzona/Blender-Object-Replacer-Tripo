# 先讀這份 ｜ 從零開始做第一件模型

Skill 是讓 Codex 按步驟工作的說明。MCP 是 Codex 連接外部工具的方式。Tripo 在雲端產生模型，Blender 在自己的電腦上編輯場景。這個壓縮包只包含流程與範本。請使用自己的帳號，模型生成與匯出可能扣點。

**先決定要走到哪裡。** 只想試選單，完成第 1 步即可。只拆圖還需要可用的圖片編輯工具。只生成模型做第 1、2 步。只匯入現成模型做第 1、3 步。完整場景依序做完。已連過的服務先到第 4 步檢查，缺哪項再回來補。

## 1　讓 Codex 找到這份 Skill

1. 準備一個自己的專案資料夾，把參考圖放進去。先用可公開的測試圖。Skill 目錄和專案資料夾分開放。
2. 安裝 [Codex CLI](https://developers.openai.com/codex/cli/)。CLI 是可以用文字指令啟動的 Codex。Windows 開啟「PowerShell」，macOS 開啟「終端機」。輸入 `codex --version`，按 Enter。看見版本號就可以繼續。若找不到指令，依連結選自己的作業系統安裝，重開終端機再試。即使已有桌面版，以下設定指令仍需 CLI。
3. 解壓縮後找到直接包含 `SKILL.md` 的 `blender-object-replacer-tripo` 資料夾。Windows 按 Win + R，輸入 `%USERPROFILE%`。macOS 用 Finder 按 ⌘ + Shift + G，輸入 `~`。在這裡進入或建立 `.agents`，再進入或建立 `skills`，放入整個資料夾。隱藏項目在 macOS 可按 ⌘ + Shift + . 顯示。也可請 Codex 把解壓後的資料夾安裝到個人 Skill 目錄。
4. 確認結構是 `~/.agents/skills/blender-object-replacer-tripo/SKILL.md`，中間不要有兩層同名資料夾。詳見 [Skill 載入位置](https://learn.chatgpt.com/docs/build-skills)。
5. 在專案資料夾開啟終端機，輸入 `codex`，依提示登入。桌面版也可開啟同一資料夾並建立新對話。貼上下面這句。若找不到 Skill，檢查目錄後重啟 Codex。

> 使用 $blender-object-replacer-tripo，只顯示工作模式，先不要連線或修改任何東西。

看到六個模式就成功。日後輸入「啟動 $blender-object-replacer-tripo」即可開啟選單。回覆 1 做完整場景、2 只拆圖、3 生成單件、4 替換現有物件、5 續作、6 自訂。也可以直接描述想做什麼。

**不熟終端機時**，Windows 在專案資料夾空白處按右鍵，選「在終端機中開啟」。macOS 可開啟終端機，輸入 `cd` 再空一格，把專案資料夾拖進去，按 Enter。以下設定指令請在普通終端機逐行執行，不要貼進聊天框。看到錯誤先停在該步，可把隱去帳號、路徑與金鑰後的錯誤訊息交給 Codex 判讀。連線完成後開新對話。

## 2　連接 Tripo Studio

先在 [Tripo Studio](https://studio.tripo3d.ai/) 登入自己的帳號，確認可用點數。執行 `codex mcp list` 查看已設定的服務。已有相同網址就跳過新增。

```sh
codex mcp add tripo --url https://msapi.tripo3d.ai/mcp
```

在跳出的瀏覽器核對帳號與權限後登入授權。若沒有跳出或授權過期，執行 `codex mcp login tripo`。若原本用別的連線名稱，將 tripo 換成該名稱。不要把密碼、登入連結或金鑰貼給 AI。需要官方配套 Skill 時按 [Tripo 安裝指南](https://github.com/Tripo-Developer/Tripo-Studio-MCP/blob/main/INSTALL.md) 選 Codex 一節，避免重複註冊服務。

## 3　讓 Codex 讀到 Blender

已在使用其他 Blender MCP 的人先沿用。以下示範第三方 [MCP for Blender](https://github.com/ahujasid/mcp-for-blender)，其他外掛的按鈕會不同。擴充套件能在本機執行程式，先核對來源及權限，僅在本機使用。這裡的連線指令關閉該套件的遙測，勿額外開啟內容分享。

1. 從 [Blender 官網](https://www.blender.org/download/) 安裝外掛支援的版本，開一次 Blender，保留預設立方體。先儲存需要的工作，再關閉 Blender。
2. 輸入 `uvx --version`。找不到時 Windows 可執行 `winget install --id=astral-sh.uv -e`，其他系統參考 [uv 安裝說明](https://docs.astral.sh/uv/getting-started/installation/)。重開終端機再查版本。
3. 依序執行以下兩行，第一行安裝 Blender 外掛，第二行讓 Codex 啟動相應服務。若已有名為 blender 的服務，先檢查原設定，勿覆蓋。

```sh
uvx mcp-for-blender install-addon
codex mcp add blender --env DISABLE_TELEMETRY=true -- uvx mcp-for-blender
```

4. 重新開啟 Blender，滑鼠停在 3D 視窗按 N，找到 **MCP for Blender**。若尚未運行，按 **Start MCP Server**。初次只開一個 Blender 視窗。保持 Blender 開啟。
5. 找不到側欄時到 Edit → Preferences → Add-ons 確認外掛已啟用且裝在正使用的版本。若 Codex 報 uvx ENOENT，重開桌面程式，仍失敗時依[外掛說明](https://github.com/ahujasid/mcp-for-blender)檢查 uvx 路徑。更多設定見 [Codex MCP](https://developers.openai.com/codex/mcp/)。

## 4　先做一次不生成的檢查

開新的 Codex 對話，貼上這句。

> 使用 $blender-object-replacer-tripo，僅做首次環境檢查，請用白話說明哪些已連線、哪些需要我處理。不要上傳、生成、匯出或改動場景。

預期看見 Tripo 授權檢查結果與 Blender 目前場景的物件，例如 Cube。僅列出服務名稱不代表已連通。點數無法讀取時請到 Studio 自行查看。場景不同時先在錯的視窗停用外掛服務，再到正確視窗啟動並重新檢查。圖片工具缺少時可直接提供已拆好的圖片。

## 5　第一次試作

在專案準備單件圖 lamp.png，或改成自己的檔名。將下列文字貼入 Codex。

> 使用 $blender-object-replacer-tripo，以 lamp.png 試作一盞燈。先讓我看預設值、送圖、預估點數與面數。若無法確認費用或私有設定就先停下。通過後只生成一次，匯入目前的 Blender，保留原物件，不存檔。

- 如果提供整張場景圖，可改說「先拆出檯燈，給我驗收」。看圖時可回「燈罩通過，請補燈座左邊」。通過圖片只代表圖片可用。
- 看到最終送出清單，再回「確認這張圖與參數，只生成這一件」。留意上傳會把圖片傳到 Tripo。生成後在 Blender 旋轉查看側面、底部及貼圖。預設不存工程，滿意後自行儲存或明確請 Codex 儲存。
- 中斷後開回原專案及目標場景，輸入「使用 $blender-object-replacer-tripo 繼續上次專案，先核對進度，不要重新生成」。進度檔不能還原尚未儲存的 Blender 編輯。
- 分享本工具只傳原始 Skill ZIP。專案內的圖、模型、進度及報告可能包含私人資訊，不要一起打包。
