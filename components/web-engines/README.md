# 狐文按需前端引擎组件

这里保存狐文适配后的前端引擎 ZIP 与发行清单。应用通过公开 HTTPS 下载 ZIP，校验应用内固定的文件大小和 SHA-256 后安装到用户数据目录。安装后可离线使用，也可在“下载中心 → 组件下载 → 按需前端引擎组件”的更多菜单中导入 ZIP。

当前发行目录：[`20261207-v1`](20261207-v1/catalog.json)，对应 Git tag `web-engines-20261207-v1`。

| 组件 | 版本 | 文件 |
| --- | --- | --- |
| PDF 解析引擎 | 1.0.0 | [pdf-engine-1.0.0.zip](20261207-v1/pdf-engine-1.0.0.zip) |
| 画布自动布局引擎 | 1.0.0 | [elk-layout-1.0.0.zip](20261207-v1/elk-layout-1.0.0.zip) |
| Mermaid 图表渲染引擎 | 1.0.0 | [mermaid-engine-1.0.0.zip](20261207-v1/mermaid-engine-1.0.0.zip) |
| 3D 导演台与全景渲染引擎 | 1.0.1 | [director-3d-1.0.1.zip](20261207-v1/director-3d-1.0.1.zip) |

`catalog.json` 记录文件大小、展开大小、摘要、固定 tag 的下载地址与主项目基准提交。`SHA256SUMS.txt` 可用于手动核对。远端清单不能改变客户端的安装信任。ZIP 不含字体、用户数据库或私有配置，第三方许可保存在包内的 `THIRD-PARTY-NOTICES.txt`；PDF 包另保留 CMap 和 WASM 依赖许可。

组件由主项目的 `content-workbench/web/scripts/build-web-engines.mjs` 构建，随后由 `prepare-web-engine-release.mjs` 生成清单。20261207-v1 在基准提交上加入独立组件许可与打包修正，主项目改动应与这批组件配套保留。相同 tag 和目录中的已发布文件保持不变；更新时新建发行目录和 tag，再同步应用的内置清单。

此目录独立于提示词、模板、字体和素材的资源目录及离线包索引；不改变应用更新的 stable/latest。

## 发布分支和下载版本标签

组件下载地址固定到 Git tag。仅执行普通 `git push` 推送 `master` 不会上传本地 tag，接口会返回 `404 Commit Not Found`。必须同时推送组件提交和对应标签。

在狐文主项目根目录执行以下入口；它会先核对标签里的四个包与清单摘要，再原子推送当前分支和指定标签，并读取远端确认标签指向：

```powershell
node content-workbench/web/scripts/publish-web-engine-release.mjs wendao-ai-prompt-market web-engines-20261207-v1 --apply
```

去掉 `--apply` 只检查，不推送。已发布标签不移动、不强推；修订包时创建新目录和新标签。当前版本也可直接在本仓库执行 `git push --atomic origin master refs/tags/web-engines-20261207-v1`。
