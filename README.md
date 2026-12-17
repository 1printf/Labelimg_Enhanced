# LabelImg Enhanced

> 基于开源项目 [tzutalin/labelImg](https://github.com/tzutalin/labelImg) 二次开发的图像目标检测标注工具，面向大批量工业/视频抽帧数据标注场景做了效率与稳定性增强。

完整操作说明与快捷键列表请查看：**[中文使用指南 (USAGE.md)](USAGE.md)**

---

## 核心增强功能

针对连续视频帧标注、暗光图像查看及长时间标注易崩溃丢数据等痛点，在原版 `labelImg` 基础上新增/优化了以下能力：

- **崩溃自动恢复**：每 30 秒自动备份未保存标注至 `~/.labelImg_recovery/recovery.json`，异常退出后下次启动自动弹窗恢复（超 7 天自动清理）。
- **防抖自动保存**：开启 `Auto Save mode` 后，每次增删改标注框在 400ms 内自动落盘，无需频繁手动 `Ctrl+S`。
- **连续帧极速标注**：
  - `Space`：**Paste & Next** —— 一键复制上一张图片的标注框并自动跳转下一张，大幅提升相邻视频帧标注效率。
  - `Ctrl+V`：复制上一张图片的全部标注框到当前图。
  - `Ctrl+Shift+V`：组合复制（上一张标注 + 当前选中框）。
- **暗光/过曝辅助查看**：底部新增亮度调节滑块（`Ctrl+Shift++` / `Ctrl+Shift+-` / `Ctrl+Shift+=`），仅调节显示不改动原图。
- **高效标注与质检**：
  - 支持 **单类别模式**（`Ctrl+Shift+S`），免重复弹窗；
  - 新增 **类别筛选下拉框**，快速高亮定位指定类别标注框；
  - 支持 **按住 Ctrl 约束画正方形**（`Ctrl+Shift+R` 切换常驻）；
  - 支持 **一键切换框上标签显示**（`Ctrl+Shift+P`）与 **直接删除废图**（`Ctrl+Shift+D`）；
  - 配置文件 `~/.labelImgSettings.pkl` 采用临时文件原子替换写入，防止异常退出损坏设置。

---

## 快速启动

```bash
pip install pyqt5 lxml
git clone https://github.com/1printf/Labelimg_Enhanced.git
cd Labelimg_Enhanced
python labelImg.py
```

如需指定图片目录与预设类别文件（编辑 `data/predefined_classes.txt`）：

```bash
python labelImg.py /path/to/images data/predefined_classes.txt
```

支持 **PascalVOC (`.xml`)**、**YOLO (`.txt`)**、**CreateML (`.json`)** 三种标注格式，按 `Ctrl+Y` 一键切换。

---

## 致谢与开源协议

- 原项目：[tzutalin/labelImg](https://github.com/tzutalin/labelImg)（MIT License）
- 本仓库保留原项目 MIT 开源协议与完整提交历史，仅面向实际标注提效需求进行功能增强。
