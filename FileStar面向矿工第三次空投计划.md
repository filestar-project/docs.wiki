# 空投对象
针对FileStar上能够正常响应存储订单的矿工（query-ask）。关于如何配置，可参考 [Filecoin官方](https://docs.filecoin.io/mine/lotus/) 或是 [CoinSummer团队](https://github.com/CoinSummer/filecoin#7-deal%E6%93%8D%E4%BD%9C) 提供的文档。

建议可以用`lotus-miner storage-deals set-ask`设置一个较高的price和较低的verified price，这样就能一定程度上阻止普通订单。

# 空投数量
首先会发送一份verified deal给矿工，以存储FileStar的白皮书。当订单成功完成封装后，对矿工空投 1 STAR，并授权其成为Verified Client。我们希望FileStar的白皮书能够通过网络存储在全世界的节点中。

# 空投时间
北京时间11月16日 5:00:00 PM。