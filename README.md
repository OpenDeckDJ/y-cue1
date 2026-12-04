# OpenDeck Y-Cue1

> 赛博工坊（CyberStudioCN）旗下 OpenDeck 生态的第一个硬件产品。
> GitHub 命名空间：`opendeckdj`，repo 前缀 `opendeck-*`。

## 这是什么

Y-Cue1 —— OpenDeck 生态下的 DJ 设备/配件产品（小产品之一）。

- 平台：GD32F303RCT6 + Keil MDK
- 基础：官方 USB Audio Headphone 例程二次开发
- 架构：USB FS isochronous OUT → 环形缓冲 → SOF → DMA0 CH4 → I2S(SPI1) → codec

## 状态

🆕 目录骨架已建立（2026-11-25），代码尚未推进。
- 详细项目状态：`projects/y-cue1.md`（唯一权威，续接先读）
- 本 repo 将承载开源版本，待代码就绪后迁移/初始化

## 目录约定（待代码迁入后填充）

按「Agent 收录方法论」（`projects/agent-onboarding-method.md`）搭：
- 把编译/烧录/验证封装成一条命令闭环的 CLI
- `SKILL.md` 主动装进各主流 agent
- `llms.txt` + 独立域名负责被发现

## 待办
- [ ] Y-Cue1 代码就绪后迁入本 repo
- [ ] 封装编译/烧录/验证 CLI
- [ ] 写 SKILL.md + llms.txt
