# CLAUDE.md

這是給 Claude Code 在這個 repo 工作時看的說明。

## 專案是什麼

一個單頁網頁工具（頁面標題「我懶得帶電腦」），讓人不用帶電腦，就能在排練時用 iPhone、iPad 或任何瀏覽器接上 USB-C 錄音介面來：

- 錄短段落（take），錄完自動回放
- 看即時輸入或回放位置的頻譜，峰值會標上音名
- 看整段錄音的波形和時頻圖（spectrogram），點一下跳到那個位置，拖曳選一段來循環

介面文字全部是繁體中文（`lang="zh-Hant"`）。使用對象是在排練現場拿手機或平板的音樂人，所以觸控、大按鈕、iOS 相容性都很重要。

## 檔案結構

- `index.html`：全部的程式都在這一個檔案裡（約 850 行：HTML、`<style>`、`<script>`）。沒有框架，沒有建置步驟，沒有相依套件，也沒有測試。
- `.gitignore`：只忽略 `.DS_Store` 和 `.claude/`。

請維持單一檔案、不用相依套件的做法，除非使用者另有要求。

## 怎麼跑起來

直接用瀏覽器開 `index.html` 就行，但麥克風只在安全環境（https 或 `localhost`）下才能用：

```bash
python3 -m http.server 8000
```

然後開 `http://localhost:8000`。要在 iPhone 或 iPad 上測試，必須用 https 網址（例如 GitHub Pages 或通道服務），否則 `getUserMedia` 不能用。頁面會先載入一段合成的範例 take（`demo()`），所以沒有麥克風也能看頻譜和時頻圖。

Remote：`https://github.com/Yu-Chiang-Wang/rehearsal-playback`。

## 程式架構（`index.html` 的 `<script>`）

全域狀態集中在兩個物件：

- `S`：執行時狀態（AudioContext、串流、節點、錄音緩衝、`takes`、播放位置、循環範圍、目前畫面 `view: 'input' | 'take'`、`dirty` 重繪旗標等）。
- `set`：頻譜設定（`fft`、`fmin`、`fmax`、`dbMin`、`dbMax`、`smooth`）。

依區塊說明：

