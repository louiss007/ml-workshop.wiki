本文主要介绍GBDT相关的相关数学原理及其两种数学推导。另外，介绍一下市面上GBDT一些主流的实现，包括xgboost，lightgbm等
- [Ensemble Method简介](#Ensemble-Method简介)
  * [bagging](#bagging)
  * [boosting](#boosting)
  * [stacking](#stacking)
- [GBDT数学原理](#GBDT数学原理)
  * [GBDT第一种推导](#GBDT第一种推导)
  * [GBDT第二种推导](#GBDT第二种推导)
  * [GBDT算法流程一](#GBDT算法流程一)
  * [GBDT算法流程二](#GBDT算法流程二)
- [GBDT主流实现](#GBDT主流实现)
  * [xgboost](#xgboost)
  * [lightgbm](#lightgbm)
  * [catboost](#catboost)
- [GBDT主要应用](#GBDT主要应用)
  * [点击率预估](#点击率预估)
  * [回归分析](#回归分析)

---
## Ensemble Method简介
### bagging
### boosting
### stacking
## GBDT数学原理
由于GBDT既可以用于回归问题，也可以用于分类问题。那么基于回归和分类两种问题对应着不同的损失函数，我们自然有两种方式对GBDT进行推导。一种方法是基于最小二乘损失函数(或者称为平方损失)进行推导，将其看作回归问题来解决；另一种方法是基于指数损失进行推导，将其当作分类问题来处理。两种推导过程详细解答如下：
### GBDT第一种推导
### GBDT第二种推导
### GBDT算法流程一
### GBDT算法流程二
## GBDT主流实现
### xgboost
### lightgbm
### catboost
## GBDT主要应用
### 点击率预估
### 回归分析


