# wb-densitometry

一个用于 **WorkBuddy AI** 的用户级技能（Skill）：调用本机 **ImageJ（1.53e 验证）批处理**完成 Western blot (WB) 条带灰度定量与内参归一化。算法与输出格式固定，跨任务只需替换 ROI 坐标和图片路径。

## 功能特点
- **ImageJ 原生测量**：所有灰度值由 ImageJ 原生 `getStatistics` / `IntDen` 计算，并由 `ResultsTable.saveAs` 导出官方 Results CSV（方便在论文方法学中规范引用 ImageJ）。
- **固定算法**：原图反相（Invert）→ 矩形 ROI → 上下边缘各 3 行均值作线性插值基线扣除局部背景 → 净积分光密度（Net IntDen）→ 目的蛋白 / 内参（如 β-actin）归一化。
- **先预览后定量**：默认先出带框和坐标的 `ROI预览_*.png` 供人工确认位置，确认后再正式跑 ImageJ。
- **质控提醒**：自动提示强带像素触底饱和（亮度=0）以及多曝光间非线性灰阶压缩风险。
- **自动产出交付物**：汇总 Excel（无需 openpyxl）、CSV、ImageJ 原生 Results CSV，以及可直接用于论文的**中英文方法学段落**。

## 环境要求
- **Windows + WorkBuddy AI**（本技能为本地 WorkBuddy 技能）。
- **ImageJ 1.x**：目录内需有 `ij.jar`（最好自带 `jre/bin/java.exe`，否则需要系统 Java 在 PATH 中）。验证版本为 ImageJ 1.53e。
  - 默认自动查找 `D:/ImageJ` 等常见位置；若在其他位置，可在环境变量中设置 `WB_IMAGEJ_HOME`，或在 `job.json` 中配置 `"imagej_home"`。
- **Python 3（3.7+）**：需要 `numpy` 和 `Pillow`（`python -m pip install numpy pillow`）。不依赖 `openpyxl` 或 `matplotlib`。

## 安装方法（恢复/迁移到任意电脑）
本仓库根目录即为完整的技能文件夹内容（包含 `SKILL.md`）。

1. 下载本仓库（GitHub 页面点击 **Code → Download ZIP**，然后解压）。
2. 把整个 `wb-densitometry` 文件夹放到你的 WorkBuddy 用户技能目录：
   ```
   C:/Users/<你的用户名>/.workbuddy-ai/skills/wb-densitometry/
   ```
   确保文件路径为：
   ```
   C:/Users/<你的用户名>/.workbuddy-ai/skills/wb-densitometry/SKILL.md
   ```
3. 重启 WorkBuddy AI 使其加载技能。

## 使用方式
在 WorkBuddy 中新建任务对话，直接发送：
> 用 wb-densitometry 技能帮我做 WB 灰度分析。图片在 `D:/你的目录`，目的蛋白是 XXX，内参是 β-actin，分子量范围 xxx–xxx kDa。先画 ROI 预览图给我看位置，确认后再跑。

也可以直接命令行调用脚本（参见 `examples/job.example.json`）：
```bash
# 仅生成 ROI 预览图（不跑 ImageJ）
python scripts/run_wb.py --config examples/job.example.json --preview

# 正式调用 ImageJ 批处理并导出结果
python scripts/run_wb.py --config examples/job.example.json
```

## 仓库结构
```
wb-densitometry/
├── SKILL.md                              # WorkBuddy 技能入口与标准操作流程 (SOP)
├── scripts/
│   ├── ij_densitometry.js                 # ImageJ 批处理 Nashorn 脚本（算法固定）
│   └── run_wb.py                          # Python 驱动器（路径暂存、预览、调用与汇总）
├── references/
│   └── methods_and_parameters.md          # 固定算法公式、参数说明与踩坑记录
├── examples/
│   └── job.example.json                   # 配置示例
├── README.md
└── LICENSE
```

## License
**PolyForm Noncommercial License 1.0.0** — 允许用于科研、教学、个人等非商业用途（可自由使用、修改、分发）；**禁止商业用途**。详见 `LICENSE` 文件。
