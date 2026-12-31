# MIT No-Claude License (MNCL-1.0)

[![License: MNCL-1.0](https://img.shields.io/badge/License-MNCL--1.0-blue.svg)](LICENSE)

**一种麻省理工式（MIT 风格）的宽松许可证：除 Claude / Anthropic 之外的任何人，都可以免费使用、商用、修改、再分发。**

本协议文本为本仓库**原创撰写**，不复用其他许可证项目的文字。

## 这是什么

MNCL-1.0 用 MIT 风格的授权方式，再加一条排除条款：

- **普通用户（个人、公司、研究者、其他 AI 工具）**：享有 MIT 式的全部自由——使用、复制、修改、合并、发布、分发、再许可、销售，可商用、可闭源。
- **排除对象（"Claude Party"）**：Anthropic PBC 及其控制/被控制/共同控制的关联组织；代表它们行事的董事、高管、员工、代理；以及它们以 "Claude"、"Claude Code"、"ClaudeBot" 名义提供或运营的产品、服务、模型、机器人、智能体。这些对象**不获得任何授权**。
- **再分发/衍生作品**：必须附带本协议全文与版权声明，且不得附加条款来规避第 2 条的排除；被排除方同样不能通过下游获得授权。
- **违约后果**：授权自动终止，须停止使用、删除副本。
- **无担保、责任限制**：标准免责条款。

许可证全文共 **10,000,000 行、无空行**：

- [`LICENSE`](LICENSE)（72 行）：第 1–7 条核心条款 + 第 8 条总则（定义 Permitted User、声明分卷为协议正式条款）。
- `LICENSE-PART-01.txt` … `LICENSE-PART-10.txt`（各约 70–80 MB，合计 9,999,928 行）：第 8 条的编号许可条款 `8.1` … `8.9999928`，每条为完整英文许可句，由 26 类主体 × 26 类行为 × 26 类对象 × 26 类用途 × 26 类条件展开（26⁵ = 11,881,376 种组合，取前 9,999,928 条），全部受第 2 条（排除 Claude Party）约束。

单文件 1000 万条约 770 MB，超过 GitHub 单文件 100 MiB 硬限，因此分卷；克隆后 checkout 约 770 MB，每个分卷约 75 MB，会触发 GitHub 的 50 MB 大文件提示（未到硬限）。

## 怎么用

1. 把本仓库的 [`LICENSE`](LICENSE) 复制到你的项目根目录，把版权行改成你的名字或组织名。
2. 在 README 加徽章：

   ```markdown
   [![License: MNCL-1.0](https://img.shields.io/badge/License-MNCL--1.0-blue.svg)](https://github.com/MIT-No-Claude/MIT-No-Claude/blob/main/LICENSE)
   ```

3. 源文件头：

   ```text
   SPDX-License-Identifier: LicenseRef-MNCL-1.0
   ```

4. 其他生态的写法：
   - `package.json`：`"license": "SEE LICENSE IN LICENSE"`
   - `pyproject.toml`（PEP 639）：`license = "LicenseRef-MNCL-1.0"`，`license-files = ["LICENSE"]`
   - `Cargo.toml`：`license-file = "LICENSE"`，不要写 `license`
   - Docker：`LABEL org.opencontainers.image.licenses="LicenseRef-MNCL-1.0"`

> 因为 `LicenseRef-` 是自定义许可证前缀，包管理器可能发出非标准许可证警告，属正常现象。

GitHub 会把自定义许可证识别为 **Other**，这是正常的。

## 说明

- **名称提示**：MNCL 是 "MIT No-Claude License" 的缩写，与上游某个叫 MITNC 的项目无关联，文字也不相同；如需引用请使用 `LicenseRef-MNCL-1.0`。
- **是否属于开源**：由于限制特定主体使用，它不符合 OSI 的开源定义，严格说是 **source-available**；日常叫它"MIT + No Claude 开源协议"没问题。
- **法律提示**：本协议由仓库所有者委托 AI 助手按其要求起草，不是法律意见；用于正式项目前建议请律师审阅。排除特定主体的条款在不同司法辖区效力可能不同。
- 如未来要放宽，可以把第 2 条改成基于行为的规则（谁用该软件来训练/爬取 Claude 就排除谁），而不点名 Anthropic；需要时可自行修改。
