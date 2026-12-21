# Unity 團隊協作規範（Git + GitHub）

本文件為本專案的開發與版本控制標準流程（SOP），旨在避免場景衝突、`.meta` 參考斷裂與檔案覆蓋問題。所有成員在開工前請先閱讀並遵守以下規則。

---

## 1. 專案環境與一次性檢查

每位成員首次 Clone 專案前請確認：

- **安裝 Git LFS**：本專案的大型素材（圖片、音訊、3D 模型、影片）皆透過 Git LFS 管理。安裝後請執行 `git lfs install`。
- **確認 `.gitignore` 與 `.gitattributes`**：皆位於儲存庫根目錄（與 `Assets/` 同層），`Library/`、`Temp/` 等本機快取資料夾**絕不上傳**。
- **Unity Editor 設定**（`Edit → Project Settings → Editor`）：
  - **Version Control → Mode**：`Visible Meta Files`
  - **Asset Serialization → Mode**：`Force Text`

---

## 2. 資料夾架構（雙軌制）

採用「**正式區依功能分 ＋ 個人沙盒區依人名分**」：

```text
Assets/
├── Game/                         # 正式遊戲區（整合成品與共用資源）
│   ├── Scenes/                   # 正式場景（如 MainScene.unity）
│   ├── Scripts/                  # 正式腳本（依系統功能分工，不依人名）
│   │   ├── Player/               # namespace Game.Player
│   │   ├── Enemy/                # namespace Game.Enemy
│   │   └── UI/                   # namespace Game.UI
│   ├── Prefabs/                  # 已驗證並正式上場的 Prefab
│   ├── Art/                      # 共用圖片、模型、材質、字型
│   └── Audio/                    # 共用音效、配樂
├── Sandbox/                      # 個人沙盒區（實驗草稿、獨立測試場）
│   ├── Alice/                    # namespace Sandbox.Alice
│   │   ├── Test_Alice.unity
│   │   └── Scripts/
│   └── Bob/                      # namespace Sandbox.Bob
│       ├── Test_Bob.unity
│       └── Scripts/
└── Plugins/                      # 第三方套件（保留預設路徑）
```

### 架構鐵則

1. **單向依賴**：`Sandbox/` 可自由使用 `Game/` 的素材與腳本（`using Game.Player;`）；但 **`Game/` 嚴禁引用 `Sandbox/` 內的任何檔案**。
2. **在 Unity 內操作檔案**：所有移動、改名、刪除一律在 Unity 的 Project 視窗內進行，避免 `.meta`（GUID）脫鉤導致 `Missing Reference`。
3. **共用設定先溝通**：修改 `Project Settings`（Tags、Layers、Input System 等）或主場景 `MainScene.unity` 前，先在群組確認無人同時編輯。

---

## 3. 新功能開發與整合流程

每次開發新功能皆遵循：**開分支 → 沙盒開發 → 搬進 `Game/` → PR 合併回 `main`**。

1. **同步並切出功能分支**
   - 確保 Unity 不在 Play Mode（大改前建議先關閉）。
   - 切回 `main` 執行 `Pull` 取得最新進度，再切出新分支（例如 `feat/player-jump`）。
2. **在個人沙盒開發與測試**
   - 在 `Assets/Sandbox/<你的名字>/` 的測試場景中開發。
   - 沙盒腳本**必須加上專屬命名空間**避免撞名：
     ```csharp
     using UnityEngine;

     namespace Sandbox.Alice
     {
         [AddComponentMenu("Sandbox/Alice/Jump Test")]
         public class PlayerJump : MonoBehaviour
         {
             // 測試邏輯...
         }
     }
     ```
3. **整理成 Prefab 並「畢業」搬進 `Game/`**
   - 測試完成後，將物件做成乾淨的 Prefab。
   - 在 Unity Project 視窗內將要保留的 Prefab、腳本、素材拖移至 `Assets/Game/` 對應資料夾。
   - 將搬進正式區的腳本命名空間改為正式名稱（如 `namespace Game.Player`），並移除 `[AddComponentMenu("Sandbox/...")]`。
4. **組裝至正式場景並檢查依賴**
   - 先與隊友確認無人同時編輯 `MainScene.unity`，再將 Prefab 拖入組裝並按下 Play 測試。
   - 確認 `Game/` 內沒有殘留任何 `using Sandbox.` 引用，也沒有 `Missing` 警告。
5. **Commit、Push 與 Pull Request**
   - 寫清楚 Commit 訊息（如 `feat: 新增玩家跳躍功能並整合進 MainScene`）。
   - Push 功能分支至 GitHub，建立 **Pull Request（PR）** 檢查後合併回 `main`，並通知隊友執行 `Pull`。

---

## 4. 衝突處理與禁忌

- **嚴禁 Force Push**：遇到 Push 被拒絕時，永遠先執行 `Pull` 同步合併，**絕對不要**使用 `git push --force` 覆蓋隊友進度。
- **Script（`.cs`）衝突**：關閉 Unity 後，用 VS Code 或 Visual Studio 開啟衝突檔，手動比對並決定保留哪一邊，確認清除所有 `===`、`HEAD` 標記後存檔並回 Unity 確認編譯無誤。
- **Scene（`.unity`）／Prefab（`.prefab`）衝突**：**不要**手動編輯文字內容。請先將自己的檔案備份至桌面（`.unity` 勿連同 `.meta` 一起備份），在 Git 工具中直接擇一保留單一完整版本，完成合併後再把另一方的修改重做或透過無 `.meta` 的備份場景疊加搬回。

---

## 5. 常用指令與防雷速查表

| 狀況 | 正確做法 | 絕對不要做 |
| :--- | :--- | :--- |
| **準備開始新功能** | 切回 `main` → Pull → 開新分支 | 直接在舊版或 `main` 上修改 |
| **Push 被 GitHub 拒絕** | 先執行 Pull 自動合併後再 Push | 使用 `git push --force` |
| **搬移 / 改名 / 刪除檔案** | 在 Unity 的 Project 視窗內操作 | 用作業系統檔案總管直接拖拉 |
| **需要修改 `MainScene.unity`** | 先在群組喊聲，或改用 Prefab 分工 | 兩人同時編輯同一個場景 |
| **Unity 執行中（Play Mode）** | 先停止 Play Mode 再同步 | 在執行中 Pull 或切換分支 |
