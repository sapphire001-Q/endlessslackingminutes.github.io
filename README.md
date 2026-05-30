# 🎰 亿分钟摸鱼 / Endless Slacking Minutes

> "一个越摸鱼越爽，越爽越容易被抓的高压 Slot 游戏。"

移动端 Web 竖屏，60秒高压摸鱼体验。

## 快速开始

```bash
# 启动开发服务器
npm run dev

# 浏览器打开 http://localhost:3000
```

## 项目架构

```
time-is-money/
├── config/          # 📊 数值配置（Excel 可编辑 → JSON）
├── assets/          # 🎨 资产文件（图片/音频，可替换）
├── src/             # 📝 源码
│   ├── core/        #   核心引擎（EventBus, StateMachine, GameLoop）
│   ├── systems/     #   游戏系统（Slot, Risk, Combo, Boss...）
│   ├── ui/          #   UI 渲染层
│   ├── assets/      #   资产管理层
│   └── utils/       #   工具函数
├── styles/          # 🎨 样式
├── docs/            # 📖 文档
└── scripts/         # 🛠 工具脚本
```

## 核心设计原则

| 原则 | 说明 |
|------|------|
| **低耦合** | 系统间通过 EventBus 通信，无直接依赖 |
| **配置驱动** | 所有数值从 JSON 加载，Excel 可编辑 |
| **资产可替换** | AssetRegistry 集中管理路径，换皮不改代码 |
| **Bug 可定位** | 分级日志 + 状态快照 + SeededRNG |

## 架构文档

详细架构设计见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## 调试模式

URL 添加 `?debug=1` 启用调试面板（作弊功能 + 状态快照）

## 数值调整

1. 直接编辑 `config/*.json` 文件
2. 或编辑 `config/game-balance.xlsx`，运行 `npm run export-config` 导出 JSON

## 资产替换

1. 将新素材放入 `assets/` 对应目录
2. 修改 `src/assets/AssetRegistry.js` 中的路径映射
3. 刷新页面即可
