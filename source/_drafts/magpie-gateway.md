---
title: 汤臣一品AI网关的接入指南
date: 2026-12-9
---
【宿舍自建网关 · 使用公告】

一、接入信息

外网地址：http://api.tq4me.cn/v1
API Key：请从微信呼叫我索取
二、可用模型

▍路由组

智能路由 · routing group — group/smart（1M）
DeepSeek V4.1 Flash · routing group — auto/deepseek-v4.1-flash（1M）
Hy4 flash · routing group — auto/hy4flash-free（免费）
MiniMax-M4 · routing group — auto/minimax-m4（1M）
▍月之暗面
5. Kimi-K3.1-Pro · WBM — wbm/kimi-k3.1-pro（1.0M）

▍智谱
6. GLM-5.4 · WBM — wbm/glm-5.4（1M）

▍其他
7. Hy4 · WBM — wbm/hy4std
8. spark-x2.6 · 讯飞星火 — mas-api-cn-huabei-1-xf-yun/spark-x2.6（1M）

三、使用须知

智能路由基于意图识别实现多模型协作，可降低任务成本。
路由策略对推理强度较敏感，请按需选择强度，节约 token。