---
title: "Класс EventCategory"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.EventCategory. Представляет категорию личного события контакта, например День рождения, Юбилей или Custom."
type: docs
weight: 18380
url: /ru/net/aspose.email.personalinfo/eventcategory/
---
## EventCategory class

Представляет категорию для личного события контакта, например Birthday, Anniversary или Custom.

```csharp
public class EventCategory : IEquatable<EventCategory>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EventCategory](eventcategory/)(string) | Инициализирует новый экземпляр класса `EventCategory` с категорией 'Custom' и указанным описанием. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Anniversary](../../aspose.email.personalinfo/eventcategory/anniversary/) { get; } | Получает категорию свадебного юбилея контакта. |
| static [Birthday](../../aspose.email.personalinfo/eventcategory/birthday/) { get; } | Получает категорию дня рождения контакта. |
| static [Custom](../../aspose.email.personalinfo/eventcategory/custom/) { get; } | Получает категорию 'Custom' с пустым описанием. |
| [Description](../../aspose.email.personalinfo/eventcategory/description/) { get; } | Получает описание для категории 'Custom' события. |
| [Value](../../aspose.email.personalinfo/eventcategory/value/) { get; } | Получает категорию события. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/eventcategory/equals/#equals)(EventCategory) | Определяет, равна ли указанная категория текущей. |
| override [Equals](../../aspose.email.personalinfo/eventcategory/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| override [GetHashCode](../../aspose.email.personalinfo/eventcategory/gethashcode/)() | Возвращает хеш-код для этого объекта. |
| override [ToString](../../aspose.email.personalinfo/eventcategory/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/eventcategory/op_equality/) | Определяет, равны ли указанные категории. |
| [operator !=](../../aspose.email.personalinfo/eventcategory/op_inequality/) | Определяет, не равны ли указанные категории. |

## Поля

| Имя | Описание |
| --- | --- |
| const [AnniversaryValue](../../aspose.email.personalinfo/eventcategory/anniversaryvalue/) | Строковое значение для категории 'Anniversary'. |
| const [BirthdayValue](../../aspose.email.personalinfo/eventcategory/birthdayvalue/) | Строковое значение для категории 'Birthday'. |
| const [CustomValue](../../aspose.email.personalinfo/eventcategory/customvalue/) | Строковое значение категории 'Custom'. |

## Замечания

Этот класс предоставляет предопределённые значения категорий (Birthday, Anniversary) и поддерживает пользовательские категории через конструктор. Используйте свойство [`Category`](../customerevent/category/), чтобы указать категорию события в контакте.

События контакта хранятся в [`Events`](../contact/events/), который также напрямую предоставляет доступ к дню рождения и свадебному юбилею.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Добавить день рождения контакта
contact.Events.Add(new CustomerEvent
{
    Category = EventCategory.Birthday,
    Date = new DateTime(1980, 5, 17)
});

// Добавить событие пользовательского типа
contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("First working day"),
    Date = new DateTime(2015, 9, 1)
});
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


