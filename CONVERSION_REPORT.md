# Sukka → Egern Conversion Report

Converter: **V1.3.0 iOS Lite & Semantic Compression**

Upstream: https://ruleset.skk.moe/

## Conversion totals

| Item | Count |
|---|---:|
| Generated Egern rulesets | 73 |
| Clean source rules | 661266 |
| Removed Sukka markers | 2 |
| Removed duplicate rules | 1 |
| Covered domain suffixes removed | 0 |
| Covered exact domains removed | 1 |
| IPv4 CIDR networks compressed | 0 |
| IPv6 CIDR networks compressed | 2 |
| Conversion coverage | 99.9805% |
| no_resolve rulesets | 13 |
| Mixed no_resolve source files | 2 |
| Strict semantic companion files | 6 |
| Deprecated source files | 3 |
| Empty source files | 0 |
| Unsupported source rules | 129 |
| Invalid source rules | 0 |
| iOS Lite rulesets | 69 |
| iOS Lite total rules | 22879 |
| iOS Lite excluded files | 4 |

## Marker cleanup by category

- `domainset`: 1
- `non_ip`: 1

## Marker cleanup by type

- `domain_marker`: 1
- `keyword_marker`: 1

## iOS Lite output

- `lite/domain`: 6
- `lite/ip`: 27
- `lite/non_ip`: 36

## iOS Lite excluded rulesets

- `domain/reject.yaml`: large_base_ad_block_list
- `domain/reject_extra.yaml`: large_extra_ad_block_list
- `domain/reject_phishing.yaml`: large_phishing_list
- `non_ip/reject-url-regex.yaml`: high_cost_url_regex_ruleset

## iOS Lite URL regex removals

- `non_ip/ai.yaml`: removed 1 URL regex rules
- `non_ip/download.yaml`: removed 1 URL regex rules
- `non_ip/microsoft_cdn.yaml`: removed 2 URL regex rules
- `non_ip/reject.yaml`: removed 3 URL regex rules

## Upstream safety guard

- Previous full rulesets: 73
- Current full rulesets: 73
- Ruleset decrease: 0.00%
- Source rule decrease: 0.00%
- Manual override: False

## Mixed no_resolve semantics

The original filename remains compatible with V1.1.3.
For exact DNS behavior, reference the following companion files
in the displayed order and assign all of them the same policy:

- Source: `ip/ai.conf`
  1. `ip/ai.non_ip.yaml` (domain and other non-IP rules)
  2. `ip/ai.no_resolve.yaml` (865 rules; DNS resolution disabled)
  3. `ip/ai.resolve.yaml` (1 rules; normal DNS behavior)
  - Compatibility filename: `ip/ai.yaml`
- Source: `ip/reject.conf`
  1. `ip/reject.non_ip.yaml` (domain and other non-IP rules)
  2. `ip/reject.no_resolve.yaml` (42 rules; DNS resolution disabled)
  3. `ip/reject.resolve.yaml` (739 rules; normal DNS behavior)
  - Compatibility filename: `ip/reject.yaml`

## Rulesets with no_resolve

- `ip/ai.no_resolve.yaml`
- `ip/ai.yaml`
- `ip/apple_services.yaml`
- `ip/domestic.yaml`
- `ip/download.yaml`
- `ip/neteasemusic.yaml`
- `ip/reject.no_resolve.yaml`
- `ip/reject.yaml`
- `ip/stream.yaml`
- `ip/telegram.yaml`
- `ip/teleproto.yaml`
- `non_ip/apple_services.yaml`
- `non_ip/reject.yaml`

## Active files without a known marker

