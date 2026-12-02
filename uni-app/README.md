# 美味河开 · uni-app 版

这是「美味河开」（河南开放大学食堂点餐小程序）的小程序实现，使用 HBuilderX 打开本目录即可运行。

## 页面

- `pages/index/index`：首页，食堂切换、堂食/打包、搜索、分类、菜品列表与购物车
- `pages/order/order`：历史账单与消费统计
- `pages/profile/profile`：个人中心
- `uni_modules/uni-id-pages`：登录、注册、绑定手机号等用户页面（模板能力）

## 运行

1. 用 HBuilderX 导入本目录
2. 在 `manifest.json` 中填写自己的微信小程序 `appid`
3. 运行到微信开发者工具，或运行到浏览器预览 H5
4. 如需登录、云数据库等能力，关联自己的 uniCloud 服务空间，并填写 `uni_modules/uni-config-center/uniCloud/cloudfunctions/common/uni-config-center/uni-id/config.json` 中的占位配置

## 说明

- 当前数据为本地 mock，尚未接入真实后端
- 支付流程为占位
- 项目仍在开发中，详细说明见仓库根目录 [README](../README.md)
