# syncedpack-backup

MTR Let's Play 服务器 `SyncedPack` 资源包本地快照备份（MRPU 自动同步包），快照日期 2026-12-26。

## 说明

- 源包位于本机 `resourcepacks/SyncedPack`，共 19357 个文件，约 2.34 GB。
- 该包为 MRPU 模组的私有分块/封装格式（`masbin/` + `masmeta.bin`），不是可直接解压的标准资源包；此仓库仅作离线备份，不能作为 MRPU 在线下载源使用。
- 文件清单与 SHA256 校验值见 `manifest-source.json`。

## 还原方式

1. 下载 Release 附件中的分卷压缩包；
2. 合并分卷后解压到对应版本目录的 `resourcepacks/SyncedPack`；
3. 按 `manifest-source.json` 校验文件数与 SHA256。
