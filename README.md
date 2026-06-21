# 坦克大战 - Battle City

经典坦克大战游戏的 HTML5 实现，使用 Canvas 原生渲染，无需任何外部依赖。

## 游戏截图

![坦克大战](https://img.shields.io/badge/HTML5-游戏-blue)
![Canvas](https://img.shields.io/badge/Canvas-2D-green)
![License](https://img.shields.io/badge/License-MIT-orange)

## 游戏玩法

- **目标**: 保护基地（鹰旗），消灭所有敌方坦克
- **操作**: 键盘方向键 / WASD 移动，空格 / J 射击
- **关卡**: 通关后进入下一关，难度递增
- **生命**: 初始 3 条命，被击中或基地被摧毁则游戏结束

## 操作说明

| 按键 | 功能 |
|------|------|
| ↑ ↓ ← → | 移动坦克 |
| W A S D | 移动坦克（备选） |
| 空格 / J | 射击 |
| P | 暂停/继续 |
| Enter | 开始游戏 / 重新开始 / 下一关 |

## 特性

- 砖墙（棕色）：可被子弹摧毁
- 钢墙（灰色）：不可摧毁
- 敌方 AI 坦克自动巡逻、射击
- 爆炸粒子效果
- 得分记录
- 关卡系统（2个内置关卡，循环递增）
- 移动端触屏支持

## 运行方式

直接在浏览器中打开 `index.html` 即可游玩。

## License

MIT
