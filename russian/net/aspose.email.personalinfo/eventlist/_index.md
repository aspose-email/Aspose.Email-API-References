---
title: "Класс EventList"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.EventList. Коллекция объектов CustomerEvent для контакта"
type: docs
weight: 18390
url: /ru/net/aspose.email.personalinfo/eventlist/
---
## EventList class

Коллекция объектов [`CustomerEvent`](../customerevent/) для контакта.

```csharp
public class EventList : IList<CustomerEvent>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EventList](eventlist/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Anniversary](../../aspose.email.personalinfo/eventlist/anniversary/) { get; set; } | Получает или задаёт дату свадьбы контакта. |
| [Birthday](../../aspose.email.personalinfo/eventlist/birthday/) { get; set; } | Получает или задаёт дату рождения контакта. |
| [Count](../../aspose.email.personalinfo/eventlist/count/) { get; } | Получает количество элементов, содержащихся в ICollection. |
| [IsReadOnly](../../aspose.email.personalinfo/eventlist/isreadonly/) { get; } | Получает значение, указывающее, является ли список только для чтения. |
| [Item](../../aspose.email.personalinfo/eventlist/item/) { get; set; } | Получает или задает элемент по указанному индексу. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.personalinfo/eventlist/add/)(CustomerEvent) | Добавляет событие в конец списка. |
| [Clear](../../aspose.email.personalinfo/eventlist/clear/)() | Удаляет все элементы из списка. |
| [Contains](../../aspose.email.personalinfo/eventlist/contains/)(CustomerEvent) | Определяет, содержит ли список конкретное значение. |
| [CopyTo](../../aspose.email.personalinfo/eventlist/copyto/)(CustomerEvent[], int) | Копирует элементы в массив, начиная с определенного индекса массива. |
| [GetEnumerator](../../aspose.email.personalinfo/eventlist/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| [IndexOf](../../aspose.email.personalinfo/eventlist/indexof/)(CustomerEvent) | Определяет индекс конкретного элемента в списке. |
| [Insert](../../aspose.email.personalinfo/eventlist/insert/)(int, CustomerEvent) | Вставляет элемент в список по указанному индексу. |
| [Remove](../../aspose.email.personalinfo/eventlist/remove/)(CustomerEvent) | Удаляет первое вхождение указанного события из списка. |
| [RemoveAt](../../aspose.email.personalinfo/eventlist/removeat/)(int) | Удаляет элемент списка по указанному индексу. |

## Замечания

Этот класс предоставляет строго типизированный список личных событий с удобными свойствами для двух самых распространённых — [`Birthday`](./birthday/) и [`Anniversary`](./anniversary/). Любой другой тип события добавляется как [`CustomerEvent`](../customerevent/) с собственной категорией.

Используйте [`Events`](../contact/events/) для доступа к событиям контакта.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Установите день рождения и годовщину свадьбы
contact.Events.Birthday = new DateTime(1980, 5, 17);
contact.Events.Anniversary = new DateTime(2005, 8, 2);

// Добавить событие пользовательского типа
contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("Graduation"),
    Date = new DateTime(2003, 6, 20)
});
```

### См. также

* class [CustomerEvent](../customerevent/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


