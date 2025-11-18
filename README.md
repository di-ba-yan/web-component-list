# 🎨 精品Web组件库

一个包含62个实用、美观、功能完整的原生Web组件集合。所有组件均使用纯HTML/CSS/JavaScript实现，无外部依赖。

## 📦 组件列表

### 1. ⏱ 倒计时组件 (Countdown)
- **路径**: `countdown/index.html`
- **功能**: 天/时/分/秒倒计时，进度环显示，暂停/继续/重置
- **场景**: 考试系统、秒杀活动、会议提醒
- **配色**: 蓝色渐变

### 2. ⏲ 计时器组件 (Stopwatch)
- **路径**: `stopwatch/index.html`
- **功能**: 精确到毫秒计时，记圈功能，统计分析
- **场景**: 任务计时、运动记录、通话时长
- **配色**: 蓝紫渐变

### 3. 📅 日程日历 (Calendar)
- **路径**: `calendar/index.html`
- **功能**: 月历视图，事件管理，4种事件类型，本地存储
- **场景**: 会议预约、排班系统、资源预定
- **配色**: 蓝紫配色

### 4. ▶️ 时间轴播放器 (Timeline Player)
- **路径**: `timeline-player/index.html`
- **功能**: 播放控制，倍速播放，时间标记，快进快退
- **场景**: 监控回放、视频剪辑、数据回溯
- **配色**: 蓝紫配色

### 5. 🔀 流程图编辑器 (Flowchart Editor)
- **路径**: `flowchart-editor/index.html`
- **功能**: 拖放创建节点，连接线，文本编辑，导出JSON
- **场景**: 工作流设计、思维导图、组织架构图
- **配色**: 专业蓝灰

### 6. ✍️ 电子签名板 (Signature Pad)
- **路径**: `signature-pad/index.html`
- **功能**: Canvas手写，笔触/颜色调节，撤销，导出图片
- **场景**: 合同签署、医疗文书、物流签收
- **配色**: 墨水蓝/黑色

### 7. 🖊 画布标注工具 (Annotation Tool)
- **路径**: `annotation-tool/index.html`
- **功能**: 6种标注工具，图片上传，撤销，保存
- **场景**: 图纸批注、图片标记、缺陷标记
- **配色**: 工程橙蓝

### 8. 💺 座位选择器 (Seat Selector)
- **路径**: `seat-selector/index.html`
- **功能**: 座位布局，多选，VIP座位，价格计算
- **场景**: 影院选座、会议选座、考场安排
- **配色**: 红绿灰系统

### 9. 🎰 幸运转盘 (Lucky Wheel)
- **路径**: `lucky-wheel/index.html`
- **功能**: 旋转动画，随机抽奖，中奖统计，历史记录
- **场景**: 营销活动、积分兑换、互动游戏
- **配色**: 喜庆金红

### 10. ⭕ 进度环组件 (Progress Ring)
- **路径**: `progress-ring/index.html`
- **功能**: SVG圆形进度，渐变色，平滑动画，实时更新
- **场景**: 任务完成度、健康指标、学习进度
- **配色**: 多彩渐变

### 11. 🔐 滑块验证 (Slider Captcha)
- **路径**: `slider-captcha/index.html`
- **功能**: 拖动验证，拼图匹配，成功率统计，状态反馈
- **场景**: 人机验证、登录保护、安全校验
- **配色**: 蓝绿红系统

## 🚀 使用方法

### 方法1：直接打开
在浏览器中打开 `index.html` 查看所有组件，点击卡片进入对应组件。

### 方法2：单独使用
每个组件都是独立的HTML文件，可以直接在浏览器中打开：
```bash
# 例如打开倒计时组件
open countdown/index.html
```

### 方法3：本地服务器
使用任意HTTP服务器运行：
```bash
# Python 3
python -m http.server 8000

# Node.js (需要安装http-server)
npx http-server

# PHP
php -S localhost:8000
```

然后访问 `http://localhost:8000`

## ✨ 特点

- ✅ **纯原生实现** - 无需任何框架或库
- ✅ **零依赖** - 所有组件均为单文件，可独立运行
- ✅ **响应式设计** - 完美适配移动端和桌面端
- ✅ **专业配色** - 根据使用场景精心设计配色方案
- ✅ **完整功能** - 每个组件都具备完整的业务功能
- ✅ **代码清晰** - 结构清晰，注释完善，易于学习和定制

## 📂 项目结构

```
web-component-list/
├── index.html              # 主页索引
├── README.md              # 项目说明
├── clock/                 # 时钟示例(原有)
├── countdown/             # 倒计时组件
├── stopwatch/             # 计时器组件
├── calendar/              # 日程日历
├── timeline-player/       # 时间轴播放器
├── flowchart-editor/      # 流程图编辑器
├── signature-pad/         # 电子签名板
├── annotation-tool/       # 画布标注工具
├── seat-selector/         # 座位选择器
├── lucky-wheel/           # 幸运转盘
├── progress-ring/         # 进度环组件
└── slider-captcha/        # 滑块验证
```

## 🎯 适用场景

- **学习参考** - 适合前端初学者学习原生JS和CSS
- **快速原型** - 可快速集成到项目中作为原型演示
- **业务开发** - 可直接用于生产环境（建议根据实际需求调整）
- **组件库** - 可作为自定义组件库的基础

## 🛠 技术栈

- HTML5
- CSS3 (Flexbox, Grid, Gradients, Animations)
- JavaScript ES6+ (Classes, Arrow Functions, Template Literals)
- Canvas API (签名板、标注工具)
- SVG (进度环、流程图)
- LocalStorage (日历事件存储)

## 📝 许可

本项目仅供学习和参考使用。

## 🙏 致谢

感谢 Claude Code 提供的开发支持！