- `domainset/apple_cdn.conf`
- `domainset/cdn.conf`
- `domainset/download.conf`
- `domainset/game-download.conf`
- `domainset/icloud_private_relay.conf`
- `domainset/reject.conf`
- `domainset/reject_extra.conf`
- `domainset/reject_phishing.conf`
- `ip/ai.conf`
- `ip/apple_services.conf`
- `ip/cdn.conf`
- `ip/china_ip.conf`
- `ip/china_ip_ipv6.conf`
- `ip/domestic.conf`
- `ip/download.conf`
- `ip/lan.conf`
- `ip/neteasemusic.conf`
- `ip/reject.conf`
- `ip/stream.conf`
- `ip/stream_biliintl.conf`
- `ip/stream_eu.conf`
- `ip/stream_hk.conf`
- `ip/stream_jp.conf`
- `ip/stream_kr.conf`
- `ip/stream_tw.conf`
- `ip/stream_us.conf`
- `ip/telegram.conf`
- `ip/telegram_asn.conf`
- `ip/teleproto.conf`
- `non_ip/ai.conf`
- `non_ip/apple_cn.conf`
- `non_ip/apple_intelligence.conf`
- `non_ip/apple_services.conf`
- `non_ip/cdn.conf`
- `non_ip/cloudmounter.conf`
- `non_ip/direct.conf`
- `non_ip/domestic.conf`
- `non_ip/domestic_cdn.conf`
- `non_ip/download.conf`
- `non_ip/gitlab.conf`
- `non_ip/global.conf`
- `non_ip/lan.conf`
- `non_ip/microsoft.conf`
- `non_ip/microsoft_cdn.conf`
- `non_ip/my_direct.conf`
- `non_ip/my_git.conf`
- `non_ip/my_plus.conf`
- `non_ip/my_proxy.conf`
- `non_ip/my_reject.conf`
- `non_ip/my_tw.conf`
- `non_ip/my_us.conf`
- `non_ip/neteasemusic.conf`
- `non_ip/reject-drop.conf`
- `non_ip/reject-no-drop.conf`
- `non_ip/reject-url-regex.conf`
- `non_ip/sogouinput.conf`
- `non_ip/stream.conf`
- `non_ip/stream_biliintl.conf`
- `non_ip/stream_eu.conf`
- `non_ip/stream_hk.conf`
- `non_ip/stream_jp.conf`
- `non_ip/stream_kr.conf`
- `non_ip/stream_tw.conf`
- `non_ip/stream_us.conf`
- `non_ip/telegram.conf`

## Skipped source files

- `DEPRECATED: domainset/reject_sukka.conf`
- `DEPRECATED: non_ip/apple_cdn.conf`
- `DEPRECATED: non_ip/global_plus.conf`

## Unsupported source rules

