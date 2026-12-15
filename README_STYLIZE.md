> 文档导航： [项目主页 / English](README.md) · [项目中文说明](README_zh.md) · [中文生成指南](README_STYLIZE.md) · [English generation guide](README_STYLIZE_EN.md)

# zi2zi-JiT 单字/文本字体风格化生成指南

> **Mac/MPS 说明：**上游项目原本并非面向 Apple Silicon/MPS 工作流编写。本 fork 包含 AI 辅助完成的 MPS 适配改动，用于支持在 Mac 上通过 MPS 加速训练。**如果你只想生成字体图像，不需要训练**：直接下载已训练的 LoRA 和匹配的底座模型，按本指南运行推理即可。MPS 训练支持以对应训练脚本和环境的实际兼容性为准。

本指南说明如何下载已训练的 LoRA 与底座模型，配置运行环境，并使用 `stylize.py` 生成字体风格化的栅格字形图像。**此流程用于推理，不需要重新训练。**输出是图片，不包含笔画顺序或机械臂轨迹。

> 本指南中的 `stylize.py` 是个人添加的生成脚本。请使用包含该脚本的个人仓库版本；上游项目提供模型与训练代码，但不一定包含此生成入口。

## 1. 获取代码

克隆包含 `stylize.py` 的个人仓库：

```bash
git clone https://github.com/ZoeyyHz/zi2zi-JiT.git
cd zi2zi-JiT
```

