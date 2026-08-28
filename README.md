# ⌨️ NOIR 48 · 交互式 3D 打字机

> 来源：[Z.ai - typewriter-gao3](https://typewriter-gao3.space-z.ai/) 的镜像项目

一个基于 Three.js 构建的精美 3D 交互式打字机，支持实时打字、机械拆解、零件预览等功能。

## ✨ 功能特性

- ⌨️ **实时打字** — 键盘输入驱动 3D 动画，字模击打纸张
- 💥 **拆解视图** — 0-100% 爆炸滑块，展示内部机械结构
- 🔍 **零件预览** — 点击零件可全屏环绕查看
- 🏪 **售货台模式** — 切换不同型号打字机
- 🔊 **机械音效** — Web Audio API 合成击键/回车声
- 🖼️ **纸张导出** — 保存打字内容为 PNG
- 💡 **灯光系统** — 暖光/冷光/戏剧光三种模式
- 🎬 **后期效果** — UnrealBloom 辉光、ACES 色调映射

## 🚀 快速开始

```bash
git clone https://github.com/bear20252026/noir48-3d-typewriter.git
cd noir48-3d-typewriter

# 直接打开（需要联网加载 Three.js）
start index.html

# 或使用任意静态服务器
npx serve .
```

## 🎮 操作指南

| 操作 | 说明 |
|------|------|
| 键盘打字 | 激活输入，按键驱动 3D 动画 |
| 拖拽 | 旋转视角 |
| 滚轮 | 缩放 |
| Esc | 退出预览/停止演示 |
| 滑块 | 控制拆解程度 |

## 🛠️ 技术栈

- Three.js (CDN via jsdelivr)
- Web Audio API
- Canvas 2D (纸张渲染)
- CSS 动画 (UI)

## ⚠️ 注意事项

- 需要联网加载 Three.js 库
- 推荐使用 Chrome/Firefox/Edge 等现代浏览器

## 📄 License

MIT License
