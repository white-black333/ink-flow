# 流墨 · Ink Flow

> 移动流墨 · 轻点绽放 —— WebGL2 实时流体墨迹,零依赖单文件实现。

## 引用来源 / Attribution

**核心流体求解管线**(半拉格朗日平流、Jacobi 压力投影、涡量约束、高斯 splat 注入)改编自:

- [PavelDoGreat/WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) — MIT License

在其基础上重写并新增了:

- **交互层**:pointermove Δ 阈值过滤、同帧合并(一帧一枪)、七色循环取色、点击多色绽放
- **渲染层**:bloom(软阈值 + 可分离高斯)、暗角、抖动去色带、深色发光叠加 / 浅色纸面减色双模式、原始染料场与速度场可视化
- **浮力扩展项**:染料浓度作为温度 proxy,给速度场加向上浮力(烟雾/火焰配方的基础)
- **参数实验室**:状态对象直连引擎,拖动滑块即时生效,五层架构逐层可调

另受 [elysiver.h-e.top](https://elysiver.h-e.top/)「移动流墨」主页的启发(其 `fluid.js` 注明改编自 drleaves.icu 的同谱系实现)。

数值方法本身源自 Jos Stam, *Stable Fluids*, SIGGRAPH 1999。

## 仓库内容

| 文件 | 说明 |
|---|---|
| `ink-flow.html` | 极简演示:移动出墨 / 点击绽放 / 深浅模式,附带 pointermove 流水线遥测面板 |
| `ink-lab.html` | 流墨实验室:五层架构全参数实时可调 + 流墨/烟雾/火焰三种跨层预设 + 渲染健康探针 |

浏览器直接打开即可运行,无需构建、无需依赖。

## 架构:五层

```
┌─ 5. 宿主装饰层   CSS 图层、mix-blend-mode、排版
├─ 4. 渲染显色层   bloom、光照、深色叠加/浅色减色、暗角
├─ 3. 交互层       pointermove/pointerdown → 坐标、Δ、取色
├─ 2. 注入层 API   splat(x,y,速度,颜色) —— 唯一的进墨入口
└─ 1. 数值求解层   平流、压力投影、涡量约束(纯物理)
```

引擎(`InkFlow` 类)内含 1+2+4 层,页面交互脚本为第 3 层,CSS/DOM 为第 5 层。

**「烟雾 / 墨 / 火焰」不是独立的层,而是跨层配方**:同一个求解器,换注入方式、耗散参数与渲染配方,即得到不同的"效果方向"。`ink-lab.html` 的三个预设就是这套理论的现场演示。

## 使用

- 移动鼠标出墨,点击绽放
- 快捷键:`D` 深浅模式 / `P` 暂停 / `C` 清空
- 实验室:右侧面板按层级调参(悬停查看每个参数的说明);「烟雾」「火焰」预设会自动开启底部发射器

## 技术栈

- **WebGL2 + GLSL ES 3.00**:12 个着色器程序(splat / advect / divergence / curl / vorticity / buoy / pressure / gradient / scale / prefilter / blur / display)
- **EXT_color_buffer_float + RGBA16F** 半精度浮点 FBO,ping-pong 双缓冲
- **Stable Fluids** 数值求解(Jos Stam, 1999)
- **Pointer Events + requestAnimationFrame** 高频输入合并
- **bloom 后处理**:软阈值预过滤 + 4 轮可分离高斯
- 纯原生 JavaScript ES class,零依赖、零构建

## 许可

MIT License,见 [LICENSE](LICENSE)。包含原项目 [WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) 的 MIT 许可与版权声明。
