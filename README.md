# tvbox-sub

TVBox/影视仓 可用采集订阅。经每周探活 + 片单判读复核维护（2026-12-28 周更后：绿色 25 站 / 全量 34 站）。

## 订阅清单

- **sub41.json（绿色点播，25 站）**：剔掉成人擦边的干净合家欢清单，给 TVBox/影视仓日常用。站点全为标准苹果 CMS `provide/vod`，不依赖插件 jar，`spider` 置空。
- **sub_full.json（全量点播，34 站）**：25 个干净站 + 9 个成人擦边站，需要尽量全量时用这套。
- **直播**：固定走 1905 自建 IPTV 容器 m3u（内网 `http://192.168.3.56:1905/<密码段>/m3u`，兔子网 `http://10.0.0.102:1905/<密码段>/m3u`），密码段不入库；两套点播 JSON 的 `lives` 已置空，不维护公共 iptv 列表。
- spider.jar：旧版插件内核，仅局域网备用；公网订阅不引用。

## 订阅链接

- 国内镜像（jsDelivr 国内 CDN，车机 4G/5G、国内网络优先）：
  - 绿色：`https://jsd.onmicrosoft.cn/gh/baf536/tvbox-sub@main/sub41.json`
  - 全量：`https://jsd.onmicrosoft.cn/gh/baf536/tvbox-sub@main/sub_full.json`
- jsDelivr 官方（海外节点，部分国内网络不稳）：
  - 绿色：`https://cdn.jsdelivr.net/gh/baf536/tvbox-sub@main/sub41.json`
  - 全量：`https://cdn.jsdelivr.net/gh/baf536/tvbox-sub@main/sub_full.json`
- GitHub 代理备用（raw 被阻断时）：
  - `https://gh-proxy.com/https://raw.githubusercontent.com/baf536/tvbox-sub/main/sub41.json`
  - `https://gh-proxy.com/https://raw.githubusercontent.com/baf536/tvbox-sub/main/sub_full.json`
- raw（部分网络直连不通，备用）：
  - `https://raw.githubusercontent.com/baf536/tvbox-sub/main/sub41.json`
  - `https://raw.githubusercontent.com/baf536/tvbox-sub/main/sub_full.json`
- 内网（NAS 18899）：
  - `http://192.168.3.56:18899/sub41.json`
  - `http://192.168.3.56:18899/sub_full.json`