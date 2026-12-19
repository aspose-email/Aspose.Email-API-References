---
title: "Aspose::Email::Metered класс"
linktitle: "Metered"
articleTitle: "Metered"
second_title: "Aspose.Email for C++"
description: "Предоставляет методы для установки измеряемого ключа."
type: docs
weight: 10
url: /ru/cpp/aspose.email/metered/
---

## Metered class

Предоставляет методы для установки измеряемого ключа.

В этом примере будет предпринята попытка установить публичный и приватный ключ Metered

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

<java> файл jar компонента:

```cpp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

</java>

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Metered](./metered/) | Инициализирует новый экземпляр этого класса. |

## Методы

| Имя | Описание |
| --- | --- |
| [get_IsBillingServiceRun](./get_isbillingservicerun/) |  |
| [GetConsumptionCredit](./getconsumptioncredit/) | Получает кредит потребления |
| [GetConsumptionQuantity](./getconsumptionquantity/) | Получает размер файла потребления |
| [GetProductName](./getproductname/) |  |
| [IncreaseCredit](./increasecredit/) | Увеличивает кредит. |
| [IsMeteredLicensed](./ismeteredlicensed/) | Проверьте, лицензирована ли измеряемая лицензия |
| [IsPluginLicensed](./ispluginlicensed/) |  |
| [SetConsumption](./setconsumption/) | Устанавливает потребление данных. |
| [SetMeteredKey](./setmeteredkey/) | Устанавливает публичный и приватный ключ измеряемой лицензии. Если вы приобрели измеряемую лицензию, при запуске приложения этот API должен быть вызван; обычно этого достаточно. Однако, если постоянно не удаётся загрузить данные о потреблении и проходит более 24 часов, лицензия будет переведена в статус оценки; чтобы избежать такой ситуации, следует регулярно проверять статус лицензии, и если он находится в статусе оценки, вызвать этот API снова. |

