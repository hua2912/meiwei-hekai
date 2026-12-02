# 美味河开 · 河南开放大学食堂点餐小程序

> 🚧 **开发中（Work in Progress）**
>
> 本项目仍在持续迭代，功能和界面会不断调整，当前代码仅供学习与交流，尚未达到生产可用状态。

「美味河开」是面向河南开放大学师生的食堂线上点餐小程序。学生进入小程序后选择食堂与窗口，浏览档口菜品，支持堂食 / 打包下单，并可查看历史账单与个人资料。后续将配套商家后台，用于管理窗口、菜品和订单。

## 项目组成

| 目录 | 内容 | 技术栈 |
| --- | --- | --- |
| `/`（根目录） | 高保真交互原型，用于演示页面与交互流程 | React 18 · TypeScript · Vite · Tailwind CSS · Motion |
| [`uni-app/`](uni-app/) | 小程序实现，可运行于微信小程序 / H5 / App | uni-app · Vue 3 · Vuex · vk-uview-ui |

> 根目录保持为 React 原型，是因为仓库的 GitHub Pages 直接以根目录发布；小程序代码放在 `uni-app/` 子目录中。

## 相关仓库

- [canteen-user-app](https://github.com/hua2912/canteen-user-app)：用户端（uni-app），开发中
- [canteen-admin](https://github.com/hua2912/canteen-admin)：后台面板（uni-admin，已实现窗口管理），开发中

## 已实现

- 食堂切换：北1楼 / 北2楼 / 南1楼 / 南2楼
- 堂食 / 打包模式切换，打包费提示
- 菜品搜索、分类筛选（主食 / 面食 / 点心）
- 菜品列表、购物车增减、结算页、订单备注
- 历史账单、消费统计、订单状态筛选
- 个人中心：余额、优惠券、积分、个人资料

## 开发中 / 计划

- [ ] 接入真实后端（uniCloud 云函数 + 数据库）
- [ ] 微信登录与用户体系（uni-id）
- [ ] 微信支付与订单状态流转
- [ ] 商家后台：窗口、菜品、订单管理
- [ ] 扫码定位窗口（小程序码 `scene` 参数）
- [ ] 替换示例图片，接入自有图床

## 运行方式

### React 原型

```bash
npm install
npm run dev
```

### uni-app 小程序

1. 使用 HBuilderX 导入 `uni-app/` 目录
2. 在 `uni-app/manifest.json` 中填写自己的微信小程序 `appid`
3. 运行 → 运行到小程序模拟器 → 微信开发者工具
4. 如需云端能力，在 HBuilderX 中关联自己的 uniCloud 服务空间，并按 `uni_modules/uni-config-center/.../uni-id/config.json` 中的占位项填写配置

## 当前限制

- 菜品、订单等数据均为本地 mock，暂未请求真实接口
- 支付按钮为占位，未接入微信支付
- 登录仅做流程演示，未接入完整用户体系
- 示例菜品图片来自 Unsplash，仅作演示用途
- 小程序 `appid` 和云端配置需自行填写

## 第三方资源

- UI 原型由 Figma Make 导出
- uni-app 版使用 [uni-id-pages](https://ext.dcloud.net.cn/plugin?id=8577)、[vk-uview-ui](https://ext.dcloud.net.cn/plugin?id=3215) 等开源插件
- 其他素材与归属见 [ATTRIBUTIONS.md](ATTRIBUTIONS.md)

---

如果这个项目对你有帮助，欢迎 Star 或提 Issue 交流。
