# 发布到 GitHub 步骤

1. 新建仓库 `xiaojing-skip`（Public，无需初始化文件）
2. 上传本目录所有文件（README.md / LICENSE / notice.json / RELEASE_NOTES.md）
3. 新建 Release：tag `v13.1`，标题「小鲸跳过 v13.1」，上传 APK，粘贴 RELEASE_NOTES.md 内容
4. 拿到 raw 地址：
   `https://raw.githubusercontent.com/<你的用户名>/xiaojing-skip/main/notice.json`
5. 把这个地址填进 App → 高级 → 「更新公告地址」→ 保存
   （或者告诉小鲸，本鲸鱼硬编码进下一版，所有用户自动生效）
6. 以后想发公告：只改仓库里的 notice.json，App 打开即读，无需重新打包

## notice.json 格式
```json
{"version":"13.2","title":"更新公告","notes":"更新内容...","url":"APK下载地址"}
```
- version 填新版本号；url 填 Release 下载页或网盘直链
- 用户点「立即下载更新」会跳到该链接
