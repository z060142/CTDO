# CORTDO for CRYENGINE 5.7.1

Circular occluder ray-traced directional occlusion（CORTDO，縮寫 CTDO）：替換 CRYENGINE 原生 SSDO 的取樣方式。它留在渲染器原本的位置（同一個緩衝區、同一套光照程式碼），但量測結果比原生 SSDO 接近光線追蹤的遮蔽約五倍。

這個倉庫放的是對 CRYENGINE 5.7.1 的 patch、量測工具和設計筆記。[English](README.md)

![Sponza：CORTDO、LPV、HMAO、TSAA](docs/images/sponza_atrium.jpg)

左：沒有環境遮蔽。右：CORTDO。兩張的間接光都只有 LPV。

![無 AO 與 CORTDO](docs/images/lit_noao_vs_ctdo.jpg)

原生 SSDO（左）與 CORTDO（右）的遮蔽緩衝區：

![遮蔽緩衝區](docs/images/ao_buffer_ssdo_vs_ctdo.jpg)

## 這是什麼

`r_ssdoMethod` 選擇方向性遮蔽緩衝區的算法：

| 值 | 方法 |
|---|---|
| 0 | 原生 SSDO（未更動，預設） |
| 1 | CORTAO：移植自 Daniel Isheden 的[參考實作](https://github.com/theagentd/CORTAO)。深度緩衝區的取樣點變成圓盤，標記它擋住的固定射線，沒被標記的比例就是可見度 |
| 2 | CORTDO：用原生 SSDO 的解析球冠遮蔽量，CORTAO 的射線遮罩只用來修正遮蔽物彼此重疊的部分 |
| 3 | 螢幕空間參考解，把穿過深度緩衝區的射線累積很多幀，除錯用 |
| 4 | 實驗性：畫面用原生 SSDO（方法 0），CORTDO 的精簡版只畫給 SVOGI 的射線遮罩（`r_ssdoCTVoxelHandoff`），不濾波，射線每幀變動 |

方法 1 和 2 共用：

- 16x16 交錯取樣圖樣加兩段邊緣感知的 4x4 濾波，沒有時間性抗鋸齒也看不到噪點
- 自有的時間累積（`r_ssdoCTTemporal`），做法比照引擎的時間性抗鋸齒：歷史依鏡頭和移動物體的速度重投影，再依鄰域的標準差裁切。SMAA 2TX 和 TSAA 下它也照常運作，引擎的抗鋸齒接著處理它的結果（2026-12-31 之前在這兩個模式下會自動停用；要那個行為就設 `r_ssdoCTTemporal 0`）
- HMAO 和原生 SSDO 一樣會套用

CORTDO 另外有法線貼圖細節的遮蔽（`r_ssdoCTDetail`）：原生 SSDO 會顯示的磚縫、刮痕都保留。CORTAO 維持單純的移植，沒有這一項。

其他部分沒有更動：結果寫進同一個 bent normal 目標，tiled shading 照原本的方式套用。

## 量測結果

對光線追蹤的幾何真值（全是方塊的測試關卡，每個像素的遮蔽由擷取到的世界座標離線追蹤），1280x720、半徑 1 公尺、16 個取樣、不開時間性 AA：

| 方法 | 均方誤差 x1e4 | 偏差 | 顆粒 x1e3 | 斑塊 x1e3 |
|---|---|---|---|---|
| 原生 SSDO | 41.73 | +0.0165 | 2.14 | 2.98 |
| CORTAO | 7.24 | +0.0009 | 1.39 | 2.19 |
| CORTDO | 8.22 | +0.0027 | 1.02 | 1.84 |
| CORTAO，時間累積 | 6.80 | +0.0011 | 1.53 | 2.56 |
| CORTDO，時間累積 | 7.60 | +0.0028 | 1.12 | 2.15 |

鏡頭以每秒 6 公尺移動後停下，4 到 8 幀內誤差就回到靜止時的水準。量測方法與沒涵蓋的部分見 [docs/CORTDO-design.zh-TW.md](docs/CORTDO-design.zh-TW.md)。

## SVOGI 交接（實驗性）

從 `svogi-handoff` 分支起，在 CORTDO 之外另外改了體素 GI（SVOGI，`e_svoTI_*`）的漫射追蹤。只要 CORTDO、不想動 SVOGI 的話用 `main`。

![Cornell box：原版 SVOGI 與交接](docs/images/svogi_cornell_stock_vs_handoff.jpg)

預設精度的 SVOGI（左）與開啟交接（右）。

![Bistro：原版 SVOGI 與交接加挖空](docs/images/svogi_bistro_stock_vs_handoff_carve.jpg)

原版 SVOGI（左）與交接 1 加挖空（右）。整體亮度相同，凹處不再悶暗，機車和立牌底下有了接觸陰影。

有反彈光的模式（`e_svoTI_IntegrationMode` 1 和 2，多次反彈）也在這兩個場景實際跑過，交接、反彈光、挖空全開：

![Cornell box：多次反彈、交接與挖空](docs/images/svogi_cornell_bounces.jpg)

![Bistro：多次反彈、交接與挖空](docs/images/svogi_bistro_bounces.jpg)

SVOGI 的體素比幾何粗也比幾何厚，所以凹處過暗、小物件擋不住光、體素的資料會滲到牆的另一側。這個分支讓它的漫射射線取用 CORTDO 的射線遮罩：

- **交接**（`r_ssdoCTVoxelHandoff`）：射線的前 `r_ssdoCTRadius` 公尺由遮罩決定。被螢幕上的遮蔽物擋住的射線就此結束；確定暢通的射線從遮罩半徑之後才開始追體素；遮罩判定不了的（畫面外、藏在更近的表面後面）照原版追體素。
- **螢幕空間體素挖空**（`r_ssdoCTVoxelHandoffCarve`）：追蹤時，凡是落在鏡頭看得穿的位置（深度緩衝之前）的體素取樣一律視為空的。體素資料本身不變。
- **反彈光**（`r_ssdoCTVoxelHandoffBounce`）：有反彈光的模式下，被擋住的射線從上一幀的畫面取擋住它的表面的顏色。

開啟方式：

```
r_ssdoMethod 2
r_ssdoCTVoxelHandoff 1
r_ssdoCTVoxelHandoffCarve 1
```

對「SVOGI 的射線如果完全準確會輸出什麼」的真值，只算天光遮蔽，均方誤差 x1e4：

| 設定 | 遠視角 | 近視角 |
|---|---|---|
| SVOGI 原版 | 190.3 | 378.1 |
| SVOGI × CORTDO（引擎原本的疊法） | 284.0 | 498.9 |
| 交接 1 | 57.1 | 145.3 |
| 只開挖空 | 25.7 | 46.9 |
| 交接 1 + 挖空 | 13.5 | 25.7 |
| 交接 2 + 挖空 | 15.7 | 16.3 |

做法、量測方法、試過後移除的變體和沒涵蓋的部分見 [docs/SVOGI-handoff.zh-TW.md](docs/SVOGI-handoff.zh-TW.md)。

## 廣角深度

在 SVOGI 交接之外，這個分支也讓 CORTAO 和 CORTDO 算得到畫面外的遮蔽物。它不需要 SVOGI。

![Sponza 獅子牆：基準、關閉、開啟近層](docs/images/wide_depth_sponza_lion.jpg)

遮蔽緩衝區。左：基準（同一個位置用兩倍視角畫出來再裁中央，所以畫面外的幾何它都看得到）。中：關閉，下緣和兩側的遮蔽消失。右：開啟近層。

螢幕空間的遮蔽只認得深度緩衝區裡有的東西。取樣點一落到畫面外就沒有資料，所以畫面邊緣的遮蔽會變淡，鏡頭一轉遮蔽跟著變；貼近物體時半徑在螢幕上變大，受影響的範圍也跟著變大。

這個分支從鏡頭的位置、用更寬的視角另外畫一到兩張只有深度的圖（借用太陽陰影的管線），取樣點出了畫面就改讀它們：

- **近層**（`r_ssdoCTWideDepth 1`）：兩倍於畫面的範圍，只畫到大約十倍半徑的距離。
- **遠層**（`r_ssdoCTWideDepth 2`）：再加一張 1.25 倍範圍、畫得更遠的。在量過的視角裡它沒有比只開近層更好。
- **螢幕半徑上限**：`r_ssdoCTMaxScreenRadius` 的上限從 0.5 提高到 2，近層的範圍會跟著它放大（最多 4.5 倍）。貼近物體時遮蔽消失，是這個上限在作用，不是半徑。

開啟方式（需要一個有陰影的太陽）：

```
r_ssdoMethod 2
r_ssdoCTWideDepth 1
r_ssdoCTMaxScreenRadius 0.6
```

畫面邊緣一圈的均方誤差 x1e4（對上面說的基準），關閉 → 只開近層：

| 視角 | 左 | 右 | 上 | 下 |
|---|---|---|---|---|
| Sponza 庭院，平視 | 37 → 0.6 | 358 → 1.9 | 45 → 1.6 | 68 → 3.1 |
| Sponza 獅子牆，平視 | 232 → 0.5 | 265 → 0.9 | 0.2 → 0.1 | 747 → 0.7 |
| Sponza 庭院，朝下 45° | 48 → 0.7 | 150 → 3.1 | 37 → 4.8 | 31 → 0.1 |
| Sponza 庭院，朝上 35° | 19 → 0.7 | 242 → 4.1 | 31 → 1.4 | 48 → 5.2 |

Sponza 1600x900 下多花大約 0.1 到 0.3 毫秒。做法、量測方法和沒涵蓋的部分見 [docs/wide-depth.zh-TW.md](docs/wide-depth.zh-TW.md)。

## 套用 patch

patch 改了 3D 引擎、渲染器和 shader 的 25 個檔案（CORTDO 和 SVOGI 交接的十個，加上廣角深度的十五個）：

```
Code/CryEngine/Cry3DEngine/3dEngine.cpp
Code/CryEngine/Cry3DEngine/LightEntity.cpp
Code/CryEngine/Cry3DEngine/LightEntity.h
Code/CryEngine/Cry3DEngine/ObjectsTree.cpp
Code/CryEngine/Cry3DEngine/ObjectsTree.h
Code/CryEngine/Cry3DEngine/cvars.cpp
Code/CryEngine/Cry3DEngine/terrain.cpp
Code/CryEngine/Cry3DEngine/terrain_sector_render.cpp
Code/CryEngine/RenderDll/Common/RenderView.cpp
Code/CryEngine/RenderDll/Common/RenderView.h
Code/CryEngine/RenderDll/Common/RendererCVars.cpp
Code/CryEngine/RenderDll/Common/RendererCVars.h
Code/CryEngine/RenderDll/Common/Shadow_Renderer.h
Code/CryEngine/RenderDll/XRenderD3D9/D3DShadows.cpp
Code/CryEngine/RenderDll/XRenderD3D9/D3D_SVO.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ScreenSpaceObscurance.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ScreenSpaceObscurance.h
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ShadowMap.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ShadowMap.h
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/StandardGraphicsPipeline.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/TiledShading.cpp
Engine/Shaders/HWScripts/CryFX/CommonSVO.cfi
Engine/Shaders/HWScripts/CryFX/CommonShadowGenPass.cfi
Engine/Shaders/HWScripts/CryFX/DeferredShading.cfx
Engine/Shaders/HWScripts/CryFX/Total_Illumination.cfx
```

在 CRYENGINE 5.7.1 原始碼的根目錄：

```
git apply --check path/to/CORTDO/patches/cortdo-wide-depth-cryengine-5.7.1.patch
git apply path/to/CORTDO/patches/cortdo-wide-depth-cryengine-5.7.1.patch
```

接著重新建置 `Cry3DEngine` 和渲染器模組（`CryRenderD3D11`、`CryRenderD3D12`、`CryRenderVulkan`），其他模組不用動。patch 包含 `main` 的全部內容，套在乾淨的 5.7.1 上，不要和 `main` 的 patch 疊著套。patch 檔的換行和 git 裡的引擎原始碼一致（LF），不要讓編輯器或 git 轉換它。

要在引擎的二進位安裝上試用，把 `Cry3DEngine.dll` 和三個渲染器 DLL 複製到 `bin/win_x64`，把 `DeferredShading.cfx`、`Total_Illumination.cfx`、`CommonSVO.cfi`、`CommonShadowGenPass.cfi` 當成散檔放到 `engine/Shaders/HWScripts/CryFX/`。`Tools/SSDOEval/ssdo_eval.py deploy` 會做這件事。

## Console 變數

| cvar | 預設 | |
|---|---|---|
| `r_ssdoMethod` | 0 | 0 SSDO、1 CORTAO、2 CORTDO、3 參考解、4 SSDO 加給 SVOGI 的 CORTDO 遮罩 |
| `r_ssdoCTQuality` | 2 | 每像素取樣數：0 到 4 對應 8、12、16、24、32 |
| `r_ssdoCTRadius` | 1.5 | 半徑（公尺） |
| `r_ssdoCTMaxScreenRadius` | 0.3 | 半徑在螢幕上的上限（畫面高度的比例，0.01 到 2）。貼近物體時是它在限制半徑；超過 0.4 需要 `r_ssdoCTWideDepth` |
| `r_ssdoCTWideDepth` | 0 | 畫面外的深度，給方法 1、2 用，需要有陰影的太陽。1 近層（兩倍畫面範圍）、2 再加遠層（1.25 倍） |
| `r_ssdoCTWideDepthResolution` | 1024 | 每一層的解析度 |
| `r_ssdoCTWideDepthNearDistance`、`r_ssdoCTWideDepthFarDistance` | 0、0 | 近層、遠層畫多遠（公尺）。0 是自動：近層大約十倍 `r_ssdoCTRadius`，遠層是近層的四倍 |
| `r_ssdoCTTemporal` | 1 | 自有的時間累積，SMAA 2TX 和 TSAA 下也運作 |
| `r_ssdoCTTemporalFrames` | 8 | 累積長度（幀） |
| `r_ssdoCTDetail` | 2 | 法線貼圖細節的遮蔽，只作用在 CORTDO。1 是解析值，0 關閉，3 大約是原生 SSDO 顯示的程度 |
| `r_ssdoCTOverlap` | 2 | CORTDO 的重疊修正：0 無、1 逐遮蔽物、2 全域 |
| `r_ssdoCTRays` | 32 | 重疊遮罩的射線數：16、32、64 |
| `r_ssdoCTPattern` | 2 | 0 自動、1 4x4、2 16x16 |
| `r_ssdoCTBackfaceBoost` | 0.5 | 背面遮蔽物延伸的程度 |
| `r_ssdoCTAmountDirect` | 1.8 | 方法 1 到 3 對直射光的強度 |
| `r_ssdoCTAmountReflection` | 1.8 | 方法 1 到 3 對探針反射的強度 |
| `r_ssdoCTVoxelHandoff` | 0 | SVOGI 的漫射射線取用 CORTDO 的遮罩，需要 `r_ssdoMethod 2` 或 `4` 和 `r_ssdoCTRays 32`。1 三態、2 兩態（判定不了的當成暢通） |
| `r_ssdoCTVoxelHandoffBounce` | 1 | 被擋住的射線從上一幀取反彈光，只在 `e_svoTI_IntegrationMode` 1、2 有作用 |
| `r_ssdoCTVoxelHandoffCarve` | 0 | 螢幕空間體素挖空。為交接 1、2 設計；單獨開時遮蔽物旁會偏亮 |
| `r_ssdoDebug` | 0 | 1 顯示可見度、2 顯示遮蔽方向；12 到 16 檢查廣角深度的兩層 |
| `r_ssdoRefThickness`、`r_ssdoRefFrames` | 1.0、256 | 參考解用 |

原有的 `r_ssdo`、`r_ssdoAmountAmbient` 對所有方法都有效。`r_ssdoAmountDirect` 和 `r_ssdoAmountReflection` 只作用在原生 SSDO，它的外觀不變；新方法用上面那兩個 cvar。

預設值是在遊戲關卡裡用眼睛調出來的一組，不是量測用的那一組。`Tools/SSDOEval/defaults_measured.cfg` 保存了原本的值，上面的數字就是用那一組量的（`r_ssdoCTDetail` 3、自動圖樣、強度同原生 SSDO）。

## 工具

`Tools/SSDOEval` 放到引擎原始碼的相同位置。用 [uv](https://docs.astral.sh/uv/) 執行：

```
uv run Tools/SSDOEval/check_shader.py                               # 用 fxc 編譯 shader 區段，並檢查 CryFX 解析不了的寫法
uv run Tools/SSDOEval/ssdo_eval.py setup  --engine <二進位引擎目錄>  # 建立測試專案
uv run Tools/SSDOEval/ssdo_eval.py deploy --engine <二進位引擎目錄>
uv run Tools/SSDOEval/ssdo_eval.py suite  --engine <二進位引擎目錄>  # 靜態鏡頭對幾何真值
uv run Tools/SSDOEval/ssdo_eval.py sweep  --engine <二進位引擎目錄>  # 背面延伸與時間累積長度，一次掃一個值
uv run Tools/SSDOEval/ssdo_eval.py motion --engine <二進位引擎目錄>  # 移動鏡頭與閃爍
uv run Tools/SSDOEval/svogi_eval.py setup --engine <二進位引擎目錄>  # 方塊標成靜態體素化的測試專案
uv run Tools/SSDOEval/svogi_eval.py suite --engine <二進位引擎目錄>  # SVOGI 開關交接與挖空，對真值（--view far|close）
uv run Tools/SSDOEval/svogi_eval.py split --engine <二進位引擎目錄>  # 被擋的射線，擋它的表面在畫面內、畫面外還是被遮住
uv run Tools/SSDOEval/cornell_box.py setup --engine <二進位引擎目錄> # Cornell box 專案
uv run Tools/SSDOEval/cornell_box.py play  --engine <二進位引擎目錄> # 開啟啟動器並打開 SVOGI，其餘用 console
```

uv 的安裝方式見其官方文件（Windows：`powershell -c "irm https://astral.sh/uv/install.ps1 | iex"`）。

## 已知限制

- 只在 DX11 執行過。DX12 和 Vulkan 能編譯，但沒有實際跑過。
- 量測是在遊戲啟動器裡、不開抗鋸齒做的。TSAA 下關閉自有累積時，CORTAO 和 CORTDO 在某個遊戲關卡的細碎幾何上比原生 SSDO 多一點閃動，原因還沒查。
- 自有累積和 SMAA 2TX、TSAA 一起運作只在 Sponza 量過（設計文件 10.13）：打光後的畫面兩邊量不到值得一提的差別，遮蔽緩衝軟 5% 到 8%，鏡頭停下後收斂得慢一些。移動物體、編輯器和耗時沒有量。
- 時間累積會讀速度緩衝處理移動的物體，但這一點還沒量過：測試場景裡沒有會動的東西。
- GPU 耗時還沒量。
- SVOGI 交接：D3D12 和 Vulkan 在 SVOGI 的測試場景裡會當掉，但引擎原版的 DLL 在同一處也當，所以這兩個後端沒有驗證到。
- SVOGI 交接：鏡頭拉遠後額外的準確度會消退（4.6 公尺時誤差是原版的十三分之一，24.6 公尺時剩一半弱），主要受 `e_svoTI_ResScaleBase` 限制。有反彈光的模式 1、2 是用眼睛在 Cornell box 和 Bistro 裡檢查的，沒有對真值量測；動態物件和移動中的穩定性也沒有量測。
- 廣角深度：只在遊戲啟動器、DX11、靜止鏡頭下量過；植被和角色在畫面外時有沒有進深度圖沒有測；螢幕半徑上限調高後的效能和雜訊沒有量；Bistro 沒有測。
- 廣角深度：沒有太陽或太陽不投影的關卡裡它不會作用。
- 同樣的強度下，新方法在遮蔽物旁對直射光的壓暗比原生 SSDO 多，因為接觸遮蔽比較強。
- 低面數的曲面上，法線細節項也會算到頂點法線和面法線的差異，還沒在這類模型上檢查。

## 致謝與授權

- CORTAO 移植自 CORTAO 的參考實作，Copyright (c) 2026 Daniel Isheden，MIT 授權，見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- patch 修改 CRYENGINE 的原始碼，並含有其中的程式行作為上下文。使用它需要 CRYENGINE 的授權，並受 CRYENGINE 授權合約約束。
- 截圖裡的 Sponza 模型屬於 Crytek，來自 Khronos 的 glTF 範例模型，不在這個倉庫裡。
- 截圖裡的 Bistro 場景是 Amazon Lumberyard Bistro（Open Research Content Archive，CC BY 4.0），不在這個倉庫裡。
