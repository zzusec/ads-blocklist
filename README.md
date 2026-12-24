# ads-blocklist

家庭 AdGuardHome 的广告拦截规则，由 DNS 查询日志自动扫描生成，每日更新。

## 订阅地址

- 原始地址: https://raw.githubusercontent.com/zzusec/ads-blocklist/main/ads.txt
- 镜像地址: https://cdn.jsdelivr.net/gh/zzusec/ads-blocklist@main/ads.txt

## 说明

- 收录已知广告/追踪域名家族，以及域名标签含 ad、adx、dsp、track 等强广告特征且未命中业务保护名单的域名。
- 微信、支付、推送、苹果等业务必需域名有保护名单，不会自动加入。
- 规则为 AdGuard/AdBlock 语法，文件头包含更新日期与条目数。
