# 半亩词田 · Android 测试版

家庭自用的英语单词打卡 App：人教小学到高中 4694 词，全部本地发音，离线可用，学习数据只存本机。

- 安装页：<https://elliotsu1107.github.io/banmu/>
- 最新下载：<https://github.com/elliotsu1107/banmu-releases/releases/latest>
- 当前版本：`v0.19.3`
- 系统要求：Android 8.0+，约 75MB

## 安装

1. 手机浏览器打开安装页，下载 APK。
2. 允许浏览器安装未知来源应用。
3. 安装后打开「半亩词田」，创建学习档案。

升级直接覆盖安装，学习数据保留；卸载会删除本机数据，请先在家长设置里备份。

## 校验

每个安装包附带同名 `.sha256` 文件。Windows PowerShell：

```powershell
Get-FileHash .\banmu-v0.19.3-android.apk -Algorithm SHA256
```

## 边界

- 源码与内部文档不公开，本仓库只放安装包与发布说明。
- 安装包作为 Release 附件，不提交进 Git。
- 不上传学习数据，无账号、无广告、无统计。
- 词表仅限个人学习使用。

## 版本

见 [CHANGELOG.md](CHANGELOG.md)。
