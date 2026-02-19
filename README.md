# OpenClaw Com-Use Skill

让 OpenClaw 像人类一样操作你的电脑。

## 这是什么？

Com-Use (Computer Use) Skill 为 OpenClaw 提供**原生 GUI 操作能力**。当 API、脚本无法解决问题时，OpenClaw 可以直接控制你的鼠标、键盘，像真人一样与电脑交互。

## 能做什么？

| 能力 | 说明 |
|------|------|
| 📸 截图 | 截取当前屏幕，获取视觉反馈 |
| 🖱️ 鼠标点击 | 在指定坐标点击、双击、右键 |
| 🪟 窗口操作 | 激活窗口、获取所有窗口信息 |
| 💬 微信消息 | 发送消息到指定对话 |

## 给谁用？

- **OpenClaw 用户**：安装后即可让 AI 操作你的电脑
- **其他 OpenClaw 开发者**：参考实现，为自己的 skill 添加 GUI 能力

## 安装

### 1. 安装依赖

确保系统已安装 Python 和必要的库：

```bash
pip install pyautogui pyperclip
```

macOS 额外需要：
```bash
# 授予终端/IDE 辅助功能权限
系统设置 → 隐私与安全性 → 辅助功能 → 添加你的终端/IDE
```

### 2. 安装 Skill

将本仓库克隆到 OpenClaw skills 目录：

```bash
cd ~/.openclaw/skills
git clone https://github.com/mwufllaga/openclaw-com-use-skill.git com-use
```

### 3. 配置 OpenClaw

在 `~/.openclaw/openclaw.json` 中添加工具允许：

```json
{
  "tools": {
    "allow": [
      "capture_screenshot",
      "get_all_windows_info",
      "activate_window",
      "click_mouse",
      "send_wechat_message"
    ]
  }
}
```

重启 OpenClaw 生效。

## 使用示例

安装后，OpenClaw 会自动获得以下工具：

```python
# 截图查看当前屏幕
capture_screenshot()

# 获取所有窗口信息
get_all_windows_info()

# 激活指定窗口
activate_window(appName="WeChat")

# 在屏幕坐标 (100, 200) 点击
click_mouse(x=100, y=200)

# 发送微信消息
send_wechat_message(target="Mwu！", content="Hello from OpenClaw")
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `SKILL.md` | Skill 元数据，OpenClaw 加载时使用 |
| `instruction.md` | 详细使用指南，OpenClaw 读取后知道如何操作 |

## 原理

本 skill 通过 OpenClaw 的 **Extension 机制** 暴露工具：

1. **global-tools** Extension 提供实际工具实现（Python + Node.js）
2. **com-use skill** 提供使用指导和上下文
3. OpenClaw 通过 `tools.allow` 配置启用这些工具

## 注意事项

⚠️ **安全提示**
- 这些工具可以实际控制你的鼠标和键盘
- 只在信任的 OpenClaw 实例上启用
- 不要在共享/公共环境中使用

⚠️ **macOS 权限**
- 首次使用需要在系统设置中授予辅助功能权限
- 截图需要屏幕录制权限

## 相关项目

- [WeChat Connector](https://github.com/mwufllaga/wech--connector-for-openclaw) - 微信消息收发集成

## License

MIT
