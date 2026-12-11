# christmas-tree-v17.6

一个用纯 HTML / CSS / JavaScript 构建的动态圣诞树页面，无需任何依赖，打开 `index.html` 即可运行。

## 效果

- 顶部发光金星，带缓慢脉动动画
- 四层树体，沿四条灯线布置的闪烁彩灯
- 十余个轻微摇摆的彩球装饰
- 星空背景、月亮、Canvas 实时飘雪
- 树下的礼物盒与雪堆
- 三个交互按钮：彩灯开关、飘雪开关、随机祝福语

## 运行

直接双击 `index.html`，或在本目录启动任意静态服务器：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 技术说明

- 单文件实现，零第三方依赖，无构建步骤
- 彩灯使用内联 SVG 绘制，彩球与树体使用 CSS 定位
- 飘雪使用 `<canvas>` + `requestAnimationFrame`
- 响应式布局，适配桌面与手机
- 支持 `prefers-reduced-motion`，系统开启「减少动态效果」时自动停止飘雪

## 许可

MIT