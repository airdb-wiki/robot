# Airdb Gateway（AGW）

AGW 在 DNS、四层与七层负载均衡、TLS 和 WAF 等基础能力之上，重点处理 Agent 对模型、工具和其他智能体的调用。基础网关决定请求去哪里、服务能否承接。处理 Agent 任务时，还需要知道谁委托了它、它能使用哪些模型和工具、这次行动能否对外生效。

例如客服同事说“查一下工单，帮我写一份回复”。读取工单、调用模型和发送消息可能共用一个入口，却需要三次不同的判断。用户只要求起草时，流程应停在草稿。

## 从一个问题开始

| 我想了解 | 阅读入口 |
| --- | --- |
| 普通 API 和 Agent 请求如何共用入口 | [请求路径与网关分层](docs/gateway/index.md) |
| 怎样引入开源 agentgateway | [接入方案与职责边界](docs/agent/integration.md) |
| 如何选择模型并控制调用成本 | [模型路由与流式响应](docs/agent/models.md) |
| 如何限制工具、参数和委托范围 | [MCP 工具调用](docs/agent/tools.md) · [跨 Agent 协作](docs/agent/delegation.md) |
| 何时需要人工确认，超时后能否重发 | [授权与审批](docs/agent/policy.md) · [工单实战](docs/agent/walkthrough.md) |
| 如何验证策略真正生效 | [审计与验收](docs/agent/verification.md) |

本仓库整理网关技术资料与接入设计。Agent 章节的示例用于方案评审和验收，具体支持范围以 [AGW 实现仓库](https://github.com/airdb/agw) 对应版本和部署验证结果为准。

## 文档目录

### Agent Gateway

- [一次任务的请求路径](docs/agent/index.md)
- [基于 agentgateway 的接入设计](docs/agent/integration.md)
- [模型路由、预算与流式响应](docs/agent/models.md)
- [MCP 工具发现与调用](docs/agent/tools.md)
- [委托、授权与人工确认](docs/agent/policy.md)
- [跨 Agent 委托与 A2A](docs/agent/delegation.md)
- [实战：查工单、写草稿、确认发送](docs/agent/walkthrough.md)
- [审计、指标与上线验收](docs/agent/verification.md)

<details>
<summary>基础网关</summary>

- [请求路径与网关分层](docs/gateway/index.md)
- [DNS 与入口选择](docs/dns/index.md)
- [CoreDNS](docs/dns/coredns.md)
- [DNS over HTTPS](docs/dns/doh.md)
- [四层负载均衡（NLB）](docs/nlb/index.md)
- [七层路由与负载均衡（ALB）](docs/alb/index.md)

</details>

<details>
<summary>代理与证书</summary>

- [Nginx](docs/alb/nginx.md)
- [Caddy](docs/alb/caddy.md)
- [BFE](docs/alb/bfe.md)
- [TLS 与证书](docs/alb/ssl.md)
- [Certbot](docs/alb/Certbot.md)
- [Lego](docs/alb/lego.md)

</details>

<details>
<summary>流量治理与容灾</summary>

- [请求限流与任务预算](docs/alb/rate-limit.md)
- [熔断与恢复](docs/alb/circuit-break.md)
- [降级与人工接管](docs/alb/downgrade.md)
- [稳定性与恢复演练](docs/advanced/index.md)
- [容灾方案](docs/advanced/dr.md)

</details>

<details>
<summary>流量录制与回放</summary>

- [流量录制](docs/alb/traffic-replay.md)
- [回放概览](docs/advanced/replay/index.md)
- [HTTP 流量](docs/advanced/replay/http.md)
- [TCP 流量](docs/advanced/replay/tcp.md)
- [UDP 流量](docs/advanced/replay/udp.md)
- [移动端流量](docs/advanced/replay/mobile.md)

</details>

<details>
<summary>WAF 与访问策略</summary>

- [WAF 与请求决策](docs/security/index.md)
- [策略设计](docs/security/strategy.md)
- [指标字段](docs/security/fields.md)
- [CC 防护](docs/security/anti-cc.md)
- [爬虫管理](docs/security/anti-crawler.md)
- [合规爬虫](docs/security/bot/good-bot.md)
- [异常爬虫](docs/security/bot/bad-bot.md)
- [用户行为安全](docs/security/ids/index.md)
- [代理识别](docs/security/ids/indentify-proxy.md)
- [安全团队协作](docs/security/cybersecurity.md)
- [零日漏洞](docs/security/0day.md)
- [Base64 相关记录](docs/security/exec_base64.md)

</details>

<details>
<summary>HTTP 与连接特征</summary>

- [IP 地址](docs/security/http/ip.md)
- [User-Agent](docs/security/http/user-agent.md)
- [通用请求头](docs/security/http/general-header.md)
- [自定义请求头](docs/security/http/custom-header.md)
- [TCP 指纹](docs/security/fp/tcp-fingerprint.md)
- [HTTP/2 指纹](docs/security/fp/http2-fingerprint.md)
- [TLS 指纹](docs/security/fp/tls-fingerprint.md)
- [TLS 版本](docs/security/fp/tls-version.md)
- [TLS 密码套件](docs/security/fp/tls-ciphersuite.md)
- [TLS 扩展](docs/security/fp/tls-extension.md)

</details>
