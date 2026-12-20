---
title: "Класс CustomerEvent"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.CustomerEvent. Представляет личное событие контакта, например день рождения или годовщину свадьбы."
type: docs
weight: 18340
url: /ru/net/aspose.email.personalinfo/customerevent/
---
## CustomerEvent class

Представляет личное событие контакта, например день рождения или годовщину свадьбы.

```csharp
public class CustomerEvent : IComparable<CustomerEvent>, IEquatable<CustomerEvent>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [CustomerEvent](customerevent/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Category](../../aspose.email.personalinfo/customerevent/category/) { get; set; } | Получает или задает категорию события. |
| [Date](../../aspose.email.personalinfo/customerevent/date/) { get; set; } | Получает или задает дату и время события. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/customerevent/compareto/)(CustomerEvent) | Сравнивает текущий экземпляр с другим объектом того же типа и возвращает целое число, указывающее, предшествует ли текущий экземпляр, следует за ним или находится в той же позиции в порядке сортировки, что и другой объект. |
| [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals)(CustomerEvent) | Определяет, равен ли указанный событие текущему. |
| override [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals_2)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals_1)(CustomerEvent, CustomerEvent) | Определяет, считаются ли указанные события равными. |
| override [GetHashCode](../../aspose.email.personalinfo/customerevent/gethashcode/#gethashcode)() | Возвращает хеш-код для этого объекта. |
| [GetHashCode](../../aspose.email.personalinfo/customerevent/gethashcode/#gethashcode_1)(CustomerEvent) | Возвращает хеш‑код для указанного события. |
| override [ToString](../../aspose.email.personalinfo/customerevent/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/customerevent/op_equality/) | Определяет, равны ли указанные события. |
| [operator !=](../../aspose.email.personalinfo/customerevent/op_inequality/) | Определяет, не равны ли указанные события. |

## Замечания

Событие связывает дату с [`EventCategory`](../eventcategory/), указывающим, что представляет эта дата. События контакта хранятся в [`Events`](../contact/events/), где также напрямую доступны день рождения и годовщина свадьбы.

События сравниваются и сортируются по дате, поэтому их список можно упорядочить хронологически.

## Примеры

[C#]

```csharp
var contact = new Contact();

contact.Events.Add(new CustomerEvent
{
    Category = EventCategory.Birthday,
    Date = new DateTime(1980, 5, 17)
});

contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("Graduation"),
    Date = new DateTime(2003, 6, 20)
});
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


