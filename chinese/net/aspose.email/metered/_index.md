---
title: "类 Metered"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Metered 类。使用计量按使用付费密钥对产品进行授权并报告消耗情况"
type: docs
weight: 18060
url: /zh/net/aspose.email/metered/
---
## Metered class

使用计量（按使用付费）密钥对产品进行授权并报告使用情况。

```csharp
public class Metered
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Metered](metered/)() | 初始化 `Metered` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [IsBillingServiceRun](../../aspose.email/metered/isbillingservicerun/) { get; } | 获取一个值，指示计量计费服务是否正在运行。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetBillingStatus](../../aspose.email/metered/getbillingstatus/)() | 检查计费服务是否可用。 |
| [GetProductName](../../aspose.email/metered/getproductname/)() | 获取计量许可证对应的产品名称。 |
| [SetMeteredKey](../../aspose.email/metered/setmeteredkey/)(string, string) | 使用公钥和私钥激活计量许可证。 |
| static [GetConsumptionCredit](../../aspose.email/metered/getconsumptioncredit/)() | 获取已消耗的积分数量。 |
| static [GetConsumptionQuantity](../../aspose.email/metered/getconsumptionquantity/)() | 获取在计量许可证下处理的数据量。 |
| static [IsMeteredLicensed](../../aspose.email/metered/ismeteredlicensed/)() | 获取一个值，指示计量许可证是否处于激活状态。 |

## 示例

在此示例中，将尝试设置计量的公钥和私钥

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

组件 jar 文件：

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


