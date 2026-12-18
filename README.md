# openwrt-ota

用于 KangWrt 的 LuCI 在线固件升级插件，从 `1823774778/KangWrt` 的 GitHub Release 列表挑选适配本机的最新正式版固件。

## 安装

安装包：`luci-app-ykingwrt-ota-1.3.0-r1.apk`（OpenWrt APK v3，noarch）。将安装包上传到路由器 `/tmp`，通过 SSH 执行：

```sh
apk add --allow-untrusted /tmp/luci-app-ykingwrt-ota-1.3.0-r1.apk
```

随后退出并重新登录 LuCI，在 **系统 → 在线更新** 中使用。依赖由 APK 自动处理：`luci-base`、`rpcd-mod-file`、`curl`、`ca-bundle`、`jshn`。设备须能通过 HTTPS 访问 GitHub API 和 Release 下载地址。

如果安装后没有出现菜单，可执行：

```sh
rm -f /tmp/luci-indexcache* /tmp/luci-modulecache/*
/etc/init.d/rpcd restart
```

然后刷新并重新登录。安装包没有签名，因此安装该本地文件需要 `--allow-untrusted`；无需修改全局 APK 信任设置。

## 适配范围

- 京东云雅典娜 RE-CS-02：`jdcloud,re-cs-02`。
- 京东云亚瑟 RE-SS-01：`jdcloud,re-ss-01`。
- 平台：`qualcommax/ipq60xx`，使用现代 JavaScript LuCI 和 APK 的 KangWrt。
- 基准：`1823774778/KangWrt` 的 Qualcomm 构建（`KangWrt-Qualcomm-*` Release），APK 工具版本 3.0.5。

本安装包没有原生二进制，不依赖这两款设备之间的 CPU 差别；未适配旧版 Lua LuCI、opkg/IPK 系统、x86 和 Rockchip 固件。

## 更新流程

1. **进入页面自动检查**：读取 `/repos/1823774778/KangWrt/releases?per_page=10` 的发布列表（KangWrt 按平台分开发布，`/releases/latest` 只对应 IPQ807X，不能用于 ipq60xx）；已有后台任务时跟随进度。
2. **选型**：按从新到旧遍历第一页 10 个 Release，跳过 draft 和 prerelease，只选择“恰好一个”匹配本机 profile 的 `*qualcommax-ipq60xx-<profile>-squashfs-sysupgrade*.bin`，不使用 `factory.bin`；同一 Release 匹配到多个或整个列表没有匹配时停止。
3. **比较构建日期时间**：依次尝试系统 `release.description`、`/etc/openwrt_release`、LuCI 版本、系统概览页面中固件自带的构建标签，以及 `/etc/*build-time` 等构建时间文件；与 Release 标签中的北京时间精确比较到秒。Release 时间戳是发布时刻，固件内标签是编译前时刻，两者相差整段编译时长，因此：本机时间不早于发布时刻 → 当前为最新；本机构建晚于列表中更早的匹配 Release → 当前为最新；发布与本机的差值不超过 24 小时 → 暂不提示；其余才提示新版本。所有来源都缺少完整构建时间时提示“无法判断版本”，不使用源码 revision、系统当前时间或发布时间代替。
4. **下载并校验**：后台下载到 `/tmp/ykingwrt-ota`，核对文件大小、GitHub API 返回的附件 `digest`（缺失时回退到同一 Release 的 `sha256sums`）和系统设备兼容性。已有相同大小、SHA256 的完整缓存时直接重新校验复用，不再下载；并发请求也不会发起第二次下载。
5. **安装更新**：二次确认并选择是否保留配置；刷写前重新核对版本和 SHA256，再运行原生 `sysupgrade --test`，通过后调用 `sysupgrade`。不提供强制刷写选项。
6. **重连**：等待设备重启；不保留配置时默认尝试 `192.168.10.1` 和 `kangwrt.lan`。

页面直接采用 LuCI 原生布局：`cbi-map` 标题与描述、`cbi-section` 分区、`cbi-value` 标签/值行和原生 `cbi-progressbar` 进度条，卡片外观、间距、边框和标题样式全部由固件当前主题决定；按钮使用原生 `.btn`、`.cbi-button-*`。仅状态徽标使用主题中立的半透明配色，强调色优先读取主题提供的通用变量（Bootstrap 的 `--primary-color-*`、Argon 的 `--primary`、Vantage 的 `--v-accent-fill` 等），缺少时回退到中性默认色。浅色、深色及不同配色主题都可直接跟随，无需针对单一主题适配。