- `non_ip/apple_services.conf:30: PROCESS-NAME,com.apple.geod`
- `non_ip/apple_services.conf:31: PROCESS-NAME,mapspushd`
- `non_ip/apple_services.conf:32: PROCESS-NAME,com.apple.Maps`
- `non_ip/apple_services.conf:33: PROCESS-NAME,apsd`
- `non_ip/apple_services.conf:34: PROCESS-NAME,fmfd`
- `non_ip/apple_services.conf:35: PROCESS-NAME,findmydevice-user-agent`
- `non_ip/apple_services.conf:36: PROCESS-NAME,CoreLocationAgent`
- `non_ip/apple_services.conf:37: PROCESS-NAME,WeatherWidget`
- `non_ip/cloudmounter.conf:12: AND,((DOMAIN-SUFFIX,sharepoint.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:13: AND,((DOMAIN-SUFFIX,sharepoint.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:14: AND,((DOMAIN-SUFFIX,sharepoint.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:15: AND,((DOMAIN-SUFFIX,sharepoint.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:16: AND,((DOMAIN-SUFFIX,graph.microsoft.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:17: AND,((DOMAIN-SUFFIX,graph.microsoft.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:18: AND,((DOMAIN-SUFFIX,graph.microsoft.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:19: AND,((DOMAIN-SUFFIX,graph.microsoft.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:20: AND,((DOMAIN,www.googleapis.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:21: AND,((DOMAIN,www.googleapis.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:22: AND,((DOMAIN,www.googleapis.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:23: AND,((DOMAIN,www.googleapis.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:24: AND,((DOMAIN,api.onedrive.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:25: AND,((DOMAIN,api.onedrive.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:26: AND,((DOMAIN,api.onedrive.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:27: AND,((DOMAIN,api.onedrive.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:28: AND,((DOMAIN-SUFFIX,storage.live.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:29: AND,((DOMAIN-SUFFIX,storage.live.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:30: AND,((DOMAIN-SUFFIX,storage.live.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:31: AND,((DOMAIN-SUFFIX,storage.live.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:32: AND,((DOMAIN-SUFFIX,files.1drv.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:33: AND,((DOMAIN-SUFFIX,files.1drv.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:34: AND,((DOMAIN-SUFFIX,files.1drv.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:35: AND,((DOMAIN-SUFFIX,files.1drv.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:36: AND,((DOMAIN-SUFFIX,my.microsoftpersonalcontent.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:37: AND,((DOMAIN-SUFFIX,my.microsoftpersonalcontent.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:38: AND,((DOMAIN-SUFFIX,my.microsoftpersonalcontent.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:39: AND,((DOMAIN-SUFFIX,my.microsoftpersonalcontent.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:40: AND,((DOMAIN-WILDCARD,*-medi*.svc.ms),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:41: AND,((DOMAIN-WILDCARD,*-medi*.svc.ms),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:42: AND,((DOMAIN-WILDCARD,*-medi*.svc.ms),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:43: AND,((DOMAIN-WILDCARD,*-medi*.svc.ms),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:44: AND,((DOMAIN-SUFFIX,upload.box.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:45: AND,((DOMAIN-SUFFIX,upload.box.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:46: AND,((DOMAIN-SUFFIX,upload.box.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:47: AND,((DOMAIN-SUFFIX,upload.box.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:48: AND,((DOMAIN-SUFFIX,upload.app.box.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:49: AND,((DOMAIN-SUFFIX,upload.app.box.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:50: AND,((DOMAIN-SUFFIX,upload.app.box.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:51: AND,((DOMAIN-SUFFIX,upload.app.box.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:52: AND,((DOMAIN,app.drime.cloud),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:53: AND,((DOMAIN,app.drime.cloud),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:54: AND,((DOMAIN,app.drime.cloud),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:55: AND,((DOMAIN,app.drime.cloud),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:56: AND,((DOMAIN-SUFFIX,r2.cloudflarestorage.com),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:57: AND,((DOMAIN-SUFFIX,r2.cloudflarestorage.com),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:58: AND,((DOMAIN-SUFFIX,r2.cloudflarestorage.com),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:59: AND,((DOMAIN-SUFFIX,r2.cloudflarestorage.com),(SRC-IP,192.168.0.0/16))`
- `non_ip/cloudmounter.conf:60: AND,((DOMAIN-SUFFIX,r2.dev),(PROCESS-NAME,*CloudMounter))`
- `non_ip/cloudmounter.conf:61: AND,((DOMAIN-SUFFIX,r2.dev),(SRC-IP,10.0.0.0/8))`
- `non_ip/cloudmounter.conf:62: AND,((DOMAIN-SUFFIX,r2.dev),(SRC-IP,172.16.0.0/12))`
- `non_ip/cloudmounter.conf:63: AND,((DOMAIN-SUFFIX,r2.dev),(SRC-IP,192.168.0.0/16))`
- `non_ip/direct.conf:197: PROCESS-NAME,v2ray`
- `non_ip/direct.conf:198: PROCESS-NAME,xray`
- `non_ip/direct.conf:199: PROCESS-NAME,ss-local`
- `non_ip/direct.conf:200: PROCESS-NAME,clash`
- `non_ip/direct.conf:201: PROCESS-NAME,ClashX`
- `non_ip/direct.conf:202: PROCESS-NAME,trojan`
- `non_ip/direct.conf:203: PROCESS-NAME,trojan-go`
- `non_ip/direct.conf:204: PROCESS-NAME,privoxy`
- `non_ip/direct.conf:205: PROCESS-NAME,cloudflared`
- `non_ip/direct.conf:206: PROCESS-NAME,aria2c`
- `non_ip/direct.conf:207: PROCESS-NAME,fdm`
- `non_ip/direct.conf:208: PROCESS-NAME,Folx`
- `non_ip/direct.conf:209: PROCESS-NAME,NetTransport`
- `non_ip/direct.conf:210: PROCESS-NAME,Thunder`
- `non_ip/direct.conf:211: PROCESS-NAME,ThunderVIP`
- `non_ip/direct.conf:212: PROCESS-NAME,Transmission`
- `non_ip/direct.conf:213: PROCESS-NAME,transmission-daemon`
- `non_ip/direct.conf:214: PROCESS-NAME,transmission-qt`
- `non_ip/direct.conf:215: PROCESS-NAME,BitComet`
- `non_ip/direct.conf:216: PROCESS-NAME,uTorrent`
- `non_ip/direct.conf:217: PROCESS-NAME,qbittorrent*`
- `non_ip/direct.conf:218: PROCESS-NAME,DownloadService`
- `non_ip/direct.conf:219: PROCESS-NAME,qBittorrent`
- `non_ip/direct.conf:220: PROCESS-NAME,qbittorrent-nox`
- `non_ip/direct.conf:221: PROCESS-NAME,WebTorrent`
- `non_ip/direct.conf:222: PROCESS-NAME,WebTorrent Helper`
- `non_ip/direct.conf:223: PROCESS-NAME,amuled`
- `non_ip/direct.conf:224: PROCESS-NAME,LocalSend`
- `non_ip/direct.conf:225: PROCESS-NAME,UUBooster`
- `non_ip/direct.conf:226: PROCESS-NAME,tailscaled`
- `non_ip/direct.conf:227: PROCESS-NAME,parsecd`
- `non_ip/direct.conf:228: PROCESS-NAME,SunloginClient_Desktop`
- `non_ip/direct.conf:229: PROCESS-NAME,SunloginClient_Helper`
- `non_ip/direct.conf:230: PROCESS-NAME,BaiduNetdisk_mac`
- `non_ip/direct.conf:231: PROCESS-NAME,Logi Options`
- `non_ip/direct.conf:232: PROCESS-NAME,Logi Options Daemon`
- `non_ip/my_direct.conf:13: PROCESS-NAME,nmap`
- `non_ip/my_reject.conf:60: PROCESS-NAME,Tencent Lemon`
- `non_ip/my_reject.conf:61: PROCESS-NAME,LemonMonitor`
- `non_ip/my_reject.conf:62: PROCESS-NAME,LemonDaemon`
- `non_ip/my_reject.conf:63: PROCESS-NAME,LemonAgent`
- `non_ip/my_reject.conf:64: PROCESS-NAME,LemonService`
- `non_ip/my_reject.conf:66: AND,((DOMAIN-KEYWORD,genuine), (DOMAIN-KEYWORD,autodesk))`
- `non_ip/reject-no-drop.conf:64: AND,((PROTOCOL,UDP), (DOMAIN-SUFFIX,googlevideo.com))`
- `non_ip/sogouinput.conf:25: PROCESS-NAME,SogouInput`
- `non_ip/sogouinput.conf:26: PROCESS-NAME,SogouTaskManager`
- `non_ip/sogouinput.conf:27: PROCESS-NAME,SogouServices`
- `non_ip/stream.conf:394: PROCESS-NAME,com.amazon.avod.thirdpartyclient`
- `non_ip/stream.conf:395: PROCESS-NAME,tv`
- `non_ip/stream.conf:396: PROCESS-NAME,music`
- `non_ip/stream.conf:397: PROCESS-NAME,com.bstar.intl`
- `non_ip/stream.conf:398: PROCESS-NAME,com.hulu.plus`
- `non_ip/stream.conf:399: PROCESS-NAME,com.tencent.ibg.joox`
- `non_ip/stream.conf:400: PROCESS-NAME,com.linecorp.linetv`
- `non_ip/stream.conf:401: PROCESS-NAME,com.netflix.mediaclient`
- `non_ip/stream.conf:402: PROCESS-NAME,com.twgood.android`
- `non_ip/stream.conf:403: PROCESS-NAME,tv.twitch.android.app`
- `non_ip/stream.conf:404: PROCESS-NAME,com.viu.pad`
- `non_ip/stream.conf:405: PROCESS-NAME,com.viu.phone`
- `non_ip/stream.conf:406: PROCESS-NAME,com.vuclip.viu`
- `non_ip/stream.conf:407: PROCESS-NAME,com.hktve.viutv`
- `non_ip/stream_biliintl.conf:17: PROCESS-NAME,com.bstar.intl`
- `non_ip/stream_hk.conf:49: PROCESS-NAME,com.viu.pad`
- `non_ip/stream_hk.conf:50: PROCESS-NAME,com.viu.phone`
- `non_ip/stream_hk.conf:51: PROCESS-NAME,com.vuclip.viu`
- `non_ip/stream_hk.conf:52: PROCESS-NAME,com.hktve.viutv`
- `non_ip/stream_hk.conf:53: PROCESS-NAME,com.bstar.intl`
- `non_ip/stream_tw.conf:58: PROCESS-NAME,com.linecorp.linetv`
- `non_ip/stream_us.conf:77: PROCESS-NAME,com.hulu.plus`

