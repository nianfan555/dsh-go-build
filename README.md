# dsh-go-root · Root 适配版（非官方构建）

这是 [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 的一个**实验性分支构建**，加了真 chroot 启动后端和可选的 Root 支持。
上游不接受外部 PR，所以代码与安装包放在这里，供自己用或参考。

## 装哪个

| 项 | 值 |
|---|---|
| 最新 APK | [apk-48985207173](https://github.com/nianfan555/dsh-go-root/releases/tag/apk-48985207173) |
| 文件名 | `dsh-go-arm64.apk` |
| 大小 | 218 MB |
| ABI | arm64-v8a |
| sha256 | `b877d20bdfe10bea815349f4145f29b52219194b4dd8a294d7eaea9887bc1cfc` |

测试构建：无签名密钥、无 update.json，覆盖安装上游版本前请先备份数据。

## 改了什么

1. **chroot 启动后端**（与 proot / direct / tawcroot 并列的第四种，默认关闭）
   - `su -c` 里 `chroot(1)` 进 rootfs，随后 `setpriv` 降回 App 自己的 uid/gid，capability 清零
   - PRoot 的 `-b` 变成真实 mount，`--link2symlink` 的假硬链接先迁移成真实文件
   - 实测启动与文件操作比 PRoot 快 7~8 倍，无 ptrace 开销；失败自动退回 PRoot

2. **可选 Root 支持**（默认全部关闭）
   - 首次引导里有单独一页说明与开关，可整页跳过；设置 › 诊断 › 开发者选项 里也有入口
   - 总开关 + 三个子开关：容器内以 root 运行、开机自动启动引擎、守护服务自动拉起引擎
   - 关闭时一行 `su` 都不调用；手动停止引擎不会被守护服务拉起；连续失败三次停手
   - 每次 `su` 调用记一行时间与退出码到 `files/root-support.log`，页面上可见

3. **修掉一个真 bug**：rootfs 在 `/data`（`nodev`）上，自造的 `/dev/null` 等节点打不开，容器里一切
   `>/dev/null` 报 `EACCES`，Node 的 `spawn(..., stdio: 'ignore')` 随之失败。
   解法是 `mount -o bind /dev <rootfs>/dev`（PRoot `-b /dev` 的等价物）；`mount --bind` 在 toybox 上
   会把文件目标当 loop 设备，必须用 `-o bind`。

## 源码

- 分支：[`nianfan555/dsh-Go:feat/chroot-launch`](https://github.com/nianfan555/dsh-Go/tree/feat/chroot-launch)
- 上游需求 issue：[#3578](https://github.com/ccch1mneyyy/dsh-Go/issues/3578)

## 验证状态

已通过：`flutter analyze` 0 错误、Kotlin 单测全绿、APK 构建通过。
真机确认：`launch method: chroot`、`uid 10353`、`TracerPid: 0`、容器内 `/dev` 绑定宿主目录后可读写、
Root 支持默认关闭、打开后守护服务与通知正常运行。

未验证：手动停止引擎时守护服务是否保持停止、开机自启的实际拉起。
