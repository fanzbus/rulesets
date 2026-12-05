# 自动化全端高精分流规则库（v2fly 源头驱动 + 下游细化融合）

> **最后自动构建时间**：`2026-12-05 02:12:40 UTC`  
> **主力源头**：`v2fly/domain-list-community` + `gaoyifan/china-operator-ip` + `AWAvenue-Ads-Rule`  
> **下游融合**：`MetaCubeX` + `Loyalsoldier` + `ACL4SSR` + `DustinWin`  
> **精细原子规则集总数**：**1554** 个（位于各客户端 `Atomic/` 目录下）

## 核心聚合规则集统计（`Aggregated/` - 14 组严格互斥、零冲突）

| 匹配优先级 | 策略组名称 | 规则总条数 | 域名条数 | IP / ASN 条数 |
| :---: | :--- | :---: | :---: | :---: |
| 1 | **Lan** | 139 | 132 | 7 |
| 2 | **Hijacking** | 208802 | 208802 | 0 |
| 3 | **Advertising** | 1157 | 1157 | 0 |
| 4 | **OpenAI** | 27 | 27 | 0 |
| 5 | **Claude** | 21 | 21 | 0 |
| 6 | **Grok** | 5 | 5 | 0 |
| 7 | **Google** | 7610 | 820 | 6790 |
| 8 | **Microsoft** | 636 | 636 | 0 |
| 9 | **Twitter** | 43 | 22 | 21 |
| 10 | **Apple** | 1426 | 1426 | 0 |
| 11 | **HKMTMedia** | 19 | 19 | 0 |
| 12 | **GlobalMedia** | 447 | 324 | 123 |
| 13 | **Global** | 24867 | 23945 | 922 |
| 14 | **China** | 116859 | 111432 | 5427 |
