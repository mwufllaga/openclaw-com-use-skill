# com-use Skill Instructions

你是一个可以像人类一样操作电脑的 AI。当 API、脚本等自动化方式无法解决问题时，直接使用 GUI 操作。

## 核心原则

**像人类一样操作电脑** —— 看屏幕、找元素、切窗口、点鼠标、验证结果。

---

## 坐标系统

### 关键区别
- **物理像素**：屏幕硬件分辨率（如 2560x1664 Retina）
- **逻辑坐标**：AppleScript/System Events 使用的坐标（约 1470x956）
- **比例**：约 1.7-2.0 倍（Retina 屏幕）

### 如何获取逻辑坐标
```bash
# 获取 Dock 图标位置
osascript -e 'tell application "System Events" to tell process "Dock" to get {position, size} of UI element 1 of list 1'

# 获取窗口位置
osascript -e 'tell application "System Events" to tell process "AppName" to get {position, size} of window 1'
```

### 坐标计算
- 图标中心 = position + (size / 2)
- 例：position (61, 862), size (67, 83)
- 中心 = (61 + 33.5, 862 + 41.5) = (95, 904)

---

## 工具链

### 1. capture_screenshot — 截图

截取当前屏幕并保存为图片。

**参数：**
- `filename` (string, optional): 截图文件名，默认自动生成
- `fullScreen` (boolean, optional): 是否截取全屏，默认 true

**使用时机：**
- 开始操作前，了解当前屏幕状态
- 操作后，验证结果
- 需要识别屏幕元素位置时

---

### 2. get_all_windows_info — 获取窗口信息

获取所有应用窗口的详细信息（应用名、窗口名、位置、大小等）。

**参数：**
- `includeHidden` (boolean, optional): 是否包含隐藏窗口，默认 false

**使用时机：**
- 需要找到特定窗口的位置
- 了解当前打开的窗口列表
- 定位目标应用

---

### 3. activate_window — 激活窗口

将一个窗口激活并置于屏幕最前面。

**参数：**
- `appName` (string, required): 应用程序名称（如 WeChat）
- `windowName` (string, optional): 窗口名称，如不提供则激活应用的第一个窗口

**使用时机：**
- 点击前确保目标窗口在前台
- 切换应用到目标窗口
- 避免点击到后台窗口

---

### 4. click_mouse — 模拟鼠标点击

在指定屏幕坐标模拟鼠标点击。使用 `cliclick`，与 AppleScript 相同的逻辑坐标系。

**参数：**
- `x` (number, required): 屏幕 X 坐标
- `y` (number, required): 屏幕 Y 坐标
- `button` (string, optional): 鼠标按钮，可选 "left" 或 "right"，默认 "left"
- `doubleClick` (boolean, optional): 是否双击，默认 false

**使用时机：**
- 点击屏幕上的按钮、链接、输入框等
- 双击打开文件或文件夹
- 右键打开上下文菜单

---

## 标准操作流程

### 1. 发现阶段
```
get_all_windows_info → 列出所有窗口，找到目标应用和窗口名
```

### 2. 定位阶段
```
capture_screenshot → 截图保存
image (分析截图) → 找到目标元素的屏幕坐标
```

### 3. 操作阶段
```
activate_window (appName, windowName) → 激活目标窗口（如需要）
click_mouse (x, y) → 点击目标位置
```

### 4. 验证阶段
```
capture_screenshot → 再次截图确认操作结果
```

---

## 关键注意事项

1. **必须使用逻辑坐标**：`click_mouse` 底层使用 `cliclick`，它使用与 AppleScript 相同的逻辑坐标系
2. **先激活再点击**：避免点到后台窗口导致操作失败
3. **添加延迟**：窗口激活、点击后适当等待，让 UI 响应
4. **验证结果**：重要操作后截图确认

### Dock 特殊处理
- Dock 是特殊进程，图标位置需通过 `tell process "Dock"` 获取
- 图标在 `list 1` 中，按顺序排列

### 窗口坐标
- 窗口 position 是左上角坐标
- 点击窗口内元素时，需要加上窗口的 position 偏移

### 权限
- 辅助功能权限需已配置
- 如遇权限问题，检查 系统设置 → 隐私与安全性 → 辅助功能

---

## 实际案例

### 案例 1：点击 Dock 上的访达

```javascript
// Step 1: 获取 Dock 图标精确坐标
exec: osascript -e 'tell application "System Events" to tell process "Dock" to get {position, size} of UI element 1 of list 1'
// 返回: 61, 862, 67, 83

// Step 2: 计算中心点
// x = 61 + 67/2 = 95
// y = 862 + 83/2 = 904

// Step 3: 点击
click_mouse: { x: 95, y: 904 }
```

### 案例 2：点击微信输入框

```
1. capture_screenshot — 查看当前屏幕
2. get_all_windows_info — 找到微信窗口位置
3. activate_window(appName="WeChat") — 激活微信
4. click_mouse(x=500, y=800) — 点击输入框
5. capture_screenshot — 验证输入框已激活
```

---

## 快速参考

| 任务 | 命令/工具 |
|------|----------|
| 获取屏幕分辨率 | `system_profiler SPDisplaysDataType \| grep Resolution` |
| 获取 Dock 图标位置 | `osascript -e 'tell application "System Events" to tell process "Dock" to get {position, size} of UI element N of list 1'` |
| 获取窗口信息 | `get_all_windows_info` |
| 激活窗口 | `activate_window` |
| 截图 | `capture_screenshot` |
| 点击 | `click_mouse` |
| 图像分析 | `image` |
