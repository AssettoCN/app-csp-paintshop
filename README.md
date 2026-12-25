# 赛车涂装工坊（Paintshop）

## 简介与前置要求

在《神力科莎》（Assetto Corsa）中，用鼠标或数位笔直接在车身上绘制涂装，完成后可导出贴图。

这是 AssettoCN 汉化的独立中文版，沿用上游的 Unlicense。需要安装 Custom Shaders Patch（CSP）。本版的 `manifest.ini` 未指定最低版本，建议 CSP 0.3.1 build 4302 或更新。

## 安装方式

**推荐通过 OpenShelf 游戏内伴侣一键热装。** [查看「赛车涂装工坊」商店详情页](https://openshelf.acmods.cn/apps/csp-paintshop)

也可使用本仓库的 ZIP 安装包。

1. 从 [Releases](https://github.com/AssettoCN/app-csp-paintshop/releases) 下载 `csp-paintshop-v1.1.4-cn.1.zip` 和同一版本的 `SHA256SUMS.txt`。
2. 在下载目录打开 PowerShell，运行 `Get-FileHash .\csp-paintshop-v1.1.4-cn.1.zip -Algorithm SHA256`，将结果中的哈希值与 `SHA256SUMS.txt` 里的对应值比对。
3. 校验一致后，将 ZIP 拖入 Content Manager 确认安装，或将包内的 `apps/` 解压到 Assetto Corsa 根目录。确认 `apps/lua/csp-paintshop/` 下直接包含 `manifest.ini` 和 `csp-paintshop.lua`。

## 使用说明

进入赛道，从应用栏打开 **Paintshop**，将视角对准赛车。

1. **选择绘制区域**　建议先选用素色涂装。按住 Shift 点击车身开始绘制。若要使用自定义环境光遮蔽（AO）贴图，按住 Ctrl+Shift 点击车身，再选择贴图文件。
2. **绘制涂装**　用笔刷（B）或橡皮擦（E）修改底色，用贴花（S）和文字（T）添加图案与编号。遮罩（M）可限制落笔区域，Y 可切换对称绘制，Alt+B 可切换到模糊／涂抹工具。
3. **保存与导出**　按 Ctrl+S 保存可继续编辑的图像，保存时不叠加 AO。下次用 Ctrl+O 打开。要得到含 AO 的成品，请点击「导出贴图」或按 Ctrl+Shift+Alt+S。
4. **导入与恢复**　右键点击「打开」可选择「导入…」，在当前图像上叠加另一张图。右键点击「保存」可选择「另存为…」。要找回备份，可在任一右键菜单中选择「打开自动保存文件夹」。

## 上游来源、许可与汉化

原作者为 x4fab。[上游仓库 app-paintshop](https://github.com/ac-custom-shaders-patch/app-paintshop) 提供源代码，本版运行文件来自 CSP App Shelf 的 [Paintshop 1.1.4 官方安装包](https://acstuff.club/app/app-loader/app-Paintshop-1.1.4.zip)。

AssettoCN 汉化了画笔设置、工具提示、文件对话框和画布操作提示。笔刷、贴花和字体沿用官方安装包中的原始资源。上游 Unlicense 原文见 [LICENSE](LICENSE)，资源出处与汉化范围见 [NOTICE.md](NOTICE.md)。
