# Innovus P&R Flow 使用说明

> 位置：`172.16.186.62:/home/ckt03/Project/PR/A1`（本地 MCP 引擎：`c:\AntiGravity\innovus-flow-mcp`）
> 入口：`Makefile`（分步执行 `prescan -> init -> place -> cts -> route -> postroute -> signoff`，亦支持 `make single` 单会话连续执行）。
> 相较旧版流片模板：已重构为**按阶段灵活按需执行架构（默认不再整包 `source` 历史 `PLUG/*.tcl`）**，所有数据加载与运行统一在 **VNC `:23` 显式前台终端**中进行；内置**致命问题告警（`LOG/flow_alerts.log`）+ 选项自动迭代修正闭环**，并在每阶段校验通过后自动导出干净可复现脚本至 `./VERIFIED_SCRIPTS/run_<step>_verified_<ts>.tcl` 作为备份。
> **每轮跑完必须做 log 审计（见 §2.4），新出现的 error/warning 类型要排查并更新 §5。**

## 1. 环境

### 1.1 自动环境封装（推荐）

`Makefile` 通过 `./run_env.csh` 自动加载 License 与 Innovus 环境，无需在交互终端提前 `source`：

```csh
#!/bin/csh -f
if (! $?LD_LIBRARY_PATH) setenv LD_LIBRARY_PATH ""
if (-e "/eda/env/license.cshrc") source "/eda/env/license.cshrc"
source "/eda/env/ddi26.1.cshrc"
exec $argv:q
```

### 1.2 手动交互环境（GUI 调 Floorplan / 排查问题时）

```csh
source /eda/env/license.cshrc
source /eda/env/ddi26.1.cshrc
cd /home/ckt03/Project/PR/A1
/eda/cadence/DDI26.1/bin/innovus -64
```

- 工具版本：Cadence Innovus `v26.10-p003_1`（`DDI26.1`）
- License：`INVS100 26.1`（当前主机 `ainode062`，16 cores / 24 CPUs）
- **金属层前置约束（已确认）**：
  - 信号布线（含时钟树与顶层 IO Pin）：严格限制在 **`M2–M6`**（`min_route_layer=2`，`max_route_layer=6`；IO Pin 限定 `M3/M5`）。
  - Power / Ground：由 `addpg_opt_1P8M_density.tcl`（staged 为 `./pg_staged.tcl`）生成 **`M1` Stdcell Rail + `M2/M3/M4-seg/M5/M6` PG Mesh**（`M7/M8/AP` 保持注释不启用）。

## 2. 运行

### 2.1 启动流程

> **硬性运行规范（显式前台执行）**：任何涉及 Innovus 读库、诊断排查（如 `restoreDesign` / `checkPlace`）与正式 Flow 执行的操作，**严禁静默后台运行或隐藏日志输出**，必须通过 `DISPLAY=:23` 在 VNC 前台终端窗口中实时可见运行（并配合 `tee` 留存日志）。

**前台可见终端运行（推荐，在 VNC `172.16.186.62:23` 中实时观察进度）**：

```bash
DISPLAY=:23 xfce4-terminal --disable-server --title="Innovus P&R Flow (A1: make postroute)" \
  -e "bash -lc 'cd /home/ckt03/Project/PR/A1 && make postroute'" &
```

也可直接在 VNC 终端内手动分步断点续跑（每步独立 Innovus 会话，自动跳过已完成 `make/<step>`）：

```bash
cd /home/ckt03/Project/PR/A1
make init          # 仅跑 prescan + init（含加载 00.fp、打 PG、读 ScanDEF、PG 检查）
make place         # 自动衔接 init -> place
make cts           # 自动衔接 -> cts
make route         # 自动衔接 -> route
make postroute     # 全流程 P&R（init -> place -> cts -> route -> postroute）
make signoff       # 衔接至 signoff（含 signoff timing / DRC / Connectivity）
```

单会话连续执行模式（`FF/INNOVUS/run_all.tcl`）：

```bash
cd /home/ckt03/Project/PR/A1
make single FF_START=init FF_STOP=postroute
```

若需强制重跑某一步及之后阶段，删除对应哨兵文件即可（如重跑 `init`）：

```bash
cd /home/ckt03/Project/PR/A1
rm -f make/init make/place make/cts make/route make/postroute
make postroute
```

阶段顺序与产物：

```text
setup -> prescan -> init -> place -> cts -> route -> postroute -> signoff
```

- 每步完成后自动保存 `./DBS/<step>.enc`（及 `./DBS/<step>.enc.dat/`）并写入哨兵 `./make/<step>`；
- 各阶段日志统一输出至 `./LOG/<step>.log`（及 `<step>.cmd` / `<step>.logv`）；
- 后台托管运行时，主控 PID 记录在 `./run.pid`，标准输出汇总于 `./LOG/mcp_runner.log`。

### 2.2 确认各阶段跑完

```bash
cd /home/ckt03/Project/PR/A1
ps -p $(cat run.pid) -o pid,etime,cmd 2>/dev/null || echo "runner finished"
ls -rtal make/ DBS/
```

逐阶段检查 `LOG/<step>.log` 末尾有 `--- Ending "Innovus"` 与 `Message Summary`：

```bash
cd /home/ckt03/Project/PR/A1
for s in prescan init place cts route postroute signoff; do
  if [ -f "LOG/${s}.log" ]; then
    echo "== $s =="
    ls -l "make/${s}" "DBS/${s}.enc" 2>/dev/null || true
    grep -E 'Message Summary|Ending "Innovus"' "LOG/${s}.log" | tail -n 3
  fi
done
```

