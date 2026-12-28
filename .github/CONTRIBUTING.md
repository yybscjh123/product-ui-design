# 参与 Product UI Design

可以用中文或英文提交反馈。先检索[现有问题](https://github.com/yybscjh123/product-ui-design/issues)，再用[问题表单](https://github.com/yybscjh123/product-ui-design/issues/new/choose)说明如何复现。建议附上网页、小程序或 App，系统版本、视口尺寸、示例目录与出现问题的轮次。有改进建议也可直接[写下使用场景](https://github.com/yybscjh123/product-ui-design/issues/new)。

使用公开示例。请勿上传真实订单、私有设计稿、个人照片、密钥或付费服务响应。

## 本地检查

在仓库根目录执行。Python 3 用于文档检查。脚本和测试需要 Node.js 22+。示例生成命令会重建本地的选稿页。

```sh
python3 .github/check_docs.py
node --test tests/*.test.mjs
node scripts/demos.mjs
node skills/product-ui-design/scripts/assets.mjs verify examples/produce/tomato.png
```

## 提交改动

从 `main` 新建分支，每次集中解决一个问题。用同一需求对比改动。交互修改请写明选稿是否保留、键盘是否可用、做过哪些真机检查。保持原型内的示例数据为虚构内容。

请在 Pull Request 中列出实际运行的命令、结果和尚未验证的环境。涉及使用方式时同步更新[项目说明](../README.md)，涉及第三方材料时保留署名和许可。
