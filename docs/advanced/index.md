# 稳定性与恢复演练

从[容灾方案](dr.md)核对 DNS、连接和应用层的切换顺序。使用隔离环境和合成数据开展[流量回放](replay/index.md)，将发送、发布等写操作指向模拟服务。

Agent 任务的演练还要关注恢复时是否重复执行。先复现生成中断，再模拟发送成功但回执丢失，对照[审计与验收](../agent/verification.md)检查最终结果。

## 参考资料

[聊聊接入层网关的稳定性](https://mp.weixin.qq.com/s/GpvyTdfzWDy5HTndCJhnzw)


[全链路压测改造之全链自动化测试实践](https://mp.weixin.qq.com/s/vdi7xjp-GIZ90Pb49RfS-g)
