> ⚠️ **迁移说明 / Migration Notice**
>
> 本仓库的内容已合并到 [Badlands_coupling_fixedStrata](https://github.com/HonghaoXiong/Badlands_coupling_fixedStrata)。
> 请使用合并后的仓库获取最新版本（包含 strata 可选化、cumdiff 修复、输出修复及本仓库的 restart bypass）。
>
> This repository's content has been merged into [Badlands_coupling_fixedStrata](https://github.com/HonghaoXiong/Badlands_coupling_fixedStrata).
> Please use the merged repository for the latest version (includes optional strata, cumdiff fix, output fix, and the restart bypass from this repo).

---

# Bypass Badlands Restart Strata File Requirement
# 取消 Badlands 重启时的地层文件强制要求

## Introduction / 简介

This repository contains a modified version of `strataMesh.py` for the Badlands surface process modelling software.
The modification resolves a `ValueError` that occurs when restarting a coupled simulation (e.g., with Underworld2) if the strata restart files (`sed.time*.hdf5`) are missing.

By default, Badlands halts execution if it cannot find the strata restart files. This patch changes that behavior to issue a **warning** and **proceed without loading the strata data** (resetting the strata step to 0). This is useful when the strata output is not required for the restart or was disabled in the previous run.

本项目包含 Badlands 地表过程模拟软件中 `strataMesh.py` 文件的修改版本。
该修改解决了在重启耦合模拟（例如与 Underworld2 耦合）时，如果缺少地层重启文件（`sed.time*.hdf5`）会导致 `ValueError` 报错的问题。

默认情况下，如果 Badlands 找不到地层重启文件，会终止运行。此补丁将该行为更改为**发出警告**并**在不加载地层数据的情况下继续运行**（将地层步数重置为 0）。这在不需要地层输出进行重启，或者在上一次运行中禁用了地层输出时非常有用。

## Modification Details / 修改详情

**File / 文件**: `badlands/underland/strataMesh.py`

**Change / 变更**:
In the `__init__` method, the code checks for the existence of the restart folder and files.
在 `__init__` 方法中，代码会检查重启文件夹和文件是否存在。

**Original Logic / 原始逻辑**:
Raises a `ValueError` if the file is missing.
如果文件丢失，则抛出 `ValueError`。
**Modified Logic / 修改后的逻辑**:
Prints a warning message and resets `rstep` to 0, allowing the initialization to proceed as if it were a fresh start for the strata module.
打印警告信息并将 `rstep` 重置为 0，允许初始化继续进行，就好像地层模块是重新开始一样。

```python
if restartncpus == 0:
    print(f"WARNING: The requested time step {rstep} for the restart simulation cannot be found in the restart folder. Proceeding without loading strata restart data.")
    rstep = 0
```

## Usage / 使用方法

1.  **Backup** your existing `strataMesh.py` file:
    **备份** 您现有的 `strataMesh.py` 文件：
    ```bash
    cp /path/to/site-packages/badlands/underland/strataMesh.py /path/to/site-packages/badlands/underland/strataMesh.py.bak
    ```

2.  **Replace** with the file from this repository:
    使用本仓库中的文件**替换**原文件：
    ```bash
    cp strataMesh.py /path/to/site-packages/badlands/underland/strataMesh.py
    ```

## Disclaimer / 免责声明

This patch is provided "as is". Please ensure you understand the implications of ignoring missing restart data for your specific simulation needs.
本补丁"按原样"提供。请确保您了解忽略缺失的重启数据对您的特定模拟需求可能产生的影响。
