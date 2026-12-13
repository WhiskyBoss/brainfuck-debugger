# Brainfuck 除錯器 Brainfuck Debugger

單檔網站（`index.html`，無外部相依）：Brainfuck 直譯器與除錯器。

- 編輯器 + 預設範例（Hello World、Cat、A–Z、0–9、相加、乘法）
- 執行／暫停／單步／速度調整、中斷點（點按指令切換）
- 紙帶檢視（指標高亮）、輸入／輸出、指令計數
- 迴圈 `[ ]` 配對驗證

語意選擇（頁面已標示）：8 位元格子環繞、30,000 格紙帶且指標環繞、EOF 時 `,` 設 0、非指令字元為註解。

`window.__app` 暴露 `createVM` / `run` / `step` / `state` / `validate` / `compile` 供測試。僅供教育用途。