### 2.3 报告与关键指标查看

各阶段报告输出目录 `./RPT/`：

- **`init` 阶段关键报告**：
  - `RPT/PG_short.rpt`：PG 短路检查（必须为 `0 Short Viols.`）
  - `RPT/PG_open.rpt`：PG 连通性/开路检查（必须为 `Found no problems or warnings.`）
  - `RPT/BlockOriError.rpt`、`RPT/BlockPGPinConnection_error.rpt`：Macro 方向与 PG Pin 连接检查（均应为 `0` 字节/无报错）
  - `RPT/init_vt_sum.rpt`、`RPT/GateCount.rpt`、`RPT/Summary.rpt`：实例数与 HVT/SVT/LVT 占比统计
- **`place` / `cts` / `route` / `postroute` / `signoff` 阶段报告**：
  - `RPT/<step>/<step>_*.tarpt` / `*.summary.gz`：Setup / Hold 时序汇总
  - `RPT/<step>_vt_sum.rpt`：各阶段 VT 占比变化
  - `RPT/signoff/verify_drc.rpt`、`RPT/signoff/verify_conn.rpt`：最终 DRC 与连接性报告

```bash
cd /home/ckt03/Project/PR/A1
cat RPT/PG_short.rpt RPT/PG_open.rpt RPT/init_vt_sum.rpt
ls -la RPT/BlockOriError.rpt RPT/BlockPGPinConnection_error.rpt
```

### 2.4 每轮必做：阶段结束自动审计与三态裁决（`stage_auditor.py`）

`Makefile` 在**每个阶段（`init`/`place`/`cts`/`route`/`postroute`/`signoff`）结束时**都会自动运行 `./stage_auditor.py --step <step> --run-dir . --strict`，对 `LOG/<step>.log` 与 `RPT/<step>/` 执行以下审计并输出 `./RPT/<step>/stage_audit_<step>.{md,json}`：

1. **Error / Warning 四级危险分类**：
   - **P0（致命 / BLOCKER）**：脚本中断（`IMPSYT-6692/6693/7338`、`IMPCCOPT-2440`）、缺失库/文件、`PG_short/open > 0`、`Overlap > 0`、`Orientation > 0`、`Unplaced > 0`、`DRC > 50` 或 `Conn > 0`、`Routing Overflow >= 5.0%`、严重 `Setup WNS < -0.500 ns`。
   - **P1（高危 / HIGH）**：中等绕线溢出（`1.0% <= Overflow < 5.0%`）、高密度（`> 85%`）、未收敛时序（`-0.500 <= Setup WNS < -0.050 ns` 或 `Hold WNS < -0.020 ns`）、高扇出告警（`IMPOPT-7330`）等。
   - **P2（中危 / MEDIUM）**：轻微溢出/时序提示、`FillerGap > 0`、一般 `**WARN:`。
   - **P3（已知无害 / BENIGN）**：对照 §5.1 白名单（`TECHLIB-1463`、`GLOBAL-106`、`IMPLF-58/61`、`LEFPARS-2001`、`IMPFP-3961`、`IMPDF-64`、`IMPSP-13100` 等）。
2. **三态自动裁决与选项修正闭环**：
   - **`RERUN_CURRENT`（拦截重跑本步）**：存在任何 **P0** 项时，`stage_auditor.py` 以退出码 `3` 阻止进入下一阶段，并自动生成本步修正选项 `./FF/INNOVUS/rerun_<step>_options.tcl`（下次重跑本步自动加载并记入 `./VERIFIED_SCRIPTS/`）。
   - **`PROCEED_WITH_TUNED_NEXT`（调参放行下一步）**：无 P0 但存在 **P1** 项（如中度拥塞/高密度/未收敛 WNS）时，自动生成下一阶段补偿选项 `./FF/INNOVUS/next_stage_options.tcl`（如开启 useful skew、调紧 targetSlack/density/NanoRoute timing-driven），下一阶段启动时自动加载生效。
   - **`PROCEED_CLEAN`（干净放行）**：无 P0/P1，直接推进下一阶段。

如需手动对某阶段补跑审计：

```bash
cd /home/ckt03/Project/PR/A1
python3 ./stage_auditor.py --step place --run-dir .
cat RPT/place/stage_audit_place.md
```

### 2.5 Innovus 26.10 升级前后 Flow 对比（`v0.5` → `v0.6`）

