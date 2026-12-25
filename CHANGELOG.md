# CHANGELOG

所有重要变更记录于此。格式参考 Keep a Changelog。

## [2.2.0] - 2026-12-25

### Added（新增）
- 学生端「签到签退」页面：显示教师设定的签到/签退时间区间、当前时间、我的状态与签到/签退时间，并提供签到、签退按钮（仅在对应时段且未重复操作时可用）。
- 教师端「签到 / 签退时间区间」设置：签到开始/结束、签退开始/结束四个 `HH:MM` 时间输入，支持保存与「恢复全天开放」，按课堂号隔离并自动同步至学生端。
- 教师端「学生签到 / 签退实时记录」表：学生昵称、名单匹配、签到时间、签退时间、迟到/早退/正常判定，以及「实时已签到 / 待签退 / 已签退」统计条；通过 1.5 秒轮询自动更新，无需手动刷新。
- 云端接口契约新增 `setAttendanceWindow / getAttendanceWindow / checkIn / checkOut / fetchAttendance`，`mock-cloud.js` 与 `classflow-cloud.js` 同步实现；新增 `cf_attendance_window`、`cf_attendance` 两类数据。
- `tests/test-attendance.js`：27 项专项断言，覆盖时段校验、权限隔离、签到签退与跨端自动更新。

### Changed（修改）
- `classroom.js`：导航中学生端首位为「签到签退」；考勤统计条并入实时签到计数；签到/签退后立即刷新本地状态并触发教师端轮询同步。
- 全套自动化测试由 7 套 113 项扩充为 8 套 **140/140 PASS**。

## [2.1.0] - 2026-12-24

### Added（新增）
- 教师口令自定义（仅 SHA-256 摘要落盘，默认口令向后兼容）与教师课堂号设置（同浏览器学生端自动带出）。
- 随堂测验答题时限（`duration_sec` / `deadline`、学生端倒计时、云端超时拒收）。
- 学生端「答题统计」：按云端答卷区分已答 / 未答、个人正确率、对错明细、未答题一键跳转。
- 自动模拟学生弹幕（按名单姓名每 3 秒模拟一位同学发言，单人演示用）。
- 弹幕隐藏撤销：`restoreDanmaku(id)`、`restoreAllDm()`，教师端保留「已隐藏 / 恢复显示」防误触，学生端自然隐藏。
- `交付物清单.md`：对照任务书 §1.4 的 D1–D8 逐项核对表与提交前自查项。

### Changed（修改）
- `classroom.js`：考勤统计条实时刷新、弹幕角色标记、导入弹窗 `[hidden]` 修复、弹幕内存列表与云端可见性校准。
- `mock-cloud.js` / `classflow-cloud.js`：接口契约同步新增 `restoreDanmaku`，保持两套云端可无缝切换。
- `README.md`、`ISSUE提交模板.md`、`07-部署交付.md`、`03-总体设计.md`、`06-测试报告.md`：交付物清单命名与任务书 §1.4 对齐，复核命令与测试结果更新为最新。

### 验证命令与结果
| 命令 | 结果 |
| --- | --- |
| `node tests/run-tests.js` | PASS 21/21 |
| `node tests/smoke-ui.js` | PASS 28/28 |
| `node tests/test-teacher-code.js` | PASS 12/12 |
| `node tests/test-quiz-timer.js` | PASS 6/6 |
| `node tests/test-entry.js` | PASS 15/15 |
| `node tests/test-student-stats.js` | PASS 11/11 |
| `node tests/test-dm-hide.js` | PASS 20/20 |
| 合计 | **113/113 PASS** |

## [2.0.0] - 2026-12-18

