---
title: "PostalAddressList.WorkAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство PostalAddressList. Получает или задает рабочий адрес контакта."
type: docs
weight: 70
url: /ru/net/aspose.email.personalinfo/postaladdresslist/workaddress/
---
## PostalAddressList.WorkAddress property

Получает или задает рабочий адрес контакта.

```csharp
public PostalAddress WorkAddress { get; set; }
```

### Property Value

Предпочтительная запись в категории [`Work`](../../postaladdresscategory/work/), или `null`, если у контакта её нет.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Назначенное значение равно `null`. |

## Замечания

Установка этого свойства помечает назначенный адрес как предпочтительный рабочий адрес и добавляет его в список, поэтому уже существующая запись сохраняется.

### См. также

* class [PostalAddress](../../postaladdress/)
* class [PostalAddressList](../)
* namespace [Aspose.Email.PersonalInfo](../../postaladdresslist/)
* assembly [Aspose.Email](../../../)


