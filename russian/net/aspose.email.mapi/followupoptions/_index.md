---
title: "Класс FollowUpOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.FollowUpOptions. Параметры последующего действия сообщения: флаг, даты, напоминание, категории и кнопки голосования."
type: docs
weight: 16720
url: /ru/net/aspose.email.mapi/followupoptions/
---
## FollowUpOptions class

Настройки последующего действия сообщения: флаг, даты, напоминание, категории и кнопки голосования.

```csharp
public sealed class FollowUpOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FollowUpOptions](followupoptions/#constructor)() | Инициализирует новый экземпляр класса `FollowUpOptions`. |
| [FollowUpOptions](followupoptions/#constructor_1)(string) | Инициализирует новый экземпляр класса `FollowUpOptions` с запрошенным действием. |
| [FollowUpOptions](followupoptions/#constructor_2)(string, DateTime, DateTime) | Инициализирует новый экземпляр класса `FollowUpOptions` с запрошенным действием и его датами. |
| [FollowUpOptions](followupoptions/#constructor_3)(string, DateTime, DateTime, DateTime) | Инициализирует новый экземпляр класса `FollowUpOptions` с запрошенным действием, его датами и напоминанием. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Categories](../../aspose.email.mapi/followupoptions/categories/) { get; set; } | Получает или задаёт категории, разделённые точкой с запятой (`;`). |
| [CodePage](../../aspose.email.mapi/followupoptions/codepage/) { get; set; } | Получает или задаёт кодовую страницу, используемую для кодирования строк параметров в ANSI‑сообщении. |
| [DueDate](../../aspose.email.mapi/followupoptions/duedate/) { get; set; } | Получает или задает дату, к которой необходимо выполнить последующее действие. |
| [FlagRequest](../../aspose.email.mapi/followupoptions/flagrequest/) { get; set; } | Получает или задает требуемое действие, которое Outlook отображает с флажком, например `Follow up`. |
| [IsCompleted](../../aspose.email.mapi/followupoptions/iscompleted/) { get; } | Получает значение, указывающее, помечен ли флажок как выполненный. |
| [RecipientsFlagRequest](../../aspose.email.mapi/followupoptions/recipientsflagrequest/) { get; set; } | Получает или задает требуемое действие, которое получатели сообщения видят вместе с флажком. |
| [RecipientsReminderTime](../../aspose.email.mapi/followupoptions/recipientsremindertime/) { get; set; } | Получает или задает дату и время, когда получатели сообщения получают напоминание. |
| [ReminderTime](../../aspose.email.mapi/followupoptions/remindertime/) { get; set; } | Получает или задает дату и время напоминания. |
| [StartDate](../../aspose.email.mapi/followupoptions/startdate/) { get; set; } | Получает или задает дату начала последующего действия. |
| [VotingButtons](../../aspose.email.mapi/followupoptions/votingbuttons/) { get; set; } | Получает или задает тексты кнопок голосования, разделённые точками с запятой (`;`). |

## Замечания

Создайте экземпляр и передайте его в [`SetOptions`](../followupmanager/setoptions/), либо прочитайте настройки сообщения с помощью [`GetOptions`](../followupmanager/getoptions/).

## Примеры

В следующем примере показано, как использовать FollowUpOptions для настройки параметров последующего действия сообщения.

[C#]

```csharp
// Создать параметры последующего действия с запросом флага
var options = new FollowUpOptions("Follow up on this message")
{
    StartDate = DateTime.Now,
    DueDate = DateTime.Now.AddDays(7),
    ReminderTime = DateTime.Now.AddHours(1),
    Categories = "Important;Work",
    VotingButtons = "Approve;Reject;More Information"
};

// Отметить как выполненное
options.MarkAsCompleted(true);

// Применить параметры к объекту MapiMessage
MapiMessage message = MapiMessage.FromFile("message.msg");
FollowUpManager.SetOptions(message, options);

// Сохранить сообщение с настройками последующего действия
message.Save("message_with_options.msg", SaveOptions.DefaultMsgUnicode);
```

[Visual Basic]

```csharp
' Create follow-up options with flag request
Dim options As New FollowUpOptions("Follow up on this message") With {
    .StartDate = DateTime.Now,
    .DueDate = DateTime.Now.AddDays(7),
    .ReminderTime = DateTime.Now.AddHours(1),
    .Categories = "Important;Work",
    .VotingButtons = "Approve;Reject;More Information"
}

' Mark as completed
options.MarkAsCompleted(True)

' Apply options to a MapiMessage
Dim message As MapiMessage = MapiMessage.FromFile("message.msg")
FollowUpManager.SetOptions(message, options)

' Save the message with follow-up settings
message.Save("message_with_options.msg", SaveOptions.DefaultMsgUnicode)
```

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


