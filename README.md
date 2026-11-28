# christmas-tree-v17.6

一棵会呼吸的圣诞树：针叶点阵、暖色彩灯、旋转星光与飘雪，单文件 HTML，无任何依赖，可直接托管在 GitHub Pages。

## 预览

双击 `index.html` 用浏览器打开即可，不需要构建、不需要联网。

## 部署到 GitHub Pages（约 2 分钟）

1. 新建仓库 `christmas-tree-v17.6`（Public）。
2. 把 `index.html` 上传到仓库根目录（Add file → Upload files → Commit）。
3. 打开 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 **main / (root)**，Save。
4. 等 1 分钟左右，访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`。

## 可玩的东西

- **轻点/点击画面**：迸出金色火星，树上的彩灯会跟着轻轻一跳。
- **移动鼠标或手指**：整棵树做轻微视差倾斜。
- **♪ 音乐**：WebAudio 现场合成《铃儿响叮当》，不加载任何音频文件，点一下才出声（浏览器静音策略）。
- **❄ 落雪 / ✦ 灯闪 / ⛶ 全屏**：开关雪花、开关灯光呼吸、进入全屏。

## 定制

- 网址参数：`?to=名字` 会把副标题换成 `to 名字`；`?msg=任意短句` 直接替换副标题（最多 26 字）。
- 配色：脚本里的 `palette` 数组是彩灯颜色。
- 节奏：`BPM` 常量控制音乐速度；`turns` 控制金色光带圈数。
- 尺寸：树高、底宽在 `buildTree()` 开头计算，会自动适配窗口。

## 兼容性

Chrome / Safari / Edge 现代版本；手机端自适应竖屏。开启「减少动态效果」的系统偏好时会自动降低粒子密度与视差。

---

v17.6 · 2026
