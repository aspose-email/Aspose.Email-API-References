---
title: "Aspose::Email::Metered 类"
linktitle: "Metered"
articleTitle: "Metered"
second_title: "Aspose.Email for C++"
description: "提供设置计量密钥的方法。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/metered/
---

## Metered class

提供设置计量密钥的方法。

在此示例中，将尝试设置计量公共密钥和私钥

<ms>

```cpp
[C#]
@verbatim 
Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");
 
 
[Visual Basic]
 
Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
@endverbatim
```

</ms>

<java> 组件 jar 文件：

```cpp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

</java>

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Metered](./metered/) | 初始化此类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_IsBillingServiceRun](./get_isbillingservicerun/) |  |
| [GetConsumptionCredit](./getconsumptioncredit/) | 获取消耗积分 |
| [GetConsumptionQuantity](./getconsumptionquantity/) | 获取消耗文件大小 |
| [GetProductName](./getproductname/) |  |
| [IncreaseCredit](./increasecredit/) | 增加积分。 |
| [IsMeteredLicensed](./ismeteredlicensed/) | 检查计量是否已授权 |
| [IsPluginLicensed](./ispluginlicensed/) |  |
| [SetConsumption](./setconsumption/) | 设置数据消耗。 |
| [SetMeteredKey](./setmeteredkey/) | 设置计量公共密钥和私钥。如果您购买了计量许可证，在启动应用程序时应调用此 API，通常这就足够了。然而，如果始终无法上传消耗数据且超过 24 小时，许可证将被设置为评估状态。为避免这种情况，您应定期检查许可证状态，如果是评估状态，请再次调用此 API。 |

