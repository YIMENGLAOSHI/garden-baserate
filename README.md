# J4 基率平原检查器（SID-F8 机械化） · 千界花园（J 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-baserate/commits/main) · **千界花园 J4 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

任何二分类主张必须披露目标场景 prevalence；PPV 由披露基率复算，不得以 AUC/灵敏度冒充部署价值。未披露 ⇒ 主张受阻。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利判定：不立 —— 贝叶斯后验计算是教科书内容

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 基率平原检查器（SID-F8 机械化） |
| 所属体系 | 千界花园 J4 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 48 次提交 / 2026-12-15 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `SECURITY.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 状态与许可

- **状态**：🟢 活跃 —— GitHub `archived=false`，默认分支 `main`。上表「提交 / 最近推送」是 2026-12-15 的快照，之后每次提交都会改变它。
- **许可**：双许可，以 [LICENSE](LICENSE) 为准 —— 文档与模板（README、`docs/`、`templates/` 等）**CC BY 4.0**；源代码、脚本与测试（`tools/ppv.py`）**MIT**。GitHub 许可证识别结果为 Other（自定义双许可文本），不是单一 SPDX 许可证。
- **归属与安全**：体系归属与署名见 [NOTICE.md](NOTICE.md)；漏洞请按 [SECURITY.md](SECURITY.md) 私下报告，不要开公开 issue。

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 立项说明书、数据纪律、复用矩阵、结项前置清单 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写（当前仅表头，无判定行） |
| `patents/` | 专利判定说明（不立/模板/草案） |
| `tools/` | `ppv.py`：基率→PPV 复算器，含 VEA 案例自测 |

## 复现命令

```bash
# 语法自检与内置自测（与 CI 一致）
python3 -m compileall -q .
python3 tools/ppv.py --selftest

# 代入一条主张：基率 1%、灵敏度 0.9、特异度 0.95
python3 tools/ppv.py --prevalence 0.01 --sensitivity 0.9 --specificity 0.95
```

已在本机（Linux，Python 3.13）跑通：`--selftest` 输出 `selftest OK`，示例参数输出 `verdict=通过, ppv=0.153846`。CI 另有 structure 与 ledger validation 两步，见 `.github/workflows/ci.yml`。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-medfalsify](https://github.com/YIMENGLAOSHI/garden-medfalsify) | 医学主张披露 |
| [garden-forecast-null](https://github.com/YIMENGLAOSHI/garden-forecast-null) | 预测主张披露 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
