# offline-eir1
# EI(R1) 检验报告填报工具

电气装置 EI(R1) 检验报告（LEW 报告 · 公寓及多租户建筑）的手机网页工具。现场逐项填写结果与备注、拍照，保存草稿，并一键生成 PDF 报告。首次联网打开后可断网使用。

## 功能

- 逐项检查：按原版 EI(R1) 报告第 1–6 节列出全部检查项，每项可选 ✓ Acceptable / ✗ Unacceptable / NA，并填写备注
- 现场照片：每个检查项可添加多张照片（📷 直接拍照，或 🖼 从相册多选），照片自动裁成正方形并压缩，可单独删除
- 草稿保存：数据存在手机本地（IndexedDB），关闭页面或断网都不会丢失，下次打开自动恢复
- 生成 PDF：A4 报告，含安装信息、各节检查表、照片附录（每行 3 张）、LEW 声明及见证签名栏
- 离线使用：通过 Service Worker 缓存页面和 PDF 组件，适合地下室等无信号场所

## 文件说明

| 文件 | 说明 |
|---|---|
| `index.html` | 首页，显示离线功能是否就绪，进入填写工具 |
| `report.html` | 报告填写工具（主程序） |
| `sw.js` | 离线缓存脚本 |
| `README.md` | 本说明文件 |

三个网页文件必须放在同一目录下。

## 部署（GitHub Pages）

1. 新建 GitHub 仓库，把 `index.html`、`report.html`、`sw.js` 上传到根目录
2. 进入仓库 **Settings → Pages**，Source 选择 `main` 分支、`/ (root)`，保存
3. 稍等片刻后，用 `https://<用户名>.github.io/<仓库名>/` 访问

> 离线功能只在 **https** 网址下有效，直接双击打开本地文件无法离线使用。

## 使用方法

1. 在有网络时用手机浏览器（Chrome / Safari）打开首页
2. 等首页显示「✔ 已可离线使用」，建议「添加到主屏幕」
3. 进入工具，填写安装信息和 LEW 资料
4. 逐项选择结果、填写备注、添加照片
5. 随时点「保存草稿」
6. 完成后点「生成PDF」，文件保存在手机的下载目录，文件名为 `EI_R1_INSPECTION_REPORT.pdf`
7. 开始新的报告前，点「清空草稿」（不可恢复）

## 注意事项

- **PDF 只支持英文**：PDF 使用内置英文字体，备注、名称、地址请用英文填写，中文会显示为乱码
- **草稿只保存一份**：草稿保存在当前手机的当前浏览器里，换手机、换浏览器或清除浏览器数据后不会保留。生成 PDF 后再清空草稿
- **照片较多时**：草稿和 PDF 体积会变大，生成 PDF 可能需要几秒钟
- **签名栏**：PDF 中的签名、见证人姓名和职位为空白横线，打印后手写签署

## 更新版本

修改 `index.html` 或 `report.html` 后，必须同时修改 `sw.js` 第一行的版本号再上传：

```js
const CACHE = 'ei-r1-v2';   // 每次更新 +1，如 ei-r1-v3
```

否则手机会继续使用旧的缓存版本。上传后在联网状态下打开一次首页，手机即会更新。

## 修改检查项

检查项列表在 `report.html` 中的 `SECTIONS` 数组，格式为 `["编号","描述"]`：

```js
{title:"1 SITE CONDITIONS", items:[
  ["1.1","Soil Subsidence"],["1.2","Drainage"],["1.3","Access"]
]},
```

注意：修改已有项目的编号会导致旧草稿中该项的数据无法恢复。

## 技术说明

- 纯静态网页，无需服务器或数据库
- PDF 生成：[jsPDF](https://github.com/parallax/jsPDF) 2.5.1 + [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) 3.8.2（CDN 加载，首次打开后缓存）
- 本地存储：IndexedDB（数据库 `eiR1DraftDB`）
- 离线缓存：Service Worker（缓存优先）

## 版本记录

- **v2**：每个检查项支持多张照片，拍照与相册分开，可单张删除
- **v1**：首页与填写工具合并，加入离线缓存，修复 PDF 中文表头及 ✓ ✗ 乱码、长备注与照片重叠、清空草稿失败等问题

# EI(R1) Report

48/48 done · ✓ restored

## PARTICULARS OF INSTALLATION

Name of Installation Address of Installation

Installation License No

Date of Inspection (DD/MM/YYYY)

## LEW (saved on this device for every report)

Name of LEW

License No

Signature (draw with finger / mouse)

Drawn once, reused in all PDFs.

1 SITE CONDITIONS 3/3

**1.1** Soil Subsidence

**1.2** Drainage

**1.3** Access

2 ENVIRONMENT CONDITIONS 6/6

**2.1** Switchroom locking facilities

**2.2** Switchroom roof

**2.3** Switchroom basement

**2.4** Lighting

**2.5** Ventilation

**2.6** Not use as storage

3 SWITCHROOM REQUIREMENTS 8/8

**3.1** Rubber mat

**3.2.1** Single-line diagram

**3.2.2** LEW's contact numbers

**3.3** Instruction for treatment of electric shock

**3.4** Installation license

**3.5** Log Book (for HT Installation)

**3.6** Danger signs and operating voltage of switchboard displayed

**3.7** Fire extinguisher

4 SWITCHBOARD REQUIREMENTS 19/19

**4.1.1** Earth bar

**4.1.2** Earth value

**4.1.3** Test date

**4.2.1** Earth electrode inspection chamber

**4.2.2** Warning notice

**4.3** Equipotential bonding

**4.4** Earthing of metallic trunkings and conduits

**4.5** Protection against direct contact

**4.6.1** Incoming & outgoing indicator lights, voltmeter & ammeter

**4.6.2** Neutral links

**4.6.3** Busbar and circuit breakers sizes

**4.6.4** Relay settings

**4.6.5** Under-voltage tripping device

**4.6.6** DC supply and battery source (for HT Installation)

**4.6.7** Supports for wiring & cables

**4.6.8** Labelling of circuits

**4.7.1** Temperature rise

**4.7.2** Ionisation & corona discharge (for HT Installation)

**4.7.3** Corrosion

5 OPERATIONAL REQUIREMENTS 7/7

**5.1** Incoming load

**5.2** Load balancing

**5.3** Overloading

**5.4** Relay settings

**5.5** Circuit connections at sub-distribution boards

**5.6.1** Suitability of MCBs & RCDs

**5.6.2** Tripping currents of RCDs

6 OTHER FEATURES 5/5

**6.1** Outdoor fittings

**6.2** 30mA RCCBs in high risk areas

**6.3** Standby Genset / ATS

**6.4** Additional photo & remarks

**6.5** Approved Load
