# Z-AI_zmzaxg — Agnes 网关更新源

本仓库通过 GitHub Releases 发布 Agnes Node 网关版本，不再使用 version.json 清单：

- 每个 Release 的标签（如 `v2.6.32`）即版本号，Release 发布说明即更新描述；
- Release 附件包含：
  - `agnes-gateway-vX.Y.Z-update.zip`（增量更新包）
  - `agnes-gateway-vX.Y.Z-deploy.zip`（完整部署包）
  - `agnes-gateway-vX.Y.Z-deploy.tar.gz`（Linux 完整部署包）
- 网关「系统管理 → 软件更新」中把更新源设为 `https://github.com/zmzaxg/Z-AI_zmzaxg`（类型选 GitHub Releases 或自动识别）即可直接读取发布版本并一键更新；主更新源失败时也会自动回退到本仓库 Releases。
