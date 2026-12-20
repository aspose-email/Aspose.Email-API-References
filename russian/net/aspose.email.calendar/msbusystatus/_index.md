---
title: "Перечисление MSBusyStatus"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.MSBusyStatus. Определяет, как время события отображается в календаре, как используется в Microsoft Outlook и Exchange свойством XMICROSOFTCDOBUSYSTATUS."
type: docs
weight: 590
url: /ru/net/aspose.email.calendar/msbusystatus/
---
## MSBusyStatus enumeration

Определяет, как время события отображается в календаре, как используется в Microsoft Outlook и Exchange (свойство X-MICROSOFT-CDO-BUSYSTATUS).

```csharp
public enum MSBusyStatus
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| NotDefined | `-1` | Состояние не установлено. Свойство X-MICROSOFT-CDO-BUSYSTATUS не записано. |
| Free | `0` | Время отображается как свободное. Период остаётся доступным для других встреч. |
| Tentative | `1` | Время отображается как предварительное. Период имеет условное обязательство, которое может измениться. |
| Busy | `2` | Время отображается как занятое. Период занят, и другие встречи не должны планироваться в это время. |
| Oof | `3` | Время отображается как вне офиса. Пользователь отсутствует и недоступен в течение этого периода. |
| WorkingElsewhere | `4` | Время отображается как работа в другом месте. Пользователь работает, но не в обычном месте. |

## Замечания

Это значение управляет доступностью, которую другие пользователи видят для периода события при просмотре информации о свободном/занятом времени, например при планировании встречи.

Это описывает, как владелец календаря отображает время. Чтобы предложить, как участники должны отображать время встречи, организатор использует [`MSIntendedStatus`](../msintendedstatus/) вместо этого. Чтобы описать состояние самого события, используйте [`AppointmentStatus`](../appointmentstatus/).

## Примеры

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.MicrosoftBusyStatus = MSBusyStatus.Busy;
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


