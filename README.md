### 呀小ii · yaxiaiyuting

写 Android 音乐播放器，也折腾 Linux 内核和 Exynos 老设备。

- 🎵 **Arris** —— 开源（GPLv3）Android 音乐播放器：网易云 / QQ / B站 三音源、双语逐字歌词、离线缓存、听歌识曲、一起听 · 主线 `4.1.14-gpl` / LTS `3.7.38-gpl`
- 🐧 **Linux 主线补丁（Exynos）** —— 把 Samsung Galaxy S6（Exynos 7420）移植到主线内核，顺手把遇到的通用问题提给上游：pinctrl / exynos-iommu / PCIe DWC / UFS 等
- 🦙 **llama.cpp** —— [PrismML-Eng/llama.cpp #501](https://github.com/PrismML-Eng/llama.cpp/pull/501)（已合入）：`cuda: don't skip GET_ROWS when the GDN state cache may be reused`
- 🗂 **开发看板**：[Arris 路线图](https://github.com/users/yaxiaiyuting/projects/1)

---

## Arris — Android 音乐播放器

[Ncrust](https://github.com/GuitaristRin/Ncrust) 的 GPLv3 fork，自建网易云 / QQ 音乐双源播放体验。
主线追新，LTS 求稳，两条线并行维护。

| 线 | 版本 | 定位 |
|---|---|---|
| 主线 | `4.1.14-gpl` | 双源播放、歌单多选、离线缓存、实时通知、一起听、取链地址族回退、库页表头收起、后台复活链路加固 |
| LTS | `3.7.38-gpl` | 老设备与保守用户的长期支持线 |

- 仓库：[yaxiaiyuting/Arris](https://github.com/yaxiaiyuting/Arris)
- 下载：[GitHub Releases](https://github.com/yaxiaiyuting/Arris/releases) · [官网](https://arris.de5.net) · [Gitee 镜像](https://gitee.com/yaxiaiyuting/arris)
- 做过的事：歌单详情长按多选、离线 URL 可播状态、点击反馈不排队、生日祝福视觉重构、后台播放保护引导（按 OEM 自动跳转）、播放卡顿服务侧自愈、取链地址族回退与流级重试、库页表头随拖动收起与单曲搜索、艺人页单曲按 id 取全、上游夹具一致性测试

## Linux 主线补丁 · Exynos

[galaxy-s6-mainline](https://github.com/yaxiaiyuting/galaxy-s6-mainline) —— 把 Samsung Galaxy S6（SM-G9209 / Exynos 7420）从 Android 移植到 Linux 主线。
移植过程中撞到的**通用内核问题**整理成补丁，按子系统提交给上游：

| 补丁 | 子系统 | 状态 |
|---|---|---|
| `pinctrl: samsung: exynos: populate muxed EINT banks before registering handler` | pinctrl | 已发 v1，评审中 |
| `iommu/exynos: clean up runtime PM and dma_dev on probe error` | iommu | 已发 v1，评审中 |
| `PCI: dwc: Do not treat all-ones read as enabled iATU` | PCIe DWC | 已发 v3（`Reviewed-by: Priyank Rathod`） |
| `scsi: ufs: exynos: Fix APB clock divider calculation` | UFS | 已整理，待发 |
| `scsi: ufs: core: Clear clki->enabled on clock enable rollback` | UFS | 已整理，待发 |
| `drm/exynos: Remove conflicting framebuffers before register` | DRM | 已整理，待发 |

> 只提交与板子无关、上游确实存在的通用问题；板级 DTS、树外驱动和自用调试代码留在移植仓库里。

## llama.cpp

| 仓库 | PR | 内容 |
|---|---|---|
| [PrismML-Eng/llama.cpp](https://github.com/PrismML-Eng/llama.cpp) | [#501](https://github.com/PrismML-Eng/llama.cpp/pull/501) ✅ 已合入（2026-12-08） | `cuda: don't skip GET_ROWS when the GDN state cache may be reused` —— 跳过 `GET_ROWS` 后 GDN 状态缓存可能被 `ggml-alloc` 复用给后续节点；补上对 `cache` 的重叠检查 |

---

<sub>Kotlin / Jetpack Compose / Media3 · Rust / CUDA · Linux 内核（Exynos）· 一点 GPLv3 的坚持</sub>
