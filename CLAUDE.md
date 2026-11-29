# midas-curve-gen — 給接手的 Claude／AI

回覆使用者一律用台灣繁體中文。完整交接說明在書稿倉庫 midas-civil-book 的 CLAUDE.md（「與 midas-curve-gen 的耦合」一節）；改範例或 UI 要重拍書稿截圖。
Git：每次修改完成後直接 commit 並 push 到 main。推送前跑 `node tools/ci/run_tests.js`（驗收測試）、`node flow/test_flow.js`、`python3 tools/test_cable_pretension.py`。

## 瀏覽器支援政策（2026-11-29，依 Chrome Modern Web Guidance）

**Browser Support:** 最新兩版 Chrome／Edge／Firefox、Safari 17 以上（桌機為主；吊橋助手另考慮 iPad）。
Baseline「Widely available」的功能直接用；較新的功能要先偵測支援、退回現行做法，退路程式 ≤ 20 行、不加外部相依。
- 對話框一律用原生 `<dialog>`：遮罩視窗用 `maskDlg()`（照舊 appendChild，自動 showModal，Esc 關閉即移除）；
  訊息與確認用 `say()`、`ask()`、`msgDlg()`（非同步、依序排隊），**不要再用 `alert()`／`confirm()`／`prompt()`**。
  驗收測試要自動回答確認視窗時設 `window.__askAuto = true`。
- 吊橋助手的介面字型是宙黑體子集（`flow/build_fonts.py`），介面新增字要重跑。
