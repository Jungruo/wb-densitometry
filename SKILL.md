---
name: wb-densitometry
description: 'Western blot (WB) 条带灰度定量与内参归一化分析。This skill should be used when users ask for WB 灰度分析、Western blot 定量、条带积分光密度（IntDen）统计、内参归一化、复用之前的 ImageJ 1.53e 脚本或 SOP 做电泳条带定量。固定复用本机 ImageJ 1.53e 批处理脚本与线性谷底线背景扣除算法，每次任务只需调整 ROI 坐标和图片路径。'
description_zh: "复用固定 ImageJ 1.53e 脚本做 WB 灰度定量与内参归一化（每次仅改 ROI 坐标和路径）"
agent_created: true
---

# WB 灰度定量（固定 ImageJ 1.53e 流程）

## 目标
跨任务复用用户已确认的 ImageJ 1.53e 灰度定量方法。**算法和输出格式保持完全固定，每次任务只修改输入文件路径、泳道名和 ROI 坐标 `[x, y, w, h]`。** 严禁每次重新发明积分或背景扣除公式。

## 资源位置
- 主驱动脚本：`scripts/run_wb.py`。下文 `<SKILL_DIR>` 指本 `SKILL.md` 所在目录的绝对路径（按各机器实际安装位置确定，例如在 Windows 上为 `$env:USERPROFILE\.workbuddy-ai\skills\wb-densitometry`）。
- ImageJ 脚本：`scripts/ij_densitometry.js`（由 `run_wb.py` 自动调用，无需手工单独运行）。
- 固定参数、算法公式、JSON 字段说明和踩坑记录：`references/methods_and_parameters.md`（遇到不确定的字段或需要解释方法原理时读取）。
- 运行环境：默认 ImageJ 位于 `D:\ImageJ`（版本 1.53e）；若他机 ImageJ 在其他路径，脚本会自动搜索常见安装位置，或在 `job.json` 里指定 `"imagej_home"`（含 `ij.jar` 的文件夹）。
- Python 命令：优先用 `python`（需带 `numpy`、`Pillow`）。若默认 `python` 缺库，查找本机已安装含 numpy/Pillow 的 Python 3（例如 `py -3` 或 `C:\Users\<用户名>\AppData\Local\Programs\Python\Python37\python.exe`）。下文命令中的 `<PYTHON>` 即代表选定的 Python 解释器路径。

## 固定标准作业流程（SOP）

1. **只读确认输入文件**
   - 读取用户给出的 WB 结果目录或文件路径（若原路径失效，先做小范围只读查找或直接询问新路径；绝不修改、移动、重命名或删除用户的原始图像文件）。
   - 确认哪张是目的蛋白、曝光时间标签（如 1.5S、2S）、哪张是内参（如 actin）、各泳道从左到右的名称或分组。向用户确认要统计的分子量范围（若未提供 Marker 示意图则主动询问）。

2. **确定候选 ROI（`[x, y, 宽, 高]`）**
   - 目的膜与内参膜若是分开拍的，必须在各自原图上分别定位 ROI（两张膜在成像仪上的摆放位置常有横向偏移，不要默认共用内参坐标）。
   - 按用户偏好的“加宽矩形 + 波谷定高”风格定位：上下沿卡在条带上下相邻波谷，宽度覆盖条带左右完整边缘并留少量余量且不跨进相邻泳道。
   - 生成一个临时 `job.json`（格式见 `references/methods_and_parameters.md`），`output_dir` 指向当前任务的输出目录（例如工作区下的 `output/<实验名>`）。

3. **先出预览图给用户确认位置（必做，除非用户明确说不用确认直接跑）**
   - 运行：
     `& "<PYTHON>" "<SKILL_DIR>\scripts\run_wb.py" --config "<job.json绝对路径>" --preview`
   - 把生成的 `ROI预览_*.png` 用 `present_files` 展示给用户，并附上简要说明（例如分子量参考、框内有几条带、是否建议合并或单选框）。
   - 根据用户反馈调整 ROI（例如加宽、改框哪个峰），直到用户确认位置准确。

4. **正式调用 ImageJ 1.53e 批处理**
   - 用户确认后运行（去掉 `--preview`）：
     `& "<PYTHON>" "<SKILL_DIR>\scripts\run_wb.py" --config "<job.json绝对路径>"`
   - 该脚本自动在纯英文暂存目录里调 `D:\ImageJ` 的 Java 批处理跑固定的 `ij_densitometry.js`，把 ImageJ 原生 Results CSV 拷回输出目录，并生成汇总 Excel、CSV 和含中英文方法学的 `.md` 报告。

5. **汇报结果与质量控制（重要）**
   - 汇报各泳道 Net IntDen（净积分灰度）及内参归一化结果，列出最终生成文件的完整路径并用 `present_files` 展示核心交付物。
   - 检查并提醒两个常见 WB 定量陷阱：
     a) **像素触底饱和**：`ROI与背景明细` 工作表和原图中亮度=0（最黑端截顶）的像素占比若明显偏高（如 >1–5%），提醒用户缩短曝光。
     b) **非线性灰阶压缩**：若有多个曝光时间，对比其净积分比值是否接近理论曝光时间比（例如 2S/1.5S 理论为 1.33）；若比值接近 1，提示成像导出做了对比度压缩，差异会被压缩。
   - 向用户说明可以直接使用报告 `.md` 里生成好的中英文方法学段落（已自动填入本次 ImageJ 版本、目的蛋白名、内参名）。

## 用户文件操作纪律（必须遵守）
- 凡涉及删除、移动、重命名文件，只做只读扫描和给出路径清单 + PowerShell 命令模板供用户自己在 WorkBuddy 外执行，绝不自行执行删除或移动。
- 本流程自身的暂存目录由脚本自动新建在 `C:\Users\Public\Documents\wb_ij_jobs\` 下，不清理用户原图；任务结束后按用户习惯询问是否需要清理中间产物，并提供清单和命令模板。
