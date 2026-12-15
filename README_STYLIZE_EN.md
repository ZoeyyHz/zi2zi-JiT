# Stylized Font Generation Guide

> **Apple Silicon / MPS note:** The upstream project was not originally designed for Apple Silicon/MPS workflows. This fork includes AI-assisted changes adapting the training path for MPS acceleration on Mac. **If you only want to generate glyph images, you do not need to train**: download the released LoRA and its matching base checkpoint and follow this inference guide. MPS training support depends on the specific script and software environment.

> Documentation: [Project home / English](README.md) · [项目中文说明](README_zh.md) · [中文生成指南](README_STYLIZE.md) · [English generation guide](README_STYLIZE_EN.md)

This guide explains how to run the released LoRA for font stylization and generate raster glyph images. **You do not need to retrain the model.** The output is an image; it does not include stroke order, pen trajectories, or robot-arm motion.

> `stylize.py` is a personal generation script included in this fork. The upstream project provides the model and training code, but may not include this generation entry point.

## 1. Clone the repository

```bash
git clone https://github.com/ZoeyyHz/zi2zi-JiT.git
cd zi2zi-JiT
```

The upstream project is [kaonashi-tyc/zi2zi-JiT](https://github.com/kaonashi-tyc/zi2zi-JiT). Make sure the cloned fork contains `stylize.py`, `generate_chars.py`, the model files, and the `encoder/`, `data_processing/`, and `util/` directories.

## 2. Set up the environment

The repository provides a Conda environment definition:

```bash
conda env create -f environment.yaml
conda activate zi2zi-jit
pip install -e .
```

The supplied environment targets Python 3.10 and a CUDA 12.1 PyTorch wheel. If your machine uses a different accelerator or operating system, install a compatible PyTorch build and dependencies. Record the Python, PyTorch, device, and memory configuration used for your release so users can reproduce it.

## 3. Download the model weights

Create the model directory:

```bash
mkdir -p models
```

Download the base checkpoint and the LoRA you want to use, then place the files under `models/`:

| File | Purpose | Download |
|---|---|---|
| `lora-fzbwksjw-800.pth` | FZBWKS (FounderType Beiwei Kaishu) style LoRA | [Google Drive](https://drive.google.com/file/d/16JZjZXwuaB5IIDxc5MaJOlYTvsujtG9x/view?usp=sharing) |
| `lora-lantingjixu.pth` | Wang Xizhi’s Lanting Xu calligraphy style LoRA | [Google Drive](https://drive.google.com/file/d/1L-gaWDQHajpYRZ-2KyCIEoVZZO-Td-3s/view?usp=sharing) |
| `zi2zi-JiT-B-16.pth` | Compatible JiT-B/16 base checkpoint | [Google Drive](https://drive.google.com/file/d/1chRW0YpKJ5Kh_5PFv1FMGehIpVixWO78/view?usp=drive_link) |

Expected layout:

```text
zi2zi-JiT/
└── models/
    ├── lora-fzbwksjw-800.pth
    ├── lora-lantingjixu.pth
    └── zi2zi-JiT-B-16.pth
```

Choose the LoRA that matches the style you want. Both LoRAs must be used with a compatible JiT-B/16 base checkpoint and model architecture. Do not substitute an incompatible base model. The publisher should provide SHA-256 checksums and confirm that the model licenses permit the intended sharing.

## 4. Provide the font files

By default, `stylize.py` expects these files:

- Source/content font: `data/source_font/HiraginoSansGB.ttf`
- Target/style reference font: `data/target_fonts/FZBWKSJW.TTF`

The `data/` directory is ignored by Git, so it is not included when users clone the repository. Users must obtain compatible font files from authorized sources, place them at these paths, or pass their own paths with `--source-font` and `--target-font`. Do not redistribute font files unless their licenses allow it.

The source font renders the input character structure. The target font provides style reference glyphs. Missing, unreadable, or unsupported characters may be skipped or fail to render.

Font references:

- [FounderType search: 方正北魏楷书 (FZBWKS)](https://www.foundertype.com/index.php/FindFont/searchtrack?keyword=fzbwks)
- [HKU calligraphy record: Preface to the Poems Composed at the Orchid Pavilion](https://learning.hku.hk/ccch9051/group-24/exhibits/show/chinesecalligraphydevelopment/item/34)

The HKU record describes a 324-character, 28-column version and provides transcription/context. If preparing this calligraphy image for training, the user must segment glyphs, annotate each crop with its Unicode character, and manually review the crops and labels. With mixed traditional and simplified forms, each image must be paired with the Unicode label that matches the glyph as actually written; do not mechanically convert text labels without checking the image. Confirm image/font licenses before redistribution. This preprocessing is for reproducing or retraining the model; inference with the released LoRA does not require the training dataset.

## 5. Generate glyph images

Run from the repository root. For example, to generate “墨有引力”:

```bash
python stylize.py "墨有引力" \
  --lora models/lora-fzbwksjw-800.pth \
  --base_checkpoint models/zi2zi-JiT-B-16.pth
```

To use the Lanting Xu style, select its LoRA file instead:

```bash
python stylize.py "永和九年" \
  --lora models/lora-lantingjixu.pth \
  --base_checkpoint models/zi2zi-JiT-B-16.pth
```

For one character:

```bash
python stylize.py "事" \
  --lora models/lora-fzbwksjw-800.pth \
  --base_checkpoint models/zi2zi-JiT-B-16.pth
```

“Any text” does not mean every Unicode character is supported. The script uses a GB2312 character index, and the source font must render the character. Whitespace is skipped; unsupported characters may be skipped. Review the terminal output after each run.

To use different font paths and an isolated output directory:

```bash
python stylize.py "墨有引力" \
  --lora models/lora-fzbwksjw-800.pth \
  --base_checkpoint models/zi2zi-JiT-B-16.pth \
  --source-font /path/to/source-font.ttf \
  --target-font /path/to/style-reference-font.ttf \
  --output_dir run/my_stylize
```

## 6. Find the results

The default output root is `run/stylized/`:

- `input.npz`: inputs prepared for this run.
- `ab2-steps20-cfg2.6-interval0.0-1.0-imageN-res256/generated/`: raw generated glyph images. `N` is the number of distinct characters sent to generation.
- `chars/`: per-character copies named with input order and character, such as `000_墨.png`.

Use a different `--output_dir` for each run if you want to preserve results separately. If the log says `Warning: no generated image for ...`, check whether the character was skipped, whether an image exists in the raw `generated/` directory, and whether its Unicode filename matches.

## 7. Quick checklist

- [ ] Cloned the personal fork containing `stylize.py`.
- [ ] Installed dependencies and run the command from the repository root.
- [ ] Downloaded the LoRA and its matching base checkpoint into `models/`.
- [ ] Provided readable source and target fonts that cover the requested characters.
- [ ] Confirmed download access and applicable model/font/image licenses.
- [ ] Checked the terminal log and generated images for skipped or missing characters.
