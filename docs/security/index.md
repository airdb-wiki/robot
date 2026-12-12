# WAF 与请求决策

基础防护与业务授权解决不同的问题。WAF 可以依据请求特征决定是否放行、阻断或记录。请求通过这一层之后，工具仍需核对调用者和目标资源。

例如，客服可以阅读 T-1042，但不能直接把内部备注发给客户。HTTP 结构合法也不能证明这次发送已获得同意。具体判断见[委托与人工确认](../agent/policy.md)。

## 原有安全网关资料

![原有安全网关架构图](../assets/security-gateway.drawio.png)

[https://app.diagrams.net/#Hairdb/drawio/main/network/security-gateway.drawio](https://app.diagrams.net/#Hairdb%2Fdrawio%2Fmain%2Fnetwork%2Fsecurity-gateway.drawio)

目标：
进行高价值，高风险的有业务特性的防御

手段：

- 工具能力
- 在线处理
- 异步处理
- 离线分析
- 动态策略
- 智能防御

Reference:

https://cwe.mitre.org/data/published/cwe_latest.pdf

https://resources.sei.cmu.edu/asset_files/Presentation/2019_017_001_539902.pdf

Blue army

Red army

Related Projects

https://owasp.org/www-project-benchmark/

https://www.thesslstore.com/blog/google-wants-grease-chrome/

CC:

Bot:

Crawler:

DDos

特征：
账号维度: 是否登录，是否交易等等

IP维度: IP 属性是否为DCH，PROXY,  有无跨区域访问, 请求频次，请求时间段

指纹维度:

user_agent维度:
