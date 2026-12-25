<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/Junyi13419/tianji55555@main/assets/cover.webp" alt="观天象 · 见自身｜紫微斗数 + 六爻 单文件纯前端排盘站" width="100%">
</p>

<h1 align="center">观天象 · 见自身</h1>

<p align="center"><b>紫微斗数 + 六爻 的纯前端排盘站，一个 HTML 文件跑完整个应用。</b></p>

<p align="center">
  <a href="https://junyi13419.github.io/tianji55555/"><img alt="在线演示" src="https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E6%BC%94%E7%A4%BA-GitHub%20Pages-c8a760?style=flat-square"></a>
  <img alt="单文件" src="https://img.shields.io/badge/%E5%8D%95%E6%96%87%E4%BB%B6-index.html-c8a760?style=flat-square">
  <img alt="零后端" src="https://img.shields.io/badge/%E9%9B%B6%E5%90%8E%E7%AB%AF-%E9%9B%B6%20API%20Key-c8a760?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-c8a760?style=flat-square">
</p>

<p align="center">零后端、零数据库、零 API Key、零 AI 调用。打开 <code>index.html</code> 就能用，断网也能用。</p>

<p align="center">
  <a href="https://junyi13419.github.io/tianji55555/">🖥 在线演示</a> ·
  <a href="https://tianji55555.cc.cd/">🏠 作者站点</a> ·
  <a href="#联系我--赞赏">💬 加微信</a> ·
  <a href="#联系我--赞赏">☕ 赞赏支持</a>
</p>

---

## 它是什么

一个把传统命理排盘做成「现代网页产品」的尝试：不做表单堆砌，而是把十二宫铺满一屏，点宫看详解，盘面自己会说话。

全部算法用原生 JavaScript 手写，没有引入任何命理库，也没有调用大模型——排盘和断语都是确定性规则推演出来的。

## 功能

### 紫微斗数

- 本命十二宫排盘，安星依《紫微斗数全书》
- 五行局、紫微星系、天府星系、辅弼魁钺、四化（禄权科忌）
- 大限 / 流年 / 流月 / 流日 / 流时，多层叠加
- 三方四正、命主身主、命宫空宫借对宫
- 真太阳时校正、省市经纬度选择、分享链接带生辰（`#zw?y=&m=&d=&h=&lon=&g=&p=&c=`）
- 盘面交互：点宫位看详解、左右切宫 / 方向键切宫、合盘、法盘存图
- A4 解盘报告：网页打印、一键导出 PNG 长图、页脚专属二维码

### 六爻问事

- 三枚铜钱摇卦（背为阳），六次成卦，老阳老阴自动识别动爻
- 京房八宫纳甲装卦：卦宫、卦宫五行、世应、六亲、六神、动爻变爻、变出六亲
- 日辰干支、旬空、月建，全部自动推算
- 按所问之事取用神（财运/事业/感情/健康/寻物/考试/其他）
- 白话断语：卦体合冲、世应生克、动爻、用神旺衰空亡、应期、结论一条条说人话
- 一键复制全文，可直接发给人

### 其它

- 移动端优先，微信内长按保存图片
- PWA：Service Worker 离线可用，可添加到桌面
- 暗色玻璃质感视觉，Canvas 绘制星轨与太极背景
- 隐私：所有生成内容只留在本机浏览器，不上传任何服务器

## 快速开始

```bash
git clone https://github.com/Junyi13419/tianji55555.git
cd tianji55555
```

直接双击 `index.html`，或者起个静态服务器：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

部署到任何静态托管（GitHub Pages / Vercel / Netlify / 对象存储）都可以，无需构建步骤。

## 目录

```
index.html                 整个应用（HTML + CSS + JS 一体）
assets/
  ├─ cover.webp            README 顶部封面 1280×613（47KB）
  ├─ cover.png             封面原图备份
  ├─ social-preview.png    GitHub 社交预览图 1280×640
  ├─ wechat.png            微信二维码
  ├─ reward.jpg            赞赏码
  ├─ master.png            形象图
  ├─ html2canvas.min.js    报告导出 PNG 用
  └─ icon-*.png / favicon.ico
```

## 技术说明

- **紫微排盘**：以公历生辰换农历与四柱，按五行局定紫微星位置，再依次安十四主星与诸辅星；大限按阴阳男女顺逆起。
- **六爻纳甲**：八宫卦序推 64 卦归属与世应位置（本宫、一世至五世、游魂、归魂）；纳甲用京房干支体系；六亲由卦宫五行与爻支五行的生克关系确定；空亡按日干支所在旬推算。
- **无依赖**：除 `html2canvas`（仅导出报告图片时按需加载）外不引用任何第三方库。

## 免责声明

本项目用于传统文化研究与前端技术演示。命理推演不具科学依据，所有断语仅供参考，不构成任何医疗、投资、法律或人生决策依据。

## 联系我 · 赞赏

<table>
<tr>
<td align="center" width="50%">
  <img src="https://cdn.jsdelivr.net/gh/Junyi13419/tianji55555@main/assets/wechat.png" width="190" alt="微信二维码"><br>
  <b>微信扫码加我</b><br>
  <sub>排盘疑问 · 一对一解盘 · 源码交流</sub>
</td>
<td align="center" width="50%">
  <img src="https://cdn.jsdelivr.net/gh/Junyi13419/tianji55555@main/assets/reward.jpg" width="190" alt="赞赏码"><br>
  <b>赞赏支持</b><br>
  <sub>觉得有用，请我喝杯茶</sub>
</td>
</tr>
</table>

**神机 SHENJI**（玄机先生）

- 🏠 站点：<https://tianji55555.cc.cd/>
- 💬 微信：扫上面二维码添加
- GitHub：[@Junyi13419](https://github.com/Junyi13419)
- X：[@SHENJI134](https://x.com/SHENJI134)
- YouTube：[@神机SHENJI](https://www.youtube.com/@SHENJI134)
- Email：chengjunyi1220@gmail.com

> 排盘、解盘、定制开发都可以直接找我。微信只用于沟通，不会给你发广告。

## License

[MIT](LICENSE)