> 依据精读 `/eda/cadence/DDI26.1/INNOVUS261/doc/`（`innovusUG`、`innovusTCR`、`innovusWN`，详见 [INNOVUS_26_1_REFERENCE.md](file:///c:/AntiGravity/innovus-flow-mcp/INNOVUS_26_1_REFERENCE.md)）及 `PLUG/always_source.tcl` T22 工艺必需规则，对 `flow_engine.py` 全阶段进行了 26.10 规范对齐（默认采用 **路线 2：经典自合法化流**，`podv2_flow=False` 可一键切换路线 1）：

| 模块 / 阶段 | 修改前（`v0.5`） | 修改后（`v0.6` · Innovus 26.10 对齐） | 官方依据与修改原因 |
|---|---|---|---|
| **总控配置 (`DEFAULT_CONFIG`)** | 无 PODv2 切换开关 | 新增 `podv2_flow: False`（默认路线 2；设为 `True` 即切路线 1） | 26.10 默认开启 `-opt_enable_podv2_clock_opt_flow true`，显式开关可控两种流派 |
| **`place` — PODv2 与合法化** | 未设置 `-opt_enable_podv2_clock_opt_flow`（沿用 26.10 默认 `true`），导致 `place_opt_design` 末尾不合法化，残留 `4,382 Overlap` + `8 Orientation (FE_RC_*)` | 显式设置 `setOptMode -opt_enable_podv2_clock_opt_flow false`（路线 2），全部参数改用 26.10 完整标准名（`-opt_max_density 0.85`、`-opt_fix_fanout_load true`、`-opt_fix_drc true`、`-opt_area_recovery true`、`-opt_all_end_points true`、`-opt_useful_skew false`、`-opt_max_length 500`、`-opt_honor_fences true`） | `innovusUG/The_clock_opt_design_Flow.html` 明确说明设为 `false` 后 `place_opt_design` 自身末尾完成全片 `refinePlace`（`Overlap=0, Orientation=0`） |
| **`place` — Pin Access / T22 规则** | `setPlaceMode -reset` 后丢失 PG/Implant 规则，导致 `392 Pin Access Violation`；`flowEffort` 仅 `standard`；分析模式为默认 `bcwc` | 开启 `setDesignMode -flowEffort extreme -pessimisticMode true -powerEffort high`、`setAnalysisMode -aocv true -analysisType onChipVariation -cppr both -usefulSkew false`、`createBasicPathGroups -expanded`；补齐 T22 必需 `setPlaceMode`（`-place_detail_check_route true`、`-place_detail_pad_fixed_insts true`、`-expAdvPinAccess false`、`-checkPinLegality false`、`-prerouteAsObs {}`、`-stackingViaAccessCheckLayer 4`、`-checkImplantWidth/honorImplantJog/honorImplantSpacing/honorTPORules true`），继续禁用有害 `*DF* 3/3` padding 与 `inst_gap=2` | 对齐 `PLUG/always_source.tcl` T22 工艺必需规则与 `innovusTCR/setPlaceMode.html`，避免 PG pre-wire 遮挡引发大量 Pin Access 违例 |
| **自愈门禁 (`flow_place_gate_and_heal`)** | `iter=0` 设 `-place_detail_check_route false` 粗暴关闭路线检查，且用 `refinePlace -preserveRouting false` | **严禁关闭 `-place_detail_check_route`**（始终保持 `true`）；改用 26.10 新增 **`refinePlace -pre_route_eco true`** 配合 `-place_detail_eco_max_distance` 渐进修复 | `innovusWN/Placement.html`：26.10 新增 `-pre_route_eco true` 专为 pre-route 增量合法化设计，避免破坏 PG 避让 |
| **`cts` 阶段** | 强制只要存在 `clock_opt_design` 就调用之，未区分非 PODv2 DB；未显式设 OCV | 增加 `setAnalysisMode -aocv true -analysisType onChipVariation -cppr both -usefulSkew false`；运行时按 `getOptMode -opt_enable_podv2_clock_opt_flow` 自动选择：`false`（路线 2）调用 **`ccopt_design`**，`true`（路线 1）调用 **`clock_opt_design`** | `innovusTCR/clock_opt_design.html`：非 PODv2 DB 调用 `clock_opt_design` 会报错，必须与 `place` 阶段配对一致 |
| **`route` 阶段** | 使用旧参数 `routeDesign -globalDetail`；`setNanoRouteMode` 使用旧简写（`-routeWithTimingDriven`、`-drouteFixAntenna`、`-droutePostRouteSwapVia`）；无布线前预检 | 改为 **`routeDesign`**（26.10 默认 SMART routing = Timing+SI Driven）；新增 `catch {check_design -type route}` 预检；全部改用 26.10 完整参数名（`-route_process_node N22`、`-route_with_timing_driven true`、`-route_with_si_driven true`、`-route_detail_use_multi_cut_via_effort medium`、`-route_detail_post_route_swap_via multiCut`、`-route_detail_fix_antenna true`） | `innovusWN/NanoRoute_Router.html` & `innovusTCR/routeDesign.html`：`globalDetailRoute` 在 26.10 已正式废弃（Obsolete） |
| **`postroute` 阶段** | 未显式强制 OCV（有在 `bcwc` 下跑 SI 的风险）；`setOptMode` 使用旧简写 `-setupTargetSlack`/`-maxLocalDensity` | 强制开启 **`setAnalysisMode -aocv true -analysisType onChipVariation -cppr both`**；`setExtractRCMode -engine postRoute -effortLevel high -coupled true -layerIndependent 1` 严格完整参数名；`setOptMode` 改用 26.10 完整名（`-opt_setup_target_slack 0.01`、`-opt_hold_target_slack 0.005`、`-opt_max_density 0.90`、`-opt_hold_allow_setup_tns_degradation false`） | `innovusTCR/setAnalysisMode.html` 官方红线：**严禁在 `bcwc` 下跑 `postRoute -si`**（会导致 SI slack 乐观误判）；`setExtractRCMode.html` 26.10 禁止参数名缩写 |
| **`signoff` 阶段** | 直接跑 `timeDesign -signoff` 与 `verify_drc`/`verifyConnectivity`，未显式锁定 OCV+RC 提取与 PG 短路复查 | 显式锁定 OCV+AOCV+CPPR 与 `postRoute high` 提取，新增 `verify_PG_short` 签核复查 | 确保签核口径与 `init` / `postroute` 全程一致 |
| **前台终端启动** | `xfce4-terminal --hold`（结束后窗口滞留不退出） | 改为 `xfce4-terminal --disable-server`（无 `--hold`，阶段结束或报错自动关闭窗口，并先清理旧 `run.pid`） | 避免多个残留终端窗口堆积 |

## 3. 输入数据来源与金属层约束

配置加载顺序：`FF/INNOVUS/run_<step>.tcl` → `source ./setup.tcl`（先注入 MCP Overrides，再 `source ./setup.prj.tcl`，最后施加 `M2–M6` 层上限与 `./pg_staged.tcl`）→ `source ./init.tcl`（仅 `init` 阶段）→ `PLUG/always_source.tcl` → `PLUG/pre_<step>.tcl` → 主命令 → `PLUG/post_<step>.tcl`。

| 数据项 | 来源 / 路径 | 说明 |
| --- | --- | --- |
| 网表（加密 `.vp`） | `/home/ckt03/Project/PR/dsc_dec/0921/dsc_dec_top_1core_afscan.vp` | 7T 标准单元（`BWP7T35P140*`/`BWP7T40P140*`）+ 1 类 SRAM |
| 工艺与物理库 (`init.tcl`) | 7T 主模板 `/home/ckt03/Project/PR/flow/init_7t.tcl` → 裁剪后 `./init.tcl` | `prescan` 后保留 31 个 LEF（`tsmcn22_8lm5X1Z1UUTRDL.tlef` + `ctsNDR.lef` + 27 个 7T LEF + DTCD + 1 个已用 SRAM `.plef`） |
| MMMC (`view_definition.tcl`) | 7T 主模板 `/home/ckt03/Project/PR/flow/view_definition_7t.tcl` → 裁剪后 `./view_definition.tcl` | 459 个 7T `.lib`/`.aocvm` + 10 corner SRAM `.lib` + 14 个 `1P8M5X1Z1U-28K` QRC + 3 mode SDC，共 478 个有效路径 |
| Floorplan (`*.fp`) | `./00.fp` + `./00.fp.spr`（自动选取工作目录最新 `*.fp`） | `Die 350×497 um`，`Core 0.98 1.00 349.02 496.00`（`core7T`），2 个 SRAM 宏已 Fixed（`MY` + `2.0 um` Halo），718 个 IO Pin 全在 `M3/M5` |
| PG 脚本 | `/home/ckt03/Project/PR/cad/addpg_opt_1P8M_density.tcl` → `./pg_staged.tcl` | `M1` Rail + `M2/M3/M4-seg/M5/M6` Mesh；已加固 `rpts/FeInitial`、`add_rBlkg_on_ip_staged.tcl` 并禁用 `create_partial.tcl` |
| ScanDEF | `/home/ckt03/Project/PR/dsc_dec/0921/dsc_dec_top_1core.scandef` | 34 条 scan chain，共 14,788 scan bits |
| Dont-Touch / Size-Only | `/home/ckt03/Project/PR/dsc_dec/0921/dsc_dec_top_1core_dont_touch.tcl` | 纯实例名列表，由 `set_dont_touch_and_size_only` 读取（**不可直接 `source`**） |
| SDC（func / shift / capture） | `/home/ckt03/Project/PR/dsc_dec/0921/dsc_dec_top_1core_{func,scan_sft,scan_cap}.sdc` | `shift`/`capture` 附带 `set_disable_clock_gating_check_scan_{sft,cap}.tcl` |

Active Analysis Views（`setup.prj.tcl`）：

| 类型 | Analysis Views |
| --- | --- |
| **Setup（active）** | `ssg_0p81_m40_setup_cworst_T_func`、`ssg_0p81_125_setup_rcworst_T_func`、`ssg_0p81_m40_setup_cworst_T_capture` |
| **Hold（active）** | `ffg_0p99_125_cbest_func`、`ffg_0p99_125_rcworst_func`、`ffg_0p99_125_cbest_capture` |

## 4. 运行前检查（输入与 Floorplan 校验）

```bash
cd /home/ckt03/Project/PR/A1

# 1) 校验 init.tcl 与 view_definition.tcl 所有路径 100% 存在
python3 - << 'PY'
import os, pathlib, re
for fn in ("init.tcl", "view_definition.tcl"):
    txt = pathlib.Path(fn).read_text(encoding="utf-8", errors="ignore")
    active = "\n".join(l for l in txt.splitlines() if not l.lstrip().startswith("#"))
    paths = sorted(set(re.findall(r'/[A-Za-z0-9_./-]+', active)))
    miss = [p for p in paths if not os.path.exists(p)]
    print(f"{fn}: total={len(paths)}, missing={len(miss)}")
    for m in miss[:10]: print("  MISSING:", m)
PY

# 2) 校验 00.fp IO Pin 金属层严格 <= M6（禁止 M7/M8/AP）及 SRAM 宏状态
grep -oE 'layer="[^"]+"' 00.fp | sort | uniq -c
grep -E '^Block:' 00.fp

# 3) 校验关键防踩坑项：setup.prj.tcl 不覆写 MMMC、create_partial 已禁用、pre_route 无拼写错
grep -n 'view_definition\.tcl' setup.prj.tcl
grep -n 'create_partial' pg_staged.tcl
grep -nE 'checkPlace|set_dont_touch_and_skip_routing_net' PLUG/pre_route.tcl

# 4) Makefile 依赖链 dry-run
make -n postroute
```

## 5. 日志审计基准（已知信息分类）

> 以下为 `A1`（`dsc_dec_top_1core`，7T，`Innovus v26.10-p003_1`）在 2026-12-23 / 2026-12-24 实测的稳定模式，作为每轮 log 审计的对照基准。出现新类型或数量突变必须排查。

### 5.1 已确认无害

- **`TECHLIB-1463`（3 条 `**ERROR:`）**：
  SRAM `sadulsuh7h1p128x193m4b1w0c1p0d0t0.lib`（`ssgwct0p81vn40c`、`ffgbct0p99v125c`、`ssgwct0p81v125c` 第 1145 行）输出 `Q` pin 含 `retain_*` 弧而缺对应 `cell_rise/fall`，工具自动以 retain 组计算延迟，属 Synopsys SRAM 库模型已知提示。
- **`GLOBAL-106`（1 条 `**ERROR:`）**：
  `PLUG/always_source.tcl` 在 `init_design` 后设置 `timing_derate_spatial_distance_unit`，不影响已加载库的本轮基本建库；若需彻底消除可将该 global 前移至 `PLUG/pre_init.tcl`。
- **`IMPLF-58` / `IMPLF-61`（~438 条 `**WARN:`）**：
  27 个 7T 标准单元 LEF（`30p140`/`35p140`/`40p140` 及其 `hvt`/`lvt`/`mb`/`pm`）共享物理单元（`BOUNDARY_*`、`TAPCELL*`）导致的重复 MACRO 提示。
- **`LEFPARS-2001`**：TSMC 7T LEF 缺少 `VERSION` 头，工具默认按 5.8 解析。
- **`IMPFP-3961`**：Tech LEF 定义了 `bcore`/`core` 等未使用的 techSite，本设计仅使用 `core7T`。
- **`IMPDF-64`**：`defIn` 读入 `dsc_dec_top_1core.scandef` 提示 `UnitsPerDBU = 0.5000`，随后 34 条 scan chains 全部 `passed sanity check`。

### 5.2 需关注 / 待确认

- **`addpg_opt_1P8M_density.tcl` 轨道对齐提示**：
  当前 `00.fp` 的 `core2Left = 0.98`（而非脚本默认 `2.1`），PG 日志会提示 `M3 & M5 PG Stripes may not on tracks`，但当前实测 `PG_short.rpt = 0`、`PG_open.rpt = 0`、`BlockPGPinConnection_error.rpt = 0`；后续进入 `route` 阶段若出现 M3/M5 PG-to-signal DRC，需优先检查 `core2Left` 或 `M3/M5` stripe offset。
- **`PLUG/post_init.tcl` `attachIOBuffer`**：
  当前 `vars(flatten_design) == "FALSE"`，会在所有顶层端口插入 `*_IOBUF*` 并设为 `fixed`；若顶层对接时不需要插入测试 IO Buffer，可将 `vars(flatten_design)` 设为 `"TRUE"`。
- **`PLUG/post_init.tcl` `verifyPGVia.tcl`**：
  已切换至 `T22_1P8M5X1Z1U-28K/tcl/verifyPGVia.tcl` 并包裹 `catch`；因本设计 PG 最高到 `M6`，`powerVia7.rpt`（`M8–M7`）与 `powerVia6.rpt`（`M7–M6`）无实体 PG 层属正常，重点审计 `powerVia5.rpt`（`M6–M5`）至 `powerVia1.rpt`（`M2–M1`）。

### 5.3 引擎与流程机制注意事项

- **局部密度控制规范（禁止外部 `create_partial.tcl`）**：
  严禁在 PG 脚本末尾通过外部 `create_partial.tcl` 铺设 `globalPartialPblks`（`10×10 um` 80% partial blockage）；局部与全局密度统一由 Innovus 原生 `setOptMode -maxDensity` / `setOptMode -maxLocalDensity` / `setPlaceMode -place_global_max_density` 控制，除非用户明确单独下令加特定区域的 placement blockage。
- **加密网表 `prescan` 与重跑保护**：
  `Makefile` 的 `prescan` 会先跳过 MMMC 轻量读入加密 `.vp`，提取唯一实例化宏 `sadulsuh7h1p128x193m4b1w0c1p0d0t0` 写入 `used_ips.txt`，再由 `prune_by_used_ips.py` 将 LEF 从 `407 -> 31`、SRAM `.lib` 从 `3900 -> 10` 裁剪。通过 MCP 引擎续跑已过 `prescan` 的目录时，会自动保留已裁剪的 `init.tcl` 与 `view_definition.tcl`。
- **`DBS` 恢复语法注意**：
  Innovus Legacy UI 中，`saveDesign ./DBS/<step>.enc` 会同时生成引导脚本 `./DBS/<step>.enc` 与数据目录 `./DBS/<step>.enc.dat/`。后续阶段恢复数据库时，必须使用 `restoreDesign ./DBS/<prev_step>.enc.dat <top_cell>`（或 `source ./DBS/<prev_step>.enc`），不能对 `.enc` 文件调用 `restoreDesign`（否则触发 `IMPSYT-7338`）。

## 6. 故障排查

| 现象 | 原因 / 处理 |
| --- | --- |
| `view_definition.tcl` 变成空列表且指向 `/project/HT7318B/...` | `setup.prj.tcl:319` 原代码执行 `open "./view_definition.tcl" "w"` 覆写了 MMMC；已改为写入 `/dev/null`（并在 `flow_engine.py` staging 时自动替换） |
| `power_domain_std_site` 设为 `7T` 但仍派生 9T CTS/Filler 单元 | `setup.tcl` 原先在 `source ./setup.prj.tcl` 之后才追加 overrides；已改为在 `source ./setup.prj.tcl` **之前**注入基础覆盖，之后施加 `M2–M6` 层上限 |
| `addpg_opt_1P8M_density.tcl` 报 `no files matched glob pattern "*"` | `add_rBlkg_on_ip.tcl` 调用 `get_ip_list.tcl` 对不存在的 `/project/HT7318B/DataBase/Analog/LEF/updated` 执行无 `-nocomplain` 的 `glob`；已通过 `./add_rBlkg_on_ip_staged.tcl` 增加目录存在判断 |
| `addpg_opt_1P8M_density.tcl` 报找不到 `rpts/FeInitial/utilization.rpt` | 未先创建 `rpts/FeInitial` 目录；已在 `./pg_staged.tcl` 前置 `file mkdir rpts/FeInitial` |
| `run_init.tcl` 报 `invalid command name "u_dsc_dec_ram_top_comm/..."` | `dsc_dec_top_1core_dont_touch.tcl` 是纯实例名清单而非 Tcl 命令，不能直接 `source`；已改为调用 `set_dont_touch_and_size_only` |
| `run_route.tcl` 在 `routeDesign` 前报 `invalid command name "checkplace"` | `PLUG/pre_route.tcl` 原拼写为小写 `checkplace` 且 `{set_dont_touch_and_skip_routing_net}` 漏写 `catch`；已修正为 `checkPlace` 与 `catch {...}` |
| `00.fp` 出现 `AP` 层 IO Pin（越过 `M6` 上限） | GUI `assignIoPins` 未设 `maxLayer` 且北侧开口略窄（仅容纳 710 个 `M3/M5` Pin）；已将北侧左端 Pin Blockage 右移至 `197.50` 并设 `setPinAssignMode -minLayer M3 -maxLayer M5`，718 个 Pin 100% 落于 `M3/M5` |
| `run_place.tcl` 报 `IMPSYT-7338: './DBS/init.enc' could not be located` | `restoreDesign` 传入了 `.enc` 脚本文件而非 `.enc.dat` 目录；已将全部 `run_{place..signoff,all}.tcl` 及 `flow_engine.py` 修正为 `restoreDesign ./DBS/<prev>.enc.dat <top>`（`saveDesign` 仍保持 `./DBS/<step>.enc`） |
| `place` 阶段 `checkPlace` 出现 `40,481 Overlap`、`58 Orientation Violation`、`11,237 FillerGap` | 历史 `PLUG/pre_place.tcl` 的重度 Padding（`*DF* 3/3`、`AO*/OA* 2`）与 `always_source.tcl` 的 `place_detail_legalization_inst_gap 2` 在 `88.17%` 密度下叠加爆表；新引擎默认取消整包 `source PLUG/*.tcl`，改为精简原生选项 + `flow_place_gate_and_heal` 告警与自动迭代 `refinePlace` 闭环 |
| `place` 阶段 `checkPlace` 出现 `4,382 Overlap`、`8 Orientation (FE_RC_*)`、`392 Pin Access` | 经精读 Innovus 26.10 官方手册（见 `INNOVUS_26_1_REFERENCE.md`）查明：**26.10 默认开启 `setOptMode -opt_enable_podv2_clock_opt_flow true`**，将最终合法化推迟到 `clock_opt_design` 开头；且缺少 `PLUG` 中 T22 必需的 `-place_detail_check_route true` 等 Pin Access 规则。**v0.6 按用户选定路线 2**：显式设 `setOptMode -opt_enable_podv2_clock_opt_flow false`（使 `place_opt_design` 自身末尾合法化，`cts` 配套 `ccopt_design`）并补齐 T22 工艺必需 Options（同时保持禁用 `*DF* 3/3` 重度 padding 与 `inst_gap=2`） |
| `cts` 阶段报 `IMPCCOPT-2440: The input db is PODv2. Please try clock_opt_design` | 当 `opt_enable_podv2_clock_opt_flow=true` 时 DB 为 PODv2（需用 `clock_opt_design`），为 `false` 时用 `ccopt_design`；v0.6 在 `run_cts.tcl` 自动根据 `getOptMode -opt_enable_podv2_clock_opt_flow` 选择对应命令 |

## 7. 实测记录

### 7.1 2026-12-23（Dry-Run 审计、P0 修复与 `00.fp` Pin 修正）

- **Dry-Run 修复**：完成 9T→7T 459 个标准单元 `.lib`/`.aocvm` 1-to-1 映射，生成 7T 主模板 `/home/ckt03/Project/PR/flow/{init_7t,view_definition_7t}.tcl` 与裁剪版 `A1/view_definition.tcl`（478/478 有效路径，0 缺失）；修复 `setup.prj.tcl:319` 覆写、`setup.tcl` 覆盖顺序、`PLUG/pre_route.tcl`、`run_all.tcl` 及 `pg_staged.tcl`。
- **Floorplan 更新与 Pin 修正**：用户更新 `00.fp`（`350×497 um`，2 个 SRAM 宏 Fixed + `2.0 um` Halo）；审计发现 8 个 IO Pin 溢出到 `AP` 层，经 `FF/INNOVUS/fix_pins.tcl` 拓宽北侧开口（`200.395 -> 197.500`）并限定 `M3–M5` 重分配后，全部 **718/718** Pin 收敛至 **`M3` 359 + `M5` 359**（`0 AP`，`0 error(s)`）。

### 7.2 2026-12-24（禁用 `create_partial` 后干净重跑 `init`）

- **变更**：按规范禁用 `pg_staged.tcl` 末尾外部 `create_partial_staged.tcl`（同步更新本地 `flow_engine.py`），清理旧 `make/init` 与 `DBS/init.enc*`，于 `13:57` 后台启动 `make postroute`（PID `1744592`）。
- **`prescan` 结果**（`13:57–13:58`，real `41 s`，`0 error(s)`）：检测到唯一宏 `sadulsuh7h1p128x193m4b1w0c1p0d0t0`，`make/prescan` 更新。
- **`init` 结果**（`13:58–14:14`，real `16m16s`，peak mem `6.49 GB`）：
  - `PG_short.rpt`：**`0 Short Viols.`**；
  - `PG_open.rpt`：**`Found no problems or warnings.`**；
  - `BlockOriError.rpt` / `BlockPGPinConnection_error.rpt`：均为 `0` 报错；
  - `init_vt_sum.rpt`：`inst Num = 137,384`（`HVT 46.75%`、`SVT 53.25%`、`LVT 0.01%`）；
  - 4 条 `**ERROR:` 均为 §5.1 已知无害项（3 条 `TECHLIB-1463` + 1 条 `GLOBAL-106`）；
  - `DBS/init.enc` 与 `DBS/init.enc.dat` 正常生成，`make/init` 更新。
- **`place` 阶段修复与续跑**（`14:15` 首次阻塞 -> `15:09` 修复续跑）：
  - `14:15` `LOG/place.log` 报 `IMPSYT-7338`（`restoreDesign ./DBS/init.enc` 缺少 `.dat` 后缀）；
  - `15:09` 已同步修复 `A1/FF/INNOVUS/run_{place,cts,route,postroute,signoff,all}.tcl` 与 `flow_engine.py` 为 `restoreDesign ./DBS/<prev_step>.enc.dat <top_cell>`，并从 `place` 断点续跑 `make postroute`。

### 7.3 2026-12-25（`place` DRC 排查与自适应引擎架构升级 v0.4）

- **`place` 实测审计**：`place` 阶段（耗时 `2h38m`，Density `88.17%`，Setup WNS `-0.180 ns`）在 `checkPlace` 阶段暴露出 `40,481` Overlap、`58` Orientation Violation（如 `FE_RC_7786_0`）与 `11,237` FillerGap，且进入 `cts` 后触发 `IMPCCOPT-2440`（PODv2 需用 `clock_opt_design`）。
- **架构升级**：重构 `flow_engine.py` 为按阶段灵活按需引擎（`use_legacy_plugs=False`），禁止整包 `source` 历史 `PLUG/*.tcl`；新增 `flow_alert` 致命警报（写入 `LOG/flow_alerts.log`）、`flow_place_gate_and_heal` / DRC 选项自动迭代修复循环（最多 `max_fix_iterations=3` 轮）、默认 VNC `:23` 显式前台终端运行（`foreground_display=":23"`），并在每阶段全部 Gate 通过后自动导出干净备份脚本至 `./VERIFIED_SCRIPTS/run_<step>_verified_<ts>.tcl` 与 `run_<step>_latest.tcl`。

### 7.4 2026-12-25（v0.6 精读 26.10 官方手册 + 路线 2 `place` 零违例实测通过）

- **根因查明**：精读 `/eda/cadence/DDI26.1/INNOVUS261/doc/` 形成 [INNOVUS_26_1_REFERENCE.md](file:///c:/AntiGravity/innovus-flow-mcp/INNOVUS_26_1_REFERENCE.md)，查明 Innovus 26.10 默认开启 `setOptMode -opt_enable_podv2_clock_opt_flow true`（将最终合法化推迟到 `clock_opt_design` 开头）。
- **路线 2 实测结果**（VNC `:23` 显式前台运行 `make place`，`real = 1h37m10s`，`peak mem = 10.0 GB`，退出码 `0`，终端自动关闭）：
  - `checkPlace`（`post_place_checkPlace_iter0.rpt`，**`place_opt_design` 自身一次直过，0 次事后 `refinePlace` 补丁**）：
    - **Overlap = `0`**（旧流 `40,481` $\rightarrow$ PODv2 `4,382` $\rightarrow$ **`0`**）
    - **Orientation Violation = `0`**（旧流 `58` $\rightarrow$ PODv2 `8` $\rightarrow$ **`0`**）
    - **Pin Access Violation = `0`**（PODv2 `392` $\rightarrow$ **`0`**）
    - **FillerGap = `0`**，**Unplaced = `0`**（`143,952` placed / `8,571` fixed），Out of Core 仅 `2`（`00.fp` 既有 2 个 preplaced SRAM）
  - **Density & Congestion**：Placement Density `70.87%`（含 fixed `71.68%`），Routing Overflow `0.02% H / 0.16% V`（V 向较前次 `0.38%` 降半）。
  - **Setup Timing（签核口径 `onChipVariation + aocv + cppr both` + `flowEffort extreme`）**：`All WNS = -0.039 ns`（边界 `reg2out`），`reg2reg WNS = -0.004 ns`，`reg2cgate = +0.001 ns`，`m2r = 0.000 ns`，`TNS = -3.849 ns`。
  - **阶段审计裁决**（`RPT/place/stage_audit_place.md`）：`P0 = 0`，`P1 = WARN(IMPOPT-7330)×8`，裁决 **`PROCEED_WITH_TUNED_NEXT`**，已导出 `VERIFIED_SCRIPTS/run_place_verified_20261225_091355.tcl` 与 `DBS/place.enc.dat`，可按路线 2 进入 `cts`（`ccopt_design`）。

## 8. 迭代维护与更新规范（Living Runbook）

本 Flow 仍处于持续演进与打磨阶段，`RUN_INNOVUS.md` 作为**活文档（Living Runbook）**需随 Flow 同步迭代，每次改动遵守以下约定：

1. **三端同步更新**：凡修改 `flow_engine.py`、`PLUG/*.tcl`、PG 脚本、金属层/约束或发现新的日志 Error/Warning 模式，必须同步更新：
   - 本地：`c:\AntiGravity\innovus-flow-mcp\RUN_INNOVUS.md`
   - 远端：`172.16.186.62:/home/ckt03/Project/PR/A1/RUN_INNOVUS.md` 与 `/home/ckt03/Project/PR/flow/RUN_INNOVUS.md`
   - GitHub 归档：`nigelnie/antigravity-records`（`artifacts/.../RUN_INNOVUS.md`，严禁包含任何 Design 本体数据）
2. **每轮实测追加记录**：每完成一个新阶段（`place` / `cts` / `route` / `postroute` / `signoff`）或新版本迭代，均需在 **§5 日志审计基准** 补充新增的已确认无害/待排查条目，在 **§6 故障排查** 沉淀新踩坑，并在 **§7 实测记录** 追加耗时、内存、WNS/TNS、DRC/Connectivity 与 VT 占比等关键指标。
3. **版本演进记录（Changelog）**：
   - `2026-12-25 v0.6`：精读 Innovus 26.10 官方 UG/TCR/WN 形成 [INNOVUS_26_1_REFERENCE.md](file:///c:/AntiGravity/innovus-flow-mcp/INNOVUS_26_1_REFERENCE.md)，新增 **§2.5 26.10 升级前后 Flow 对比表** 并全阶段升级 `flow_engine.py`：新增 `podv2_flow=False` 开关（路线 2 默认：`-opt_enable_podv2_clock_opt_flow false` 使 `place_opt_design` 自身末尾合法化 + `cts` 自动配对 `ccopt_design`）；补齐 T22 必需 Pin Access / Implant / TPO / `flowEffort extreme` / `onChipVariation + aocv` 选项（继续排除 `*DF* 3/3` padding 与 `inst_gap=2`）；自愈门禁移除 `-place_detail_check_route false` 并改用 26.10 `refinePlace -pre_route_eco true`；`route` 替换废弃 `routeDesign -globalDetail` 为 SMART `routeDesign` 并加 `check_design -type route`；`postroute`/`signoff` 强制 OCV+AOCV+CPPR、统一 26.10 完整参数名并补充 `verify_PG_short`。
   - `2026-12-25 v0.5`：新增阶段结束自动审计与三态裁决器 [stage_auditor.py](file:///c:/AntiGravity/innovus-flow-mcp/stage_auditor.py)（集成进 `Makefile` 与自适应 runner），按 `P0/P1/P2/P3` 对 Error/Warn 分级，解析 `Routing Overflow` 与 `Timing Summary`，自动裁决 `RERUN_CURRENT`（生成 `rerun_<step>_options.tcl`）或 `PROCEED_WITH_TUNED_NEXT`（生成 `next_stage_options.tcl`）或 `PROCEED_CLEAN`。
   - `2026-12-25 v0.4`：重构为**灵活按需阶段引擎**（默认不整包 `source PLUG/*.tcl`），增加致命问题告警（`LOG/flow_alerts.log`）+ 选项自动迭代闭环（`place`/`cts`/`route`/`postroute`）、`PODv2 -> clock_opt_design` 自适应、VNC `:23` 显式前台终端执行以及跑通后自动导出 `./VERIFIED_SCRIPTS/run_<step>_verified_<ts>.tcl` 干净备份脚本。
   - `2026-12-24 v0.3`：修正 `Makefile` `.PHONY`（移出 `setup`，实现真正断点续跑），改为在 VNC `:23` 前台打开终端窗口实时运行 `make postroute`，便于直接监控进度。
   - `2026-12-24 v0.2`：修复 `restoreDesign ./DBS/<prev_step>.enc.dat` 恢复路径（`IMPSYT-7338`），补充 `§8` Living Runbook 维护规范与 `place` 断点续跑记录。
   - `2026-12-24 v0.1`：首版建立，对标 `RUN_PT.md` 结构，沉淀 7T MMMC、`M2–M6` 金属层约束、`addpg_opt_1P8M_density.tcl`（禁用外部 `create_partial.tcl`）、`00.fp` 718 Pin `M3/M5` 修正及 `init` 阶段 `PG Short=0 / PG Open=0` 实测基准。
<!-- antigravity 2026-12-25 10:10 -->
