# 拾景 ScenePlease

> 一個以「海、島、旅途中的風景」為主題的 Unity 3D 場景專題。
> 把那些走過就散掉的景色，用互動的方式留下來。

---

## 關於這個專案

**拾景** 是一個 Unity 製作的 3D 場景作品。畫面圍繞著夜晚的海島、燈籠、煙火與霧氣，
玩家可以在場景中自由移動、轉動鏡頭，感受一趟安靜而緩慢的旅程。

這個專案從 2025 年的課堂作業一路長成一個完整的場景，中間經歷了：

- 把地面、島嶼、海面一塊一塊拼起來
- 加上日夜交替、霧氣、風的晃動效果
- 塞進鳥群、魚群，讓場景不會太安靜
- 最後把燈光、天空、煙火調到「差不多可以了」的狀態

## 主要場景

打開專案後請載入 **`Assets/0503unity-testclasseshomework_FIXED.unity`**，
這是 Build Settings 裡唯一勾選的正式場景。

| 場景檔 | 說明 |
| --- | --- |
| `Assets/0503unity-testclasseshomework_FIXED.unity` | **主要場景（最新、最完整）** |
| `Assets/0503unity-testclasseshomework.unity` | 上一版，保留做對照 |
| `Assets/0501.unity` | 更早的版本 |
| `Assets/427newproject.unity` | 最早期的測試場景 |

## 環境需求

| 項目 | 版本 |
| --- | --- |
| Unity Editor | **2022.3.59f1**（Revision `630718f645a5`） |
| 渲染管線 | Universal Render Pipeline (URP) 14.0.12 |
| 平台 | Windows |

> 建議用 Unity Hub 安裝 **2022.3.x LTS** 系列，並包含 Windows Build Support。

## 怎麼跑起來

```bash
# 1. Clone（專案含大檔案，第一次會載一下子）
git clone https://github.com/yukauchi0v0/ScenePlease.git
cd ScenePlease

# 2. 用 Unity Hub 以 2022.3.59f1 開啟資料夾
# 3. 打開 Assets/0503unity-testclasseshomework_FIXED.unity
# 4. 按 Play
```

第一次開啟時 Unity 會重新建立 `Library/` 並匯入資產，可能需要幾分鐘。
`Library/`、`Temp/`、`Logs/`、`UserSettings/` 都已列在 `.gitignore` 裡，**不需要也不要**提交。

## 使用到的套件

### Unity 官方
- **Universal Render Pipeline** `14.0.12` — 主要渲染管線
- **TextMeshPro** `3.0.7` — 字幕、UI 文字（中文用 `ZZZZH-TW` 字型）
- **ProBuilder** `5.2.4` — 場景裡的臨時幾何體
- **Timeline** `1.7.6` — 演出時間軸
- **Post Processing** `3.4.0` — 景深、Bloom 等後處理

### 第三方
- **SUIMONO Water System 2** — 海面、水下霧、浮力
- **#NVJOB Boids** — 鳥群與魚群的群集行為
- **Vefects** — 拖尾、粒子特效
- **Keijiro MINIS** `jp.keijiro.minis` `1.0.10` — 用 MIDI 控制器即時調整參數
  （需要透過 scoped registry 從 npm 取得，`Packages/manifest.json` 已設定好）
- **Fantasy Skybox FREE / Pixel Skies / Customizable Skybox** — 天空盒
- **Jiggly Bubble Free / NamuFX / Yazimo / BrokenVector** — 泡泡、貼圖與場景小物

## 專案結構

```
ScenePlease/
├── Assets/
│   ├── 0503unity-testclasseshomework_FIXED.unity   ← 主場景
│   ├── 海/ 島1/ 島2/ 中間/ 新中間/ 新新中間/        ← 場景的地形與拼件
│   ├── SUIMONO - WATER SYSTEM 2/                   ← 水系統
│   ├── Fireworks/                                  ← 自製煙火（火箭、爆竹）
│   ├── Scenes/                                     ← 測試用場景
│   ├── #NVJOB Boids/                               ← 鳥群魚群
│   ├── 3D物件/ Materials/ Image/                   ← 素材
│   └── *.cs                                        ← 自製腳本（見下）
├── Packages/manifest.json                          ← 套件清單
├── ProjectSettings/                                ← 專案設定（版本、Build 場景、Tag）
├── .gitignore                                      ← 標準 Unity 忽略規則
└── README.md
```

## 自製腳本

場景裡自己寫的邏輯都放在 `Assets/` 根目錄：

| 檔案 | 用途 |
| --- | --- |
| `cameractrl.cs` | 鏡頭控制 |
| `CameraWindShake.cs` | 鏡頭隨風晃動 |
| `Day And Night.cs` | 日夜循環 |
| `DynamicLightController.cs` | 動態燈光調控 |
| `Boxman.cs` / `myboxman.cs` | 角色（方塊人）行為 |
| `DNAAnimator.cs` | 角色動畫 |
| `LogoFade.cs` | 開場 Logo 淡入淡出 |
| `FULLSCREEN.cs` | 全螢幕切換 |
| `ADD.cs` | 物件加載 |
| `deleteMyobject.cs` / `Destory.cs` | 物件回收 |
| `MonoBehaviour.cs` | 共用基底 |
| `Fireworks/Rocket 1~5/Script/Rocket1~5.cs` | 火箭煙火 |
| `Fireworks/Firecracker 1~3/Script/Firecracker1~3.cs` | 爆竹煙火 |

## 音樂與素材

場景裡的音樂皆為個人聆聽用途的暫用素材：

- `Deep Diving.mp3`
- `WurtS - Talking Box (Dirty Pop Remix) (Music Video).mp3`
- `贝贝_在雨夜乘上一列老式火车.mp3`
- `𝐂𝐥𝐚𝐬𝐬𝐢𝐜𝐚𝐥 𝐏𝐥𝐚𝐲𝐥𝐢𝐬𝐭 「静谧松雨，专注的最佳古典乐」.mp3`

字型使用 `ZZZZH-TW.TTF`（繁體中文）。

> ⚠️ 若要把這個專案公開釋出或商用，這些音樂需要換成有授權的素材。

## 進度

- [x] 島嶼、地面、海面拼合
- [x] 日夜循環與天空
- [x] 海面與水下效果（SUIMONO）
- [x] 鳥群、魚群
- [x] 煙火特效
- [x] 鏡頭晃動與風感
- [x] 燈光與天空調整
- [ ] 音效與配樂定稿
- [ ] 打包發布

## 授權

個人專題作品，程式與場景內容為原作者所有。
第三方套件與素材版權各自歸原提供者。

---

Made with 🌊 by [@yukauchi0v0](https://github.com/yukauchi0v0)
