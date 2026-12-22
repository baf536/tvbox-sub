# tvbox-sub

TVBox/影视仓 可用采集订阅。

- sub41.json：25 个现役存活点播采集站（2026-12-22 对齐爱迷茫现役源，NAS 出口 source_check 实测可出片）。站点全为标准苹果 CMS `provide/vod`，不依赖插件 jar，故 `spider` 置空；避免客户端去拉不通的 raw jar 超时。
- spider.jar：旧版插件内核，仅局域网/内网备用；公网订阅不引用。

## 订阅链接

- jsDelivr（固定 commit，绕分支缓存，NAS/公网出口实测可拉全）：
  `https://cdn.jsdelivr.net/gh/baf536/tvbox-sub@e29bea1/sub41.json`
- raw（部分网络直连不通，备用）：
  `https://raw.githubusercontent.com/baf536/tvbox-sub/main/sub41.json`
- 内网（NAS 18899）：`http://192.168.3.56:18899/sub41.json`
