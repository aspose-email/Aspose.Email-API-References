---
title: "Appointment.MSProperties"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает специфические для Microsoft свойства события, имена которых начинаются с XMICROSOFT, упорядоченные по имени свойства."
type: docs
weight: 190
url: /ru/net/aspose.email.calendar/appointment/msproperties/
---
## Appointment.MSProperties property

Получает свойства события, специфичные для Microsoft (те, названия которых начинаются с X-MICROSOFT), в виде словаря, где ключом является имя свойства.

```csharp
public Dictionary<string, string> MSProperties { get; }
```

### Property Value

Словарь, где ключи — имена свойств, например "X-MICROSOFT-CDO-ALLDAYEVENT", а значения — необработанные значения свойств, считанные из календаря.

## Замечания

Свойства, которые имеют аналог в этом классе, такие как [`MicrosoftBusyStatus`](../microsoftbusystatus/) и [`MicrosoftImportance`](../microsoftimportance/), проще читать и записывать через эти члены. Используйте этот словарь для расширений, у которых их нет.

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