| 區塊 | 重點 |
|---|---|
| FFT | 自己寫的 radix-2 FFT（`getFFT` 依大小快取 bit-reverse 表、旋轉因子和 Hann 窗）。`spectrum(src, end, n, out)` 算出結尾在 `end` 的 n 個樣本的 dB 頻譜，0 dB 等於滿刻度正弦波。頻率軸用對數（`fToX` / `xToF`）。 |
| 色表 | `THEMES` 有 6 組配色（studio、tape、phosphor、neon、daylight、contrast），每組有 CSS 變數和時頻圖的色階 `sg`。`applyTheme` 設定 `:root` 變數，並用 `buildLUT` 建出 256 階 LUT。 |
| 音訊圖 | `ensureCtx` 建立 AudioContext、播放用的 `playGain`，並從 Blob URL 載入 AudioWorklet（`WORKLET` 字串裡的 `rec-proc`）。沒有 AudioWorklet 時退回 `ScriptProcessor`。`openInput` 呼叫 `getUserMedia` 時會關掉回音消除、降噪和自動增益，並要求 2 聲道。`wireInput` 接錄音節點，`routeLive` 依聲道選擇（`0`、`1`、`mix`）把訊號接到 `AnalyserNode`。 |
| 錄音 | `recPressed` → 倒數（`startCountdown`）→ `beginRec`。Worklet 每 4096 個樣本送一塊資料回來（`appendChunks`）。按停止時送 `'stop'`，worklet 把剩下的資料送完後回 `'done'`，再由 `finishTake` 組成 take。短於 0.2 秒的會丟掉。最多保留 `MAX_TAKES = 8` 段，只存在記憶體裡。 |
| 播放 | 每次播放都新建一個 `AudioBufferSourceNode`（take 的 `AudioBuffer` 會快取在 `t.buf`）。循環用 `src.loop` / `loopStart` / `loopEnd`，選取段落存在 `S.region`。播放位置由 `pos()` 從 `ctx.currentTime` 算出。播放或錄音時會用 Wake Lock 讓螢幕保持開啟。 |
| 分析 | `findPeaks` 找出最多 8 個峰值，用拋物線內插，並排除彼此相距不到 70 cents 的峰。`noteOf` 把頻率轉成音名。 |
| 繪圖 | `prep(canvas)` 處理 devicePixelRatio。`drawSpec` 畫頻譜和音名標籤。`buildSpectrogram` 在離屏 canvas 上分段算整個 take 的時頻圖（每段約 14 ms，用 `setTimeout` 讓出主執行緒，並用 `sg.job` 取消舊工作）。`drawTimeline` 畫波形、時頻圖、選取段落和播放頭。錄音時改用 `liveColumn` 讓時頻圖即時捲動。 |
| 主迴圈 | `frame()` 用 requestAnimationFrame 執行：更新音量表（含過載提示）和時鐘，算出頻譜後畫出來。停在 take 畫面又沒在播放時，用 `S.lastKey` 加上 `S.dirty` 略過重繪。 |
| UI 與事件 | `updateUI`、`renderTakes`，各個控制項的 handler，時間軸上的 pointer 拖曳選取（拖超過 8 px 才算拖曳，選取段落長於 0.15 秒時才會成立，並自動開啟循環），快捷鍵（空白鍵播放／暫停，`R` 錄音）。 |
| 設定記憶 | `remember()` 把設定控制項存到 `localStorage['rp-settings']`，配色存在 `localStorage['rp-theme']`。localStorage 的存取都包在 try/catch 裡。 |
| 裝置變動 | `devicechange` 時重新列出裝置。如果輸入裝置清單有變，或目前的音軌已經結束，就用系統預設輸入重新開啟（iPad 插上介面時會切過去）。錄音中不做這件事。另外每次 pointerdown 時，若 AudioContext 不是 running 狀態就 resume（iOS 切換音訊路徑時會中斷它）。 |

## 規則和注意事項

- **iOS Safari 是主要目標。** 動到音訊時要注意：AudioContext 必須在使用者手勢後 resume；`webkitAudioContext` 的退路；`setSinkId` 只有部分瀏覽器支援（輸出選單只在支援時顯示）；版面要用 safe-area insets；觸控目標至少 42 px。
- **不要把輸入即時送到輸出。** 這是刻意的設計，要邊錄邊聽請用介面的直接監聽。`recSink` 的 gain 是 0，只是為了讓錄音節點持續運作。
- **錄音一定要是原音：** `echoCancellation`、`noiseSuppression`、`autoGainControl` 都要保持 `false`。
- 改了 `set.fmin`、`fmax`、`dbMin`、聲道或配色，都必須重建時頻圖（`buildSpectrogram` 或 `rebuildSoon`），也要清掉 `waveCache` 和 `S.disp`。可以參考現有的 handler 怎麼做。
- 改了狀態之後要設 `S.dirty = true`，否則畫面靜止時不會重繪。
- 顏色一律用 CSS 變數或 `C.*`（目前的配色），不要寫死顏色值。新增配色時，`THEMES` 裡每個鍵都要補齊，包括 `wave` 和 `sg`。
- 介面文字和設定區 `.notes` 裡的使用說明都用繁體中文，功能有改時記得一起更新說明。
- 程式風格：精簡的單行寫法，`'use strict'`，用 `$ = id => document.getElementById(id)` 取元素，不用模組也不用 class（worklet 除外）。新程式碼請沿用這個風格。

## 已知的殘留

第一版有一個「泛音（harmonic）面板」，後來已經移除，但還留下一些東西，清理時可以順手拿掉：

- `levelNear()` 和 `noteOf()` 回傳的 `cents` 沒有地方用到。
- CSS 開頭的註解還寫著 harmonic side rail；`.timeline` 和 `details.settings` 上的 `grid-column` 是舊 grid 版面留下來的，現在已經沒有作用。
