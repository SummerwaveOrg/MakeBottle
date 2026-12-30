# MakeBottle —— 用 `mkbtl` 简便地制作 Summerwave Bottle

本仓库提供 **`mkbtl`** 命令：把已经准备好的整树内容，一步处理成符合 Summerwave
约定的 Bottle 产物，减少手工重定位、签名、打包、校验的重复操作。

## 规划中的用法

> 状态：**尚未实现**。下面的命令与参数只是规划稿，最终以实际实现为准。

```bash
# 把 staging 目录做成瓶子：重定位 -> 签名 -> 打包 -> 校验
mkbtl make test_run_print --version 0.1.0 --tree <staging-dir>

# 只校验一个已编好的产物：架构、签名、位置无关、minos 地板
mkbtl verify out/test_run_print@0.1.0.macos-arm64.tar.bz2 --arch arm64
```

## 与其它仓库的分工

| 仓库 | 职责 |
| --- | --- |
| `SummerwaveOrg/Build` | 具体软件包的构建配方（`build.py`） |
| **`SummerwaveOrg/MakeBottle`** | 把产物做成 Bottle 的通用工具（`mkbtl`） |
| `SummerwaveOrg/Bottle` | 存放最终的 `<名>@<版本>.macos-<arch>.tar.bz2` 与 Release |
| `SummerwaveOrg/SeaLane` | 记录 `sha256` / `file` / `install` 等索引元数据 |

## Bottle 约定

产物名 `<名>@<版本>.macos-<arch>.tar.bz2`，归档根是版本目录的内容
（`bin/` `lib/` `include/` …），与 `Shore/<名>/<版本>/` 同构。

顺序固定为：**编 → 重定位 → 签名 → 打包**；两个架构分别编，不做 universal。

跨仓库的完整约定见 `Summerwave` 仓库的 `docs/CONVENTIONS.md`。
