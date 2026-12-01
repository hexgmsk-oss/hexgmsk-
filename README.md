# code-style-comm

给通信方向 C/C++ 代码（UART / CAN / RS485 / socket，含 ESP32 / STM32）写**教学级注释**的 Claude Code 技能。

判据只有一条：**大一刚学完 C、刚开始写 C++ 的人，能顺着读下来，不用回头翻书。**

只加注释，不改逻辑、不重构、不换库。

## 特点

- **十项注释成分**，每条带可数判据：文件头引语、`#include` 逐条、前览+结构图、分步正文、函数块、`// *`、陌生类型锚定、【特别声明】、【难点解析】、`// !` 危险项。
- **三种标记**：`// *`（干什么）、`// ?`（解释/来源/怎么搜）、`// !`（会出事：丢数据/重启/静默失败）。
- **十三种符号形态**，按路由表从上往下判定、命中即停：位表、序列、偏移表、环形缓冲区、状态表、参数表、回调、函数块、宏、状态类型、字段表、句柄、其他。
- **覆盖 ESP32 / STM32**：ESP-IDF / Arduino 与 HAL 的句柄、中断、DMA、CRC、环形缓冲等都有现成模板和坑清单。

## 安装

```bash
# 1. 下载
git clone https://github.com/hexgmsk-oss/hexgmsk-.git
cd hexgmsk-

# 2. 把 skill 放到用户级 skills 目录
mkdir -p ~/.claude/skills/code-style-comm
cp -r SKILL.md references ~/.claude/skills/code-style-comm/

# 3. 把关闭命令放到 commands 目录
cp code-style-off.md ~/.claude/commands/
```

Windows 用图形界面复制也行：

- `SKILL.md` 和 `references/` 复制到 `C:\Users\<你>\.claude\skills\code-style-comm\`
- `code-style-off.md` 复制到 `C:\Users\<你>\.claude\commands\`

装完重启 Claude Code 即可。

## 使用

| 动作 | 命令 |
| --- | --- |
| 开启注释模式 | `/code-style-comm` |
| 关闭注释模式 | `/code-style-off` |

- 开启后，本会话按教学级规则给代码写注释。
- 没发命令时不套用，正常回答，不主动询问。
- 超过 300 行的代码会先报数，询问拆 `.h` / `.c` 还是只注片段。

## 目录

```
.
├── SKILL.md          # 总纲 + 十项 + 十三形态路由表
├── code-style-off.md # 关闭命令
├── references/       # 12 个按需读的模板
├── README.md
└── LICENSE
```

## 许可

MIT
