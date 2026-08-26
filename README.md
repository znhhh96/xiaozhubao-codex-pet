# 小猪包 · Codex 自定义宠物

小猪包是一只爱妈妈、固执又黏人的奶油白土松，穿着黄绿色胸背。

这是一个 Codex v2 自定义宠物包。

## 文件

- `pet.json`：宠物名称、ID、描述和版本配置。
- `spritesheet.webp`：小猪包的完整动作与朝向动画图集。

安装时只需要这两个文件，并且必须放在同一个目录中。

## Windows 安装

下载本仓库后，在仓库目录中打开 PowerShell，运行：

```powershell
$target = Join-Path $env:USERPROFILE '.codex\pets\xiaozhubao'
New-Item -ItemType Directory -Path $target -Force | Out-Null
Copy-Item -LiteralPath '.\pet.json' -Destination (Join-Path $target 'pet.json') -Force
Copy-Item -LiteralPath '.\spritesheet.webp' -Destination (Join-Path $target 'spritesheet.webp') -Force
```

安装后的目录结构：

```text
C:\Users\<用户名>\.codex\pets\xiaozhubao\
├── pet.json
└── spritesheet.webp
```

如果宠物没有立即出现，请重启 Codex。

## 让 Codex 帮忙安装

把本仓库链接发送给 Codex，并使用下面的提示语：

```text
请从这个 GitHub 仓库下载并安装 Codex 自定义宠物“小猪包”：
https://github.com/znhhh96/xiaozhubao-codex-pet

请下载仓库根目录中的 pet.json 和 spritesheet.webp，不要修改或重新生成文件，然后将它们一起安装到：
~/.codex/pets/xiaozhubao/

Windows 下等价于：
C:\Users\<我的用户名>\.codex\pets\xiaozhubao\

请确认两个文件直接位于同一个 xiaozhubao 文件夹中，并确认 pet.json 的 spriteVersionNumber 为 2。安装完成后告诉我最终路径；如果没有立即显示，请提醒我重启 Codex。
```

## 维护者：如何发布新版本

这里有两种不同的“版本”：

- `pet.json` 中的 `spriteVersionNumber` 是 Codex 图集格式版本。本项目使用 v2 图集，因此它必须保持为 `2`；普通的动作或画面更新不要把它递增为 `3`。
- `v1.1.0` 这类 Git 标签是宠物内容版本，可按每次发布的实际内容递增。

### 1. 同步仓库

首次维护时克隆仓库；已有本地仓库则直接进入目录并拉取最新的 `main`：

```powershell
# 首次维护时执行
git clone https://github.com/znhhh96/xiaozhubao-codex-pet.git
Set-Location '.\xiaozhubao-codex-pet'

# 已有本地仓库时从这里开始
git switch main
git pull --ff-only origin main
```

首次从这台电脑推送时，可以先用 GitHub CLI 登录并配置 Git：

```powershell
gh auth login
gh auth setup-git
```

### 2. 替换最终文件

通常只需要用验证通过的新图集覆盖仓库根目录中的 `spritesheet.webp`：

```powershell
Copy-Item -LiteralPath 'C:\path\to\new\spritesheet.webp' -Destination '.\spritesheet.webp' -Force
```

只有名称、描述或文件名发生变化时才修改 `pet.json`。不要修改宠物 ID `xiaozhubao`，否则 Codex 会把它识别成另一个宠物。发布仓库只保留 `README.md`、`pet.json` 和 `spritesheet.webp`；不要提交 QA 文件、预览图、参考图、提示词或制作中间文件。

### 3. 发布前检查

至少确认以下内容：

- `pet.json` 是有效 JSON，`spriteVersionNumber` 仍为 `2`，`spritesheetPath` 仍指向 `spritesheet.webp`。
- `spritesheet.webp` 是 `1536 × 2288` 的 RGBA WebP，即 8 列 × 11 行、单元格为 `192 × 208`。
- 9 组标准动作和 16 个朝向均已做视觉检查，没有缺帧、越界、大小跳变、重复身体或异常肢体。
- `git status --short` 中只出现本次确实需要发布的文件。

可在 PowerShell 中执行基础检查。图像检查命令需要 Python 3 和 Pillow：

```powershell
Get-Content -Raw -LiteralPath '.\pet.json' | ConvertFrom-Json | Out-Null
python -c "from PIL import Image; im=Image.open('spritesheet.webp'); assert im.format == 'WEBP' and im.mode == 'RGBA' and im.size == (1536, 2288), (im.format, im.mode, im.size); print(im.format, im.mode, im.size)"
Get-FileHash -Algorithm SHA256 -LiteralPath '.\spritesheet.webp'
git status --short
git diff -- pet.json README.md
```

如果本机安装了 `hatch-pet` 技能，还可以执行完整图集结构校验。请先让 Codex 加载 workspace dependencies，并把返回的 Python 完整路径赋给 `$python`：

```powershell
$validator = Join-Path $env:USERPROFILE '.codex\skills\hatch-pet\scripts\validate_atlas.py'
& $python $validator '.\spritesheet.webp' --require-v2

if ($LASTEXITCODE -ne 0) {
    throw 'spritesheet.webp 校验失败，停止发布。'
}
```

### 4. 提交并推送

只暂存最终发布文件，不要使用 `git add .`。如果 README 也有修改，请在检查暂存区和提交之前一并暂存：

```powershell
git add -- pet.json spritesheet.webp
# 仅在 README 确实有修改时执行下一行
git add -- README.md
git diff --cached --check
git diff --cached --stat
git commit -m 'Update Xiaozhubao animation'
git push origin main
```

需要标记正式内容版本时，可以在推送 `main` 后创建标签：

```powershell
git tag -a v1.1.0 -m 'Xiaozhubao v1.1.0'
git push origin v1.1.0
```

有仓库写入权限的协作者可以直接推送；没有写入权限时，请先 fork 仓库，在自己的分支完成同样的检查后提交 Pull Request。

已经安装过小猪包的用户，在拉取最新版后重新执行上面的“Windows 安装”命令，即可覆盖旧文件。维护者不要对 `main` 使用强制推送。

## 技术规格

- Codex sprite version：`2`
- 图集格式：WebP（RGBA）
- 图集尺寸：`1536 × 2288`
- 单元格尺寸：`192 × 208`
