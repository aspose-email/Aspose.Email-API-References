---
title: "Класс MapiRecipientCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Mapi.MapiRecipientCollection класс. Получатели элемента Outlook"
type: docs
weight: 17590
url: /ru/net/aspose.email.mapi/mapirecipientcollection/
---
## MapiRecipientCollection class

Получатели элемента Outlook.

```csharp
public class MapiRecipientCollection : Collection<MapiRecipient>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiRecipientCollection](mapirecipientcollection/)() | Инициализирует новый экземпляр класса `MapiRecipientCollection`. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.mapi/mapirecipientcollection/add/#add_2)(MapiRecipient) | Добавляет существующего получателя в конец коллекции. |
| [Add](../../aspose.email.mapi/mapirecipientcollection/add/#add)(string, string, MapiRecipientType) | Добавляет получателя. |
| [Add](../../aspose.email.mapi/mapirecipientcollection/add/#add_1)(string, string, string, MapiRecipientType) | Добавляет получателя с адресом указанного типа. |
| [Insert](../../aspose.email.mapi/mapirecipientcollection/insert/#insert)(int, MapiRecipient) | Вставляет получателя в указанную позицию. |

## Примеры

В этом примере добавляются получатели To, CC и BCC к сообщению.

[C#]

```csharp
using (var msg = new MapiMessage("from@domain.com", "to@domain.com", "Report", "The report is attached."))
{
    msg.Recipients.Add("cc@domain.com", "Copy Recipient", MapiRecipientType.MAPI_CC);
    msg.Recipients.Add("bcc@domain.com", "Hidden Recipient", MapiRecipientType.MAPI_BCC);

    foreach (MapiRecipient recipient in msg.Recipients)
    {
        Console.WriteLine($"{recipient.RecipientType}: {recipient.DisplayName} <{recipient.EmailAddress}>");
    }

    msg.Save("report.msg");
}
```

[Visual Basic]

```csharp
Using msg = New MapiMessage("from@domain.com", "to@domain.com", "Report", "The report is attached.")
    msg.Recipients.Add("cc@domain.com", "Copy Recipient", MapiRecipientType.MAPI_CC)
    msg.Recipients.Add("bcc@domain.com", "Hidden Recipient", MapiRecipientType.MAPI_BCC)

    For Each recipient As MapiRecipient In msg.Recipients
        Console.WriteLine($"{recipient.RecipientType}: {recipient.DisplayName} <{recipient.EmailAddress}>")
    Next

    msg.Save("report.msg")
End Using
```

### См. также

* class [MapiRecipient](../mapirecipient/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


