---
title: "Класс FollowUpManager"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Mapi.FollowUpManager класс. Управляет флагами последующего действия, напоминаниями, категориями и кнопками голосования сообщения Outlook"
type: docs
weight: 16710
url: /ru/net/aspose.email.mapi/followupmanager/
---
## FollowUpManager class

Управляет флагами последующего действия, напоминаниями, категориями и кнопками голосования сообщения в Outlook.

```csharp
public static class FollowUpManager
```

## Методы

| Имя | Описание |
| --- | --- |
| static [AddCategory](../../aspose.email.mapi/followupmanager/addcategory/)(MapiMessageItemBase, string) | Добавляет категорию к сообщению. |
| static [AddVotingButton](../../aspose.email.mapi/followupmanager/addvotingbutton/)(MapiMessageItemBase, string) | Добавляет кнопку голосования к сообщению. |
| static [ClearCategories](../../aspose.email.mapi/followupmanager/clearcategories/)(MapiMessageItemBase) | Удаляет все категории из сообщения. |
| static [ClearFlag](../../aspose.email.mapi/followupmanager/clearflag/)(MapiMessageItemBase) | Удаляет флаг последующего действия и напоминание из сообщения. |
| static [ClearVotingButtons](../../aspose.email.mapi/followupmanager/clearvotingbuttons/)(MapiMessageItemBase) | Удаляет все кнопки голосования из сообщения. |
| static [GetCategories](../../aspose.email.mapi/followupmanager/getcategories/)(MapiMessageItemBase) | Получает категории сообщения. |
| static [GetOptions](../../aspose.email.mapi/followupmanager/getoptions/)(MapiMessageItemBase) | Получает флаг последующего действия, напоминание, категории и кнопки голосования сообщения. |
| static [GetReactions](../../aspose.email.mapi/followupmanager/getreactions/)(MapiMessageItemBase) | Получает реакции (лайк, сердце и т.д.), которые пользователи оставили к сообщению. |
| static [GetVotingButtons](../../aspose.email.mapi/followupmanager/getvotingbuttons/)(MapiMessageItemBase) | Получает кнопки голосования сообщения. |
| static [MarkAsCompleted](../../aspose.email.mapi/followupmanager/markascompleted/)(MapiMessageItemBase) | Помечает флаг последующего действия сообщения как выполненный. |
| static [RemoveCategory](../../aspose.email.mapi/followupmanager/removecategory/)(MapiMessageItemBase, string) | Удаляет категорию из сообщения. |
| static [RemoveVotingButton](../../aspose.email.mapi/followupmanager/removevotingbutton/)(MapiMessageItemBase, string) | Удаляет кнопку голосования из сообщения. |
| static [SetFlag](../../aspose.email.mapi/followupmanager/setflag/#setflag)(MapiMessageItemBase, string) | Устанавливает флаг последующего действия в сообщении. |
| static [SetFlag](../../aspose.email.mapi/followupmanager/setflag/#setflag_1)(MapiMessageItemBase, string, DateTime, DateTime) | Устанавливает флаг последующего действия с датой начала и датой завершения в сообщении. |
| static [SetFlagForRecipients](../../aspose.email.mapi/followupmanager/setflagforrecipients/#setflagforrecipients)(MapiMessageItemBase, string) | Устанавливает флаг в черновике сообщения, который напоминает получателям о необходимости последующего действия. |
| static [SetFlagForRecipients](../../aspose.email.mapi/followupmanager/setflagforrecipients/#setflagforrecipients_1)(MapiMessageItemBase, string, DateTime) | Устанавливает флаг с напоминанием в черновике сообщения, который напоминает получателям о необходимости последующего действия. |
| static [SetOptions](../../aspose.email.mapi/followupmanager/setoptions/)(MapiMessageItemBase, FollowUpOptions) | Устанавливает флаг последующего действия, напоминание, категории и кнопки голосования сообщения одним вызовом. |

## Замечания

Методы работают с любым [`MapiMessageItemBase`](../mapimessageitembase/) — будь то [`MapiMessage`](../mapimessage/), [`MapiContact`](../mapicontact/), [`MapiTask`](../mapitask/) и т.д. — и записывают те же свойства MAPI, которые использует Outlook, поэтому результат отображается в Outlook так, как будто он был установлен там.

* follow-up flags: [`SetFlag`](./setflag/), [`SetFlagForRecipients`](./setflagforrecipients/), [`MarkAsCompleted`](./markascompleted/), [`ClearFlag`](./clearflag/); * several settings at once: [`SetOptions`](./setoptions/) and [`GetOptions`](./getoptions/) with [`FollowUpOptions`](../followupoptions/); * categories: [`AddCategory`](./addcategory/), [`RemoveCategory`](./removecategory/), [`GetCategories`](./getcategories/), [`ClearCategories`](./clearcategories/); * voting buttons: [`AddVotingButton`](./addvotingbutton/), [`RemoveVotingButton`](./removevotingbutton/), [`GetVotingButtons`](./getvotingbuttons/), [`ClearVotingButtons`](./clearvotingbuttons/); * reactions: [`GetReactions`](./getreactions/).

## Примеры

В следующем примере показано, как использовать FollowUpManager для добавления флагов последующего действия и категорий в сообщение MAPI.

[C#]

```csharp
// Создайте MapiMessage из MailMessage
MailMessage mailMessage = MailMessage.Load("message.eml");
MapiMessage mapiMessage = MapiMessage.FromMailMessage(mailMessage);

// Установите флаг последующего действия
FollowUpManager.SetFlag(mapiMessage, "This is a follow-up message");

// Установите категории
FollowUpManager.SetCategory(mapiMessage, "Important");
FollowUpManager.SetCategory(mapiMessage, "Work");

// Отметить как выполненное
FollowUpManager.MarkAsComplete(mapiMessage);

// Сохраните сообщение с информацией о последующем действии
mapiMessage.Save("message_with_flag.msg", SaveOptions.DefaultMsgUnicode);
```

[Visual Basic]

```csharp
' Create a MapiMessage from MailMessage
Dim mailMessage As MailMessage = MailMessage.Load("message.eml")
Dim mapiMessage As MapiMessage = MapiMessage.FromMailMessage(mailMessage)

' Set a follow-up flag
FollowUpManager.SetFlag(mapiMessage, "This is a follow-up message")

' Set categories
FollowUpManager.SetCategory(mapiMessage, "Important")
FollowUpManager.SetCategory(mapiMessage, "Work")

' Mark as complete
FollowUpManager.MarkAsComplete(mapiMessage)

' Save the message with follow-up information
mapiMessage.Save("message_with_flag.msg", SaveOptions.DefaultMsgUnicode)
```

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


