---
title: Class AppointmentCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentCollection class. A collection of Appointment objects that can be manipulated as a single unit
type: docs
weight: 440
url: /net/aspose.email.calendar/appointmentcollection/
---
## AppointmentCollection class

A collection of [`Appointment`](../appointment/) objects that can be manipulated as a single unit.

```csharp
public class AppointmentCollection : List<Appointment>
```

## Constructors

| Name | Description |
| --- | --- |
| [AppointmentCollection](appointmentcollection/#constructor)() | Initializes a new, empty instance of the `AppointmentCollection` class. |
| [AppointmentCollection](appointmentcollection/#constructor_1)(IEnumerable&lt;Appointment&gt;) | Initializes a new instance of the `AppointmentCollection` class that contains the specified appointments. |

## Methods

| Name | Description |
| --- | --- |
| [implicit operator](../../aspose.email.calendar/appointmentcollection/op_implicit/) | Converts an array of appointments to an `AppointmentCollection`. |

## Remarks

This collection class provides a strongly-typed list of appointments that can be used to manage multiple appointment objects together. It supports standard collection operations such as adding, removing, and iterating through appointments.

Use this collection when working with multiple appointments or when binding appointment data to UI controls.

## Examples

[C#]

```csharp
var collection = new AppointmentCollection();

// Add appointments to the collection
var app1 = new Appointment("Meeting 1", new DateTime(2026, 10, 31, 9, 0, 0), 
    new DateTime(2026, 10, 31, 10, 0, 0), organizer, attendees);
collection.Add(app1);

var app2 = new Appointment("Meeting 2", new DateTime(2026, 10, 31, 11, 0, 0), 
    new DateTime(2026, 10, 31, 12, 0, 0), organizer, attendees);
collection.Add(app2);

// Iterate through appointments
foreach (var app in collection)
{
    Console.WriteLine(app.Summary);
}
```

### See Also

* class [Appointment](../appointment/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


