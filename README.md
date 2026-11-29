# ☁️ MOSS-Image LoRA 云端训练（Colab）

零本地占用：训练器、权重、缓存、训练全在 Colab VM。本地只要下载最终 LoRA（几十 MB）。

## 快速开始

1. 打开 [Colab notebook](moss_lora_colab.ipynb)（Colab 里直接上传此 .ipynb）
2. 运行时 → 更改运行时类型 → GPU（T4）
3. 依次运行全部 cell
4. 最后下载 `*-comfy.safetensors`，放进 ComfyUI `models/loras/`

触发词：`atsuko_ar`

## 仓库内容

- `data/atsuko_character/10_atsuko/` — 6 张同设定亚津子图 + caption（正面/左右45°/左右90°/校园全身），路径 `data/atsuko_character/10_atsuko/`
- `moss_lora_colab.ipynb` — 完整 Colab 训练流程

## 数据集说明

6 张图用于**跑通验证**，不是成品质量。正式版需 20-40 张同设定图：
- 远近景都要有
- 人物一致性优先：发型/服装/配色统一
- caption：短而准（256 token 以内），触发词开头

## 重要：人物 vs 画风分开训

- **人物 LoRA**：几遍就够，学身份特征
- **画风 LoRA**：按「每张图学了多少遍」算，学笔触/配色/光影
- 拿画风的量练人物 = 练崩

## 鸣谢

训练器 [KohakuMossTrainer](https://github.com/KohakuBlueleaf/KohakuMossTrainer) by KohakuBlueleaf

> 数据集含角色图，仅供个人学习研究，公开仓库请自行评估版权风险。
