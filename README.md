# christmas-tree · v17.6

一棵用**单个 HTML 文件**实现的粒子圣诞树。纯 Canvas 2D 手写三维投影，零外部依赖，打开即用。

## 在线预览

仓库已就绪，在 Settings → Pages 里把 Source 设为 `main` / `root` 后即可访问：

```
https://xuangguo110-alt.github.io/christmas-tree/
```

## 使用

直接双击 `index.html`（本地同名文件为 `christmas-tree-v17.6.html`）。

- 拖动：旋转视角
- 滚轮：缩放
- 双击：复位

手机端支持单指拖动，自动自转会在闲置后恢复。

## 实现要点

- **分层冷杉**：18 层树冠、每层 3–10 根枝条、枝梢下垂，约 1700 个针叶粒子组成树形
- **灯饰**：一条 132 颗灯的螺旋灯串 + 54 颗散灯 + 34 颗挂饰球，各自独立闪烁相位
- **投影**：`pz = 1 / (1 - z * 0.34)` 透视缩放，按 z 深度排序后由远及近绘制
- **性能**：颜色量化为离屏发光精灵并缓存，`globalCompositeOperation = 'lighter'` 叠加，单帧无逐粒新建渐变
- **氛围**：星空、飘雪、金色余烬、树顶星芒、地面暖光
- **适配**：devicePixelRatio 高清渲染、`prefers-reduced-motion` 时关闭自转、移动端安全区

## License

MIT