## Invalid source rules

- None

## Category warnings

- `NON_IP_CONTAINS_IP: non_ip/apple_services.conf`
- `NON_IP_CONTAINS_IP: non_ip/reject.conf`
- `IP_CONTAINS_DOMAIN: ip/ai.conf`
- `IP_CONTAINS_DOMAIN: ip/apple_services.conf`
- `IP_CONTAINS_DOMAIN: ip/cdn.conf`
- `IP_CONTAINS_DOMAIN: ip/china_ip.conf`
- `IP_CONTAINS_DOMAIN: ip/china_ip_ipv6.conf`
- `IP_CONTAINS_DOMAIN: ip/domestic.conf`
- `IP_CONTAINS_DOMAIN: ip/download.conf`
- `IP_CONTAINS_DOMAIN: ip/lan.conf`
- `IP_CONTAINS_DOMAIN: ip/neteasemusic.conf`
- `IP_CONTAINS_DOMAIN: ip/reject.conf`
- `IP_CONTAINS_DOMAIN: ip/stream.conf`
- `IP_CONTAINS_DOMAIN: ip/stream_biliintl.conf`
- `IP_CONTAINS_DOMAIN: ip/stream_eu.conf`
- `IP_CONTAINS_DOMAIN: ip/stream_hk.conf`
- `IP_CONTAINS_DOMAIN: ip/stream_jp.conf`
- `IP_CONTAINS_DOMAIN: ip/stream_kr.conf`
- `IP_CONTAINS_DOMAIN: ip/stream_tw.conf`
- `IP_CONTAINS_DOMAIN: ip/stream_us.conf`
- `IP_CONTAINS_DOMAIN: ip/telegram.conf`
- `IP_CONTAINS_DOMAIN: ip/telegram_asn.conf`
- `IP_CONTAINS_DOMAIN: ip/teleproto.conf`
