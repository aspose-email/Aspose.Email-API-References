---
title: "Класс Metered"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Metered. Лицензирует продукт с помощью ключа с оплатой за использование и сообщает о потреблении."
type: docs
weight: 18060
url: /ru/net/aspose.email/metered/
---
## Metered class

Лицензирует продукт с помощью измеряемого (pay-per-use) ключа и сообщает о потреблении.

```csharp
public class Metered
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Metered](metered/)() | Инициализирует новый экземпляр класса `Metered`. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [IsBillingServiceRun](../../aspose.email/metered/isbillingservicerun/) { get; } | Получает значение, указывающее, запущена ли сервис биллинга с оплатой за использование. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetBillingStatus](../../aspose.email/metered/getbillingstatus/)() | Проверяет, доступен ли сервис биллинга. |
| [GetProductName](../../aspose.email/metered/getproductname/)() | Получает имя продукта, для которого предназначена измеряемая лицензия. |
| [SetMeteredKey](../../aspose.email/metered/setmeteredkey/)(string, string) | Активирует измеряемую лицензию с помощью публичного и приватного ключей. |
| static [GetConsumptionCredit](../../aspose.email/metered/getconsumptioncredit/)() | Получает количество использованных кредитов. |
| static [GetConsumptionQuantity](../../aspose.email/metered/getconsumptionquantity/)() | Получает объём данных, обработанных по измеряемой лицензии. |
| static [IsMeteredLicensed](../../aspose.email/metered/ismeteredlicensed/)() | Получает значение, указывающее, активна ли измеряемая лицензия. |

## Примеры

В этом примере будет предпринята попытка установить публичный и приватный ключ измеряемой лицензии

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

файл jar компонента:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


