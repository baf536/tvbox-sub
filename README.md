# tvbox-sub

TVBox/影视仓 可用采集订阅。2026-12-22 经 NAS 出口探活 + 片单判读复核，按用途拆两套点播源。

## 订阅清单

- **sub41.json（绿色点播，22 站）**：剔掉成人擦边的干净合家欢清单，给 TVBox/影视仓日常用。站点全为标准苹果 CMS `provide/vod`，不依赖插件 jar，`spider` 置空。
- **sub_full.json（全量点播，31 站）**：22 个干净站 + 9 个成人擦边站（155TV/老色逼/玉兔/DiDiTV/jKun/桃花/小鸡/番号/黄色），需要尽量全量时用这套。
- **直播**：固定走 1905 自建 IPTV 容器 m3u（内网 `http://192.168.3.56:1905/<密码段>/m3u`，兔子网 `http://10.0.0.102:1905/<密码段>/m3u`），密码段不入库；两套点播 JSON 的 `lives` 已置空，不维护公共 iptv 列表。
- spider.jar：旧版插件内核，仅局域网备用；公网订阅不引用。

## 订阅链接

- jsDelivr（固定 commit `aec4212`，绕分支缓存）：
  - 绿色：`https://cdn.jsdelivr.net/gh/baf536/tvbox-sub@aec4212/sub41.json`
  - 全量：`https://cdn.jsdelivr.net/gh/baf536/tvbox-sub@aec4212/sub_full.json`
- raw（部分网络直连不通，备用）：
  - `https://raw.githubusercontent.com/baf536/tvbox-sub/main/sub41.json`
  - `https://raw.githubusercontent.com/baf536/tvbox-sub/main/sub_full.json`
- 内网（NAS 18899）：
  - `http://192.168.3.56:18899/sub41.json`
  - `http://192.168.3.56:18899/sub_full.json`
