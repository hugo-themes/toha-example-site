---
title: "資料庫併發搶票與 ACID 交易鎖定"
date: 2026-12-21
categories: ["軟體工程", "Software"]
access: public
description: ""
summary_points:
  - "將一完整操作包裹成資料庫交易"
  - "「原子性」意旨全有全無律"
  - "「一致性」意旨符合邏輯與規範"
  - "「隔離性」意旨避免併發操作干擾"
  - "「持久性」意旨提交後永久生效"
  - "藉由排他鎖徹底避免併發干擾"
---