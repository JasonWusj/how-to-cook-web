# 烟火食谱 · HowToCook

一个纯原生 HTML、CSS、JavaScript 实现的中文家常菜谱网页。

## 功能

- 42 道量化菜谱，覆盖荤菜、素菜、水产、主食、早餐、汤与粥、半成品、甜品饮品和酱料
- 菜名、分类、食材搜索与难度筛选
- 随机抽菜、收藏、菜谱详情与人数换算
- 操作步骤快捷计时、厨房倒计时和专注烹饪模式
- 买菜清单、自定义菜谱
- 使用浏览器 localStorage 保存收藏、自定义菜谱和买菜清单

## 本地运行

直接用浏览器打开 `index.html` 即可，无需安装依赖或启动后端。

## GitHub Pages 部署

仓库 Settings → Pages → Build and deployment：

- Source: Deploy from a branch
- Branch: main
- Folder: /(root)

保存后可通过 https://jasonwusj.github.io/how-to-cook-web/ 访问。

## 数据说明

收藏、自定义菜谱和买菜清单保存在当前浏览器的 localStorage 中，不会自动跨设备同步。
