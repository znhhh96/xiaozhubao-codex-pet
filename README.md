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

## 技术规格

- Codex sprite version：`2`
- 图集格式：WebP（RGBA）
- 图集尺寸：`1536 × 2288`
- 单元格尺寸：`192 × 208`

