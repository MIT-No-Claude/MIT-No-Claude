# MIT + No Claude License (MITNC-1.0)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

**NC = No Claude，不是 NonCommercial。** 除 Anthropic 及其关联方之外，任何人都可以免费使用、商用、修改、再分发和转授权。

## 这是什么

MITNC-1.0 在标准 MIT 许可证的宽松授权上加了一条排除条款：把 Anthropic, PBC 及其关联公司、代表它们行事的员工/承包商/代理，以及它们运营的 Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot 等系统和模型，排除在授权对象之外，并明确保留针对这些对象的全部权利（包括文本与数据挖掘权）。

- **普通用户（个人、公司、研究者）**：享有 MIT 式的权利——使用、复制、修改、合并、发布、分发、再许可、销售。
- **排除对象**（Anthropic 及关联方、代表其行事的系统等）：没有任何授权；不得访问、复制、爬取、训练、微调、蒸馏、评测，也不得生成合成数据或再分发。
- **再分发与衍生作品**（包括权重、数据集、benchmark）必须继续受第 2 条约束。
- **违反第 2 条**：自动终止违约方的权利；非排除方在收到书面通知后 30 天内纠正非故意违规的，可恢复权利。
- 仅仅把作品托管或发布在公共仓库/网站上，不构成违反第 2 条。

许可证全文见 [LICENSE](LICENSE)。

## 怎么用

1. 把本仓库的 [`LICENSE`](LICENSE) 复制到你的项目根目录，把版权行 `Copyright (c) 2026 The Shop` 改成你的名字或组织名。
2. README 加徽章：

   ```markdown
   [![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/MIT-No-Claude/MIT-No-Claude/blob/main/LICENSE)
   ```

3. 源文件头（写成两行，不要在第一行末尾加 `|`）：

   ```text
   SPDX-License-Identifier: LicenseRef-MITNC-1.0
   Rights-Reserved: TDM reserved under EU 2019/790 Art. 4(3), subject to LICENSE
   ```

4. 其他生态的写法：
   - `package.json`：`"license": "SEE LICENSE IN LICENSE"`
   - `pyproject.toml`（PEP 639）：`license = "LicenseRef-MITNC-1.0"`，`license-files = ["LICENSE"]`
   - `Cargo.toml`：`license-file = "LICENSE"`，不要写 `license`
   - Docker：`LABEL org.opencontainers.image.licenses="LicenseRef-MITNC-1.0"`

GitHub 会把自定义许可证识别为 **Other**，这是正常的。

## 来源与版本

- 许可证正文（`LICENSE`）是 **MITNC-1.0** 的冻结原文，来源：[the-shop/mitnc · versions/MITNC-1.0/LICENSE](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE)。正文版权归原作者（The Shop / Mladen Lotar）所有，本仓库仅作镜像与使用说明。
- 上游后来发布了 **MITNC-1.1**（"MIT + No Capture License"），把具名的 Anthropic/Claude 排除改成了基于行为的规则。要专门针对 Claude 的版本，用本仓库的 MITNC-1.0。
- 严格说，由于限制特定主体使用，它不符合 OSI 的开源定义（属于 source-available）；社区通常仍称其为"MIT + No Claude 开源协议"。