### Added（新增）
- `index.html`：重做最终呈现——从"成果汇报页"改为**可直接操作的完整课堂互动系统**，覆盖情境设定中的名单/考勤/弹幕/发题答题/统计/鉴权/入仓/点名。
- `05-实施成果/classroom.js`：主应用，把 4 个 lib 模块组装为可运行系统（进入课堂、导入预览、考勤、弹幕、发题、答题、统计、入仓、点名）。
- `05-实施成果/mock-cloud.js`：本地模拟云端，与 `classflow-cloud.js` 同 8 方法接口契约 + poll 机制，数据存 localStorage、按课堂号隔离（考试期禁止写线上生产数据）。
- `tests/smoke-ui.js`：轻量 DOM mock 的 UI 全流程冒烟测试（22 项断言）。

### Changed（修改）
- `README.md`：入口说明改为"可操作课堂互动系统"，补充运行方式、功能对照表与三套复核命令。
- 变更原因：按要求「网页内容为情境设定中的要求、代码围绕情境设定编写」，将静态汇报页替换为对情境设定中 ClassFlow 能力的真实实现，使现场演示可直接操作。

### 验证命令与结果
| 命令 | 结果 |
| --- | --- |
| `node --check classroom.js` | PASS |
| `node --check mock-cloud.js` | PASS |
| `node tests/run-tests.js` | PASS 21/21 |
| `node tests/smoke-ui.js` | PASS 22/22 |
| `curl` 页面与 6 个脚本资源 | 全部 HTTP 200 |

## [1.1.0] - 2026-12-18

### Added（新增）
- `lib/sha256.js`：同步 SHA-256 摘要（UMD，浏览器/Node 双环境），支撑 A3。
- `lib/roster-validator.js`：名单健壮性校验（重复/非法学号、专业缺省、汇总），支撑 A1。
- `lib/stats.js`：答题统计、CSV 导出、可复现随机点名、重复作答识别，支撑 A4/A5。
- `lib/archive.js`：课堂数据入仓批次生成与学号脱敏，支撑 A5。
- `embed-demo/`：数字教材内嵌随堂测演示页与组件，覆盖重点方向 4。
- `tests/run-tests.js`：零依赖自动化测试脚本（21 项断言）。

### Changed（修改）
- `classflow.js`：
  - `renderPreview()`/`confirmImport()`：接入健壮性校验，非法/重复行高亮并跳过，专业缺省填「未填写」，导入汇总"成功 N / 跳过 M"。
  - `showImportSuccess()`：显示跳过明细与「数据入仓」入口。
  - `startLiveSync()`：seen 集合去重、失败降级、先停后启防叠加。
  - `enterLive()`：教师凭据改摘要校验 + 一次性课堂码提示。
  - `showStats()`：选项占比/正确率/空状态/CSV 导出。
  - 新增 `exportStatsCsv()`/`openArchivePanel()`/`openRandomCall()` 等。
- `classflow-cloud.js`：
  - 移除 `teacherCode` 明文，改 `teacherDigest`，新增 `issueOneTimeCode()`/`getOneTimeCode()`。
  - `poll()` 增加 opts（onError/onDegrade）、可见性补拉、失败停空转、stop 幂等。

### 变更原因
- 对应考试任务 A1–A5：修复基线仓库中名单无校验、明文口令、数据不留痕、同步不可靠、统计单一五个真实痛点。

### 验证命令与结果
| 命令 | 结果 |
| --- | --- |
| `node --check classflow.js` | PASS |
| `node --check classflow-cloud.js` | PASS |
| `node --check lib/sha256.js` | PASS |
| `node --check lib/roster-validator.js` | PASS |
| `node --check lib/stats.js` | PASS |
| `node --check lib/archive.js` | PASS |
| `node --check embed-demo/classflow-embed.js` | PASS |
| `node tests/run-tests.js` | PASS 21/21（详见 tests/test-output.txt） |
| `grep -c "isad-teacher-2026" classflow-cloud.js` | 0（明文口令已移除） |

## [1.0.0] - 基线
- 来自 `DSDH-ar/ISAD` 的 v1.0 原型：名单导入、考勤标记、上传、弹幕、练习五类功能（原样保留于 `05-实施成果/app.js`、`classflow.js` 基线逻辑）。
