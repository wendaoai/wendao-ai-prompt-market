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

引擎代码和目标版本由主项目维护，跟随应用统一发布。主项目的 `web/engines/versions.json` 记录目标版本；`cwbuild --distribution-zip/--distribution-dmg`（包括 `build-package.sh build/release`）会在编译应用前调用 `release-web-engines.mjs prepare`，构建并比较组件，更新应用内的固定清单。

内容和版本不变时复用已有 ZIP/tag；内容变化必须递增对应引擎版本。后续变化包写入 `components/web-engines/app-<应用版本>/`，本地提交并创建 `web-engines-app-<应用版本>` 标签。该目录只保存发生变化的组件，无需重复四个包。初始 `20261207-v1` 保留不动，相同 tag 和目录中的已发布文件不覆盖。

应用包构建后会生成主项目本地 `release/web-engines/apps/<应用版本>.json`，固定该包的组件版本和应用包摘要。正式上传/发布应用时，统一流程先按该记录推送组件分支及标签，并读取远端清单核对版本、大小和摘要。组件失败时先停止应用发布，可沿用原包和记录重试。跨机器交付发布包时也要携带该记录。完整维护说明见主项目 `content-workbench/docs/development/web-engine-release.md`。

用户升级应用后，已有组件版本不匹配时会提示更新，由用户按需下载安装；不会从本仓库的动态清单独立自动升级引擎。旧文件在更新失败后保留，本地 ZIP 导入仍可使用。

此目录独立于提示词、模板、字体和素材的资源目录及离线包索引；不改变应用更新的 stable/latest。

## 发布分支和下载版本标签

组件下载地址固定到 Git tag。仅执行普通 `git push` 推送 `master` 不会上传本地 tag，接口会返回 `404 Commit Not Found`。必须同时推送组件提交和对应标签。

正式应用发布已自动处理标签推送。以下低层入口仅用于核对或补推历史组件标签，会先核对标签清单中各个包的摘要，再原子推送当前分支和指定标签，并读取远端确认标签指向。在狐文主项目根目录执行：

```powershell
node content-workbench/web/scripts/publish-web-engine-release.mjs wendao-ai-prompt-market web-engines-20261207-v1 --apply
```

去掉 `--apply` 只检查，不推送。已发布标签不移动、不强推；修订包时创建新目录和新标签。当前版本也可直接在本仓库执行 `git push --atomic origin master refs/tags/web-engines-20261207-v1`。
