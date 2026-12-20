---
title: "InstantMessengerList.Item"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство InstantMessengerList. Получает или задает адрес мгновенного мессенджера контакта для указанной категории"
type: docs
weight: 70
url: /ru/net/aspose.email.personalinfo/instantmessengerlist/item/
---
## InstantMessengerList indexer (1 of 2)

Получает или задает адрес мгновенного мессенджера контакта для указанной категории.

```csharp
public string this[InstantMessengerCategory category] { get; set; }
```

| Параметр | Описание |
| --- | --- |
| категория | Сервис обмена сообщениями, для которого читается или записывается адрес. |

### Property Value

Адрес предпочтительной записи в этой категории, или `null`, если у контакта её нет.

## Замечания

Используйте этот индексатор для сервиса, у которого нет собственного удобного свойства, включая пользовательский. Установка добавляет новую предпочтительную запись [`InstantMessengerAddress`](../../instantmessengeraddress/) этой категории в список.

## Примеры

[C#]

```csharp
contact.InstantMessengers[new InstantMessengerCategory("Matrix")] = "@john_doe:matrix.org";
```

### См. также

* class [InstantMessengerCategory](../../instantmessengercategory/)
* class [InstantMessengerList](../)
* namespace [Aspose.Email.PersonalInfo](../../instantmessengerlist/)
* assembly [Aspose.Email](../../../)

---

## InstantMessengerList indexer (2 of 2)

Получает или задает элемент по указанному индексу.

```csharp
public InstantMessengerAddress this[int index] { get; set; }
```

| Параметр | Описание |
| --- | --- |
| индекс | Нулевой индекс элемента для получения или установки. |

### Возвращаемое значение

Элемент по указанному индексу.

### См. также

* class [InstantMessengerAddress](../../instantmessengeraddress/)
* class [InstantMessengerList](../)
* namespace [Aspose.Email.PersonalInfo](../../instantmessengerlist/)
* assembly [Aspose.Email](../../../)


