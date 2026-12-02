# RM27 Tracking RK3576 — ROADMAP

| 節點 | 狀態與依賴 |
|---|---|
| 視覺組main交付（2026-11-26） | **已發布main** `8ac514ff27156c75bca974ec821d2de1559b3a36`，保留review `a373bde`與舊main歷史；62 host tests PASS，父倉發布後clone及子模組身份核對PASS。本次文件對齊讀保存收據及本機commit，未重新查遠端或重跑。`codex/vision-team-review`保留歷史快照，協作入口改main |
| 通用採集、預處理、原始錄製與回放 | 已有 [host／wheel 回歸](../../README.md#validation-and-remaining-hardware-requirements) |
| ARM64 | [QEMU runtime 及 ABI 證據](../../README.md#arm64-installation-and-verified-scope) 各有原範圍，不能作為實板性能 |
| 固定錄製漏檢階段診斷（2026-11-23） | [有界 opt-in 診斷與離線比較](../../README.md#offline-stage-diagnostics) 已實作；PC 三種模式各1,281幀非計時一致，無新增掉幀。16均勻人工樣本仍0/16，框內1,560峰值全為外觀拒絕，未調參；3補充陽性分開計分。實板新版與一般化品質尚未驗收 |
| RK3576 取像與標定 | [USB開發相機已有實板取像／detector／錄製證據](../../README.md#rk3576-camera-evidence-and-first-boot)，由parent ONB-P1／ONB-PERCEPTION-02記錄；OS04A10／最終載板BSP、Camera–IMU時序、標定與持續運行仍需獨立驗收 |

[需求與驗收](SPEC.md)｜[設計](DESIGN.md)。Onboard P1 的整合結果由 Onboard 維護。