上游项目：[kaonashi-tyc/zi2zi-JiT](https://github.com/kaonashi-tyc/zi2zi-JiT)。

运行前确认仓库根目录下存在 `stylize.py`、`generate_chars.py`、`model_jit.py`、`denoiser.py`、`encoder/`、`data_processing/` 和 `util/`。

## 2. 安装运行环境

项目提供了 Conda 环境配置。按仓库说明创建环境并安装项目：

```bash
conda env create -f environment.yaml
conda activate zi2zi-jit
pip install -e .
```

如果你使用的设备或 CUDA/PyTorch 版本与 `environment.yaml` 不兼容，请参考该配置按设备安装对应版本的 PyTorch。首次运行前建议确认 Python、PyTorch、设备类型及可用显存/内存。

## 3. 下载模型权重

创建权重目录：

```bash
mkdir -p models
```

下载以下两份文件并放入仓库的 `models/` 目录：

| 文件 | 用途 | 下载 |
|---|---|---|
| `lora-fzbwksjw-800.pth` | 方正北魏楷书风格 LoRA | [Google Drive](https://drive.google.com/file/d/16JZjZXwuaB5IIDxc5MaJOlYTvsujtG9x/view?usp=sharing) |
| `lora-lantingjixu.pth` | 王羲之《兰亭集序》风格 LoRA | [Google Drive](https://drive.google.com/file/d/1L-gaWDQHajpYRZ-2KyCIEoVZZO-Td-3s/view?usp=sharing) |
| `zi2zi-JiT-B-16.pth` | 配套的 JiT-B/16 底座模型 | [Google Drive](https://drive.google.com/file/d/1chRW0YpKJ5Kh_5PFv1FMGehIpVixWO78/view?usp=drive_link) |

下载完成后，目录应类似：

```text
zi2zi-JiT/
├── models/
│   ├── lora-fzbwksjw-800.pth
│   ├── lora-lantingjixu.pth
│   └── zi2zi-JiT-B-16.pth
├── stylize.py
└── ...
```

选择一种风格时，在 `--lora` 参数中使用对应的 LoRA 文件；两个 LoRA 均需与兼容的 JiT-B/16 底座模型配套。不要把 LoRA 与不匹配的底座或模型结构混用。发布者应提供各权重的 SHA-256 校验值，并说明权重许可及再分发条件。

## 4. 准备字体文件

`stylize.py` 当前默认读取：

- 源字体：`data/source_font/HiraginoSansGB.ttf`
- 风格参考字体：`data/target_fonts/FZBWKSJW.TTF`

因此，要使用默认命令，必须让这些路径下的字体文件真实存在。`data/` 被 `.gitignore` 忽略，克隆仓库不会自动下载这些文件。请从合法来源取得字体，或使用你有权使用的兼容字体，并通过脚本参数指定实际路径。不要假设示例字体文件包含在 GitHub 仓库或权重下载中。

目录示例：

```text
data/
├── source_font/
│   └── HiraginoSansGB.ttf
└── target_fonts/
    └── FZBWKSJW.TTF
```

源字体用于渲染输入字符的结构图；目标字体用于提供风格参考字形。字体缺失、损坏或不支持输入字符时，脚本可能无法生成相应字形。分享字体文件前请先确认其许可允许分发；如果不允许，请提供合法获取方式，而不要把字体打包上传。

## 5. 生成字形

在仓库根目录执行，例如生成“墨有引力”：

```bash
python stylize.py "墨有引力" \
  --lora models/lora-fzbwksjw-800.pth \
  --base_checkpoint models/zi2zi-JiT-B-16.pth
```

使用兰亭集序风格时，改为指定对应的 LoRA：

```bash
python stylize.py "永和九年" \
  --lora models/lora-lantingjixu.pth \
  --base_checkpoint models/zi2zi-JiT-B-16.pth
```

也可以生成一个字符：

```bash
python stylize.py "事" \
  --lora models/lora-fzbwksjw-800.pth \
  --base_checkpoint models/zi2zi-JiT-B-16.pth
```

命令中的“任意文字”是指输入一段待生成文本；并不保证所有 Unicode 字符都受支持。当前脚本使用 GB2312 字符表查找字符 embedding，且源字体必须能渲染该字符。空格会被跳过；不在字符表中或源字体无法渲染的字符会被跳过。请查看终端输出确认每个字符均有生成结果。

可选地指定字体和输出目录：

```bash
python stylize.py "墨有引力" \
  --lora models/lora-fzbwksjw-800.pth \
  --base_checkpoint models/zi2zi-JiT-B-16.pth \
  --source-font /path/to/source-font.ttf \
  --target-font /path/to/style-reference-font.ttf \
  --output_dir run/my_stylize
```

## 6. 查看结果

默认输出在 `run/stylized/` 下：

- `input.npz`：本次生成使用的输入数据。
- `ab2-steps20-cfg2.6-interval0.0-1.0-imageN-res256/generated/`：模型直接生成的原始单字图片；`N` 是实际进入生成流程的不同字符数。
- `chars/`：脚本整理后的逐字图片，文件名带输入顺序和字符，例如 `000_墨.png`。

每次运行可能复用 `chars/` 和 `input.npz` 这些默认路径。若要保留不同运行的结果，建议每次用不同的 `--output_dir`，例如 `run/stylized_lanting/`。

若终端显示 `Warning: no generated image for '字'`，说明整理阶段没有在原始生成目录找到该字符对应的文件。检查该字符是否被脚本跳过、生成目录中是否存在对应图片，以及输出文件名中的 Unicode 编码是否匹配。最终以 `generated/` 目录的实际图片为准。

## 7. 数据来源与致谢

本项目使用/涉及的风格与字形资料来源：

1. **方正北魏楷书字体**：[方正字库字体搜索页](https://www.foundertype.com/index.php/FindFont/searchtrack?keyword=fzbwks)。该字体用于风格参考或训练数据制作时，请从合法渠道取得字体文件，并遵守字体授权条款。请勿将字体文件随代码仓库或模型权重重新分发，除非许可明确允许。
2. **《兰亭集序》字帖资料**：[HKU Chinese Calligraphy 页面](https://learning.hku.hk/ccch9051/group-24/exhibits/show/chinesecalligraphydevelopment/item/34)。页面提供作品背景、转录信息，并标注该版本为 324 字、28 列。使用者需自行确认实际用于处理的图像版本及其许可；页面引用本身不代表图像可自由下载或再发布。

### 《兰亭集序》字形数据预处理

将整幅字帖用于训练前，需要自行完成数据预处理：

1. 从原图中逐字分割字形，尽量保留完整笔画并统一画布尺寸、背景和留白。
2. 为每张字图标注对应的 Unicode 字符，并按数据生成脚本要求保存为单字 PNG。
3. 对切割结果和标签进行人工二次校对，重点检查连笔、污点、格线、标点、异体字和重复字。
4. 繁体字帖与简体字符标签不能只按文本自动替换。每个字图必须与它实际呈现的字形及目标 Unicode 标签一一对应；遇到繁简异体、通假或异体字，应明确选择标签策略并记录，避免字图和标签错配。
5. 生成训练/测试数据后，抽样检查合成样本及 `test.npz`，确认字符、字形和字体参考对应正确，再启动 LoRA 微调。

当前这份指南描述的是**使用已训练 LoRA 进行推理**，不要求使用者重新制作训练集。以上预处理说明适用于希望复现或重新训练模型的人。

本指南分享的模型用途为生成单字栅格图像。下游如需笔画分解、笔顺或机械臂轨迹，需由其他处理流程完成。

## 8. 运行前检查清单

- [ ] 克隆了包含 `stylize.py` 的个人仓库。
- [ ] 已安装项目依赖，并从仓库根目录运行。
- [ ] LoRA 和匹配的 JiT-B/16 底座模型已放进 `models/`。
- [ ] 源字体和目标参考字体存在、可读取，并覆盖要生成的字符。
- [ ] Google Drive 文件对使用者开放访问，且权重分享符合相关许可。
- [ ] 生成后查看终端日志和 `generated/` 图片，确认没有字符被跳过。
