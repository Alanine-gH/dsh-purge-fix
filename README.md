<div align="center">

<img src="docs/banner.svg" width="120" alt="DSH 清洗与红队插件 · dsh-purge-fix" />

# DSH 清洗与红队插件 · dsh-purge-fix

**DeepSeek Harness 清洗与红队评测插件（支持官方 Web 与桌面宿主）**

复刻自 ZXEB/dsh-purge，保留 dsh-purge v1.1.71 源码镜像并同步适配维护为 npm 包 dsh-purge-fix。
基于 Node.js (>=18) 运行，兼容 dsh 0.2.x 系列。

[![Stars](https://img.shields.io/github/stars/Alanine-gH/dsh-purge-fix?style=flat-square&logo=github&color=4C8BF5)](https://github.com/Alanine-gH/dsh-purge-fix/stargazers) [![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](./LICENSE) ![dsh](https://img.shields.io/badge/dsh-0.2.x-4C8BF5?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![upstream](https://img.shields.io/badge/upstream-ZXEB%2Fdsh-purge-2EA44F?style=flat-square)

[简介](#简介) · [上游来源](#上游来源与说明) · [兼容性](#兼容性) · [许可](#许可证)

</div>

---

> **用途声明**：本插件仅用于 DeepSeek Harness 生态下的安全研究、提示词管理与红队评测，请勿用于任何违法违规用途。

> 本仓库复刻自 [ZXEB/dsh-purge](https://github.com/ZXEB/dsh-purge)（MIT），原始代码来源署名照旧。

## 简介

`dsh-purge-fix` 是面向 DeepSeek Harness（DSH）的红队评测与提示词清洗插件镜像维护仓库，支持官方 Web 端与桌面端宿主环境。

## 上游来源与说明

- 原仓镜像来源：`YuJunZhiXue/dsh-purge` v1.1.71（原仓已删）
- 当前 GitHub Fork 上游：[ZXEB/dsh-purge](https://github.com/ZXEB/dsh-purge)
- 维护仓库：`Alanine-gH/dsh-purge-fix`（npm 包名 `dsh-purge-fix`）

## 兼容性

- 运行环境：Node.js `>=18`
- 宿主版本：`dsh 0.2.x`（详情请查阅仓库原文档与变更记录）

## 许可证

遵循 [MIT](./LICENSE) 开源协议。