页面操作区只有两个按钮：“清理缓存”固定显示；动态按钮按状态显示灰色“暂无更新”、“下载版本”或“安装更新”。下载完成后切换到其他页面不会清理固件，再次进入会重新检查并显示“已下载完成，可更新”；未完成校验的文件不会直接允许安装。在线检查失败但存在已验证的新固件缓存时，会说明检查失败并允许复用缓存。缓存保存在内存 `/tmp`，只有主动清理、重新下载其他版本或路由器重启时才会失效。

**保留配置不等于保留插件。** 新固件如果没有预装本插件，升级后需要重新安装本 APK；其他自行安装的软件包同理。升级前请在 LuCI 的“备份/升级”页备份重要配置。

后端会串行执行更新任务，浏览器关闭后下载可继续。异常中断留下任务锁时，重启路由器会清除内存中的临时状态，再重新检查更新。出现错误时可查看 `/tmp/ykingwrt-ota/worker.log`、`curl-error.log`、`validation.log` 和 `upgrade.log`。

## 下载代理（可选）

默认使用 `https://ghfast.top/` 作为下载代理前缀：固件和校验文件会直接通过 `https://ghfast.top/https://github.com/...` 下载，GitHub API 检查仍直连。把前缀留空即改为固件直连下载。

可在页面“更新源 → 下载代理前缀”修改，也可以用 UCI：

```sh
uci set ykingwrt-ota.main.proxy_prefix='https://ghfast.top/'
uci commit ykingwrt-ota
```

代理属于第三方，会终止 TLS，可能查看或改写下载内容；SHA256 仍会校验，但摘要同样经过该代理。请只使用可信代理，或留空改为直连。

## 源码和构建

GitHub Actions 的 **Build APK** 工作流仅手动运行，提交文件、推送代码和更新 PR 均不会自动构建。需要构建时，进入 Actions → Build APK → Run workflow，选择 `main` 后运行。`main` 分支手动构建及校验成功后自动创建 Release，仅上传 `.apk` 附件；Release 正文包含插件作用、适配设备、安装使用方法、版本、源码提交和 SHA256。可直接到 [Releases](https://github.com/1823774778/openwrt-ota/releases/latest) 下载安装包。其他分支手动构建不会发布 Release，GitHub 自动生成的 Source code 归档不属于工作流上传的附件。

每次发布使用包含插件版本、构建编号和运行次数的独立标签。构建记录的 **Artifacts → luci-app-ykingwrt-ota-apk** 仍保留 APK 和 `sha256sums`，有效期 30 天。工作流固定官方 apk-tools 版本并核对源码 SHA256。

- `luci-app-ykingwrt-ota/`：标准 LuCI 软件包目录，含视图、后端、菜单和 ACL。
- `scripts/build-apk.py`：使用官方 `apk-tools 3.x` 的 `mkpkg` 生成独立安装包，不需要编译内核。

```sh
python3 scripts/build-apk.py --apk /path/to/apk
```

如需以后预装到固件，可将插件目录复制到 OpenWrt 源码的 `package/`，选择 `CONFIG_PACKAGE_luci-app-ykingwrt-ota=y` 后按固件正常流程编译。

1.3.0 的页面沿用 LuCI 原生布局（`cbi-map`、`cbi-section`、`cbi-value`、`cbi-progressbar`），配色取主题通用变量并在缺失时回退到中性色，因此会跟随固件当前主题（Bootstrap、Material、Argon、Vantage 等）自动变化，浅色与深色模式无需单独适配。本次主要改动是把更新源从 YkingWrt 换成 KangWrt：改为读取 Release 列表并按本机 profile 选型（KangWrt 按平台拆 Release），SHA256 取自 API 的附件 `digest`，版本比较增加“上一版基线 + 24 小时窗口”两级规则以适配发布时刻与编译时刻不同源。已用录制的 KangWrt Release API 响应做隔离模拟，覆盖两个机型的选型与摘要、9 组版本比较、5 条异常路径（限流错误对象、截断 JSON、无匹配、同版多固件、跳过 draft）以及概览页时间戳抓取。没有为本次修改自动构建 APK，需按上述步骤手动运行工作流。

此前版本还完成了 APK 完整性、解包一致性、隔离根安装/卸载及安装脚本执行检查。真实固件的软件包清单包含全部依赖。GitHub 匿名 API 配额耗尽时会报告网络/API 限流错误。没有连接实体路由器执行刷机，设备上的实际安装、闪存写入和重启仍需实机验证。
