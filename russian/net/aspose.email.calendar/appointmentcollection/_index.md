---
title: "Класс AppointmentCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.AppointmentCollection. Коллекция объектов Appointment, которую можно обрабатывать как единое целое."
type: docs
weight: 440
url: /ru/net/aspose.email.calendar/appointmentcollection/
---
## AppointmentCollection class

Коллекция объектов [`Appointment`](../appointment/), которую можно обрабатывать как единое целое.

```csharp
public class AppointmentCollection : List<Appointment>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AppointmentCollection](appointmentcollection/#constructor)() | Инициализирует новый пустой экземпляр класса `AppointmentCollection`. |
| [AppointmentCollection](appointmentcollection/#constructor_1)(IEnumerable&lt;Appointment&gt;) | Инициализирует новый экземпляр класса `AppointmentCollection`, содержащий указанные встречи. |

## Методы

| Имя | Описание |
| --- | --- |
| [implicit operator](../../aspose.email.calendar/appointmentcollection/op_implicit/) | Преобразует массив встреч в `AppointmentCollection`. |

## Замечания

Этот класс коллекции предоставляет строго типизированный список встреч, который можно использовать для совместного управления несколькими объектами встреч. Он поддерживает стандартные операции коллекции, такие как добавление, удаление и перебор встреч.

Используйте эту коллекцию при работе с несколькими встречами или при привязке данных встреч к элементам управления UI.

## Примеры

[C#]

```csharp
var collection = new AppointmentCollection();

// Добавьте встречи в коллекцию
var app1 = new Appointment("Meeting 1", new DateTime(2026, 10, 31, 9, 0, 0), 
    new DateTime(2026, 10, 31, 10, 0, 0), organizer, attendees);
collection.Add(app1);

var app2 = new Appointment("Meeting 2", new DateTime(2026, 10, 31, 11, 0, 0), 
    new DateTime(2026, 10, 31, 12, 0, 0), organizer, attendees);
collection.Add(app2);

// Перебирайте встречи
foreach (var app in collection)
{
    Console.WriteLine(app.Summary);
}
```

### См. также

* class [Appointment](../appointment/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


