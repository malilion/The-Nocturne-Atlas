# 夜曲地圖集

[English](README.md) · **繁體中文**

**一個詞，長出一座月光下的魔法世界。**

輸入任何一個詞作為種子，世界便隨之成形：哥德式城堡、湖畔村莊、森林，還有遠方的遺跡。你可以像看電影一樣跟著導覽，也可以親自走進去，或從空中飛越，全程都在瀏覽器裡。

### [▶ 進入世界](https://malilion.github.io/The-Nocturne-Atlas/)

免費體驗，不必安裝，也不需要帳號。

[![白天的維拉城堡，塔樓四周漂浮著蠟燭](docs/screenshots/castle-day.png)](https://malilion.github.io/The-Nocturne-Atlas/)

## 你會遇見什麼

- **屬於你的世界。** 相同的種子永遠會重現同一個世界，把那個詞告訴朋友，就能分享同一個地方。
- **八處地標。** 維拉城堡、流明街村莊、鏡月湖、荊棘帷幕森林、星界尖塔、Umbravale 山脈、Orison 遺跡與霧岔車站。
- **三處室內場景。** 走進燭光搖曳的城堡大廳、霧岔候車廳與 Veyra 檔案圖書館。
- **一段小任務。** 在霧岔車站解讀班次板、與站務員 Elyra 交談，再把委託送往由種子決定的地標。
- **白天與黑夜。** 按一個鍵，天空、霧氣、光線、水面與音樂音量都會跟著改變。
- **原創音樂。** 〈Beyond the Mist〉預設靜音，由你決定何時開啟。

| | |
| --- | --- |
| ![夜晚的流明街村莊與噴泉](docs/screenshots/village.png) | ![白天的星界尖塔，四周漂浮著蠟燭](docs/screenshots/tower-day.png) |
| ![霧岔候車廳與發光的班次板](docs/screenshots/station-hall.png) | ![城堡大廳裡的漂浮蠟燭與旗幟](docs/screenshots/great-hall-day.png) |

<details>
<summary>全部十個場景的夜景與日景</summary>

以上畫面皆為實際場景截圖，使用種子 `MAGIC-001`、生成器 `2.9.0` 與中等畫質。

| 場景 | 夜晚 | 白天 |
| --- | --- | --- |
| 維拉城堡 | ![維拉城堡夜景](docs/screenshots/castle.png) | ![維拉城堡日景](docs/screenshots/castle-day.png) |
| 流明街村莊 | ![流明街村莊夜景](docs/screenshots/village.png) | ![流明街村莊日景](docs/screenshots/village-day.png) |
| 鏡月湖 | ![鏡月湖夜景](docs/screenshots/lake.png) | ![鏡月湖日景](docs/screenshots/lake-day.png) |
| 荊棘帷幕森林 | ![荊棘帷幕森林夜景](docs/screenshots/forest.png) | ![荊棘帷幕森林日景](docs/screenshots/forest-day.png) |
| 星界尖塔 | ![星界尖塔夜景](docs/screenshots/tower.png) | ![星界尖塔日景](docs/screenshots/tower-day.png) |
| 移動階梯中庭 | ![移動階梯中庭夜景](docs/screenshots/courtyard-stair.png) | ![移動階梯中庭日景](docs/screenshots/courtyard-stair-day.png) |
| 空中勘察 | ![空中勘察夜景](docs/screenshots/aerial.png) | ![空中勘察日景](docs/screenshots/aerial-day.png) |
| 城堡大廳 | ![城堡大廳夜景](docs/screenshots/great-hall.png) | ![城堡大廳日景](docs/screenshots/great-hall-day.png) |
| 霧岔候車廳 | ![霧岔候車廳夜景](docs/screenshots/station-hall.png) | ![霧岔候車廳日景](docs/screenshots/station-hall-day.png) |
| Veyra 檔案圖書館 | ![Veyra 檔案圖書館夜景](docs/screenshots/library-hall.png) | ![Veyra 檔案圖書館日景](docs/screenshots/library-hall-day.png) |

</details>

## 如何探索

1. 沿用預設種子，或輸入自己的詞，然後按下 **Enter realm**。
2. 抵達城堡後，按 `Space` 或 **Resume** 開始導覽，也可以從下方的場景列直接選擇地點。
3. 按 `M` 開啟聲音，按 `N` 切換日夜。

| 移動方式 | 按鍵 |
| --- | --- |
| 自動導覽 | `T`，再用 `Space` 暫停或繼續 |
| 行走 | `G`，點一下畫面後使用 `WASD`，按住 `Shift` 加速 |
| 飛行 | `F`，點一下畫面後使用 `WASD` 與 `Q`／`E`，按住 `Shift` 加速 |
| 環繞 | `O`，拖曳旋轉、滾輪縮放；`A` 可開關自動旋轉 |
| 釋放滑鼠 | `Esc` |

| 前往地點 | 按鍵 |
| --- | --- |
| 城堡、村莊、湖泊、森林、高塔、山脈、遺跡、車站 | `1`–`8` |
| 移動階梯中庭、空中勘察 | `9`、`0` |
| 城堡大廳、霧岔候車廳、Veyra 檔案圖書館 | `H`、`I`、`L` |
| 隨機產生新世界 | `R` |

**使用手機或平板時，** 可以透過導覽、場景列與環繞模式探索：單指拖曳旋轉，雙指縮放。行走與飛行需要鍵盤。操作介面為英文。

**如果畫面不順，** 請開啟 **HUD**，將畫質改為 Low。同一個面板也能減少鏡頭動態。

## 作品如何製作

《夜曲地圖集》直接以 Three.js 與 TypeScript 打造，外層使用 React 與 Next.js，並由 Vite 建置。建築、地形、水體、植被與居民都在瀏覽器中即時生成，沒有使用任何第三方模型、貼圖、角色或系列作品素材。

Shader、Instancing、距離串流、世界重建流程與生成器版本紀錄，請見[實作說明](docs/implementation-notes.zh-TW.md)。

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Code: MIT](https://img.shields.io/badge/Code-MIT-yellow.svg)
![Art and music: CC BY-NC 4.0](https://img.shields.io/badge/Art_%26_music-CC_BY--NC_4.0-lightgrey.svg)

### 在本機執行

請使用 Node.js 24。Node.js 22.13 以上也能建置，但測試指令無法在 Node.js 22 執行。

```bash
npm install
npm run dev
```

| 指令 | 用途 |
| --- | --- |
| `npm run build` | 建立正式版本 |
| `npm test` | 執行固定種子回歸測試 |
| `npm run lint` | 執行靜態檢查 |

## 署名與授權

作者：**Malilion** · [malilion.com](https://malilion.com) · [GitHub](https://github.com/malilion/The-Nocturne-Atlas)

| 內容 | 授權 | 簡單來說 |
| --- | --- | --- |
| 程式碼 | [MIT](LICENSE) | 保留授權聲明即可自由使用，包括商業用途 |
| 原創音樂、圖像與截圖 | [CC BY-NC 4.0](ASSETS_LICENSE.md) | 標示 Malilion 後可分享與改作，限非商業用途 |

© 2026 Malilion。第三方套件依其各自的授權條款。

---

<!-- malilion-ecosystem-footer -->
<p align="center"><sub>🦁 碼力獅 <a href="https://github.com/malilion">MaliLion</a> 生態系的一員 · <a href="https://malilion.com">malilion.com</a> · <a href="https://github.com/malilion?tab=repositories">更多作品</a></sub></p>
