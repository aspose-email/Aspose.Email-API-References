---
title: "Класс MessageInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Storage.Pst.MessageInfo. Сводная информация о сообщении в PST, такой как тема, получатели и класс сообщения, доступная без загрузки всего сообщения"
type: docs
weight: 19330
url: /ru/net/aspose.email.storage.pst/messageinfo/
---
## MessageInfo class

Сводная информация о сообщении в PST, такая как тема, получатели и класс сообщения, доступна без загрузки всего сообщения.

```csharp
public sealed class MessageInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MessageInfo](messageinfo/)() | Инициализирует новый экземпляр класса `MessageInfo`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [DisplayCC](../../aspose.email.storage.pst/messageinfo/displaycc/) { get; } | Получает отображаемые имена получателей Cc, как показано в строке Cc. |
| [DisplayTo](../../aspose.email.storage.pst/messageinfo/displayto/) { get; } | Получает отображаемые имена получателей To, как показано в строке To. |
| [EntryId](../../aspose.email.storage.pst/messageinfo/entryid/) { get; } | Получает идентификатор записи сообщения, который идентифицирует его в PST. |
| [EntryIdString](../../aspose.email.storage.pst/messageinfo/entryidstring/) { get; } | Получает идентификатор записи сообщения в виде строки. |
| [Importance](../../aspose.email.storage.pst/messageinfo/importance/) { get; } | Получает важность сообщения. |
| [MessageClass](../../aspose.email.storage.pst/messageinfo/messageclass/) { get; } | Получает класс сообщения, который определяет тип элемента, например `IPM.Note` для электронной почты или `IPM.Contact` для контакта. |
| [Properties](../../aspose.email.storage.pst/messageinfo/properties/) { get; } | Получает свойства MAPI сообщения, которые читаются вместе со списком сообщений. |
| [SenderRepresentativeName](../../aspose.email.storage.pst/messageinfo/senderrepresentativename/) { get; } | Получает отображаемое имя пользователя, от имени которого было отправлено сообщение (свойство PR_SENT_REPRESENTING_NAME). |
| [Sensitivity](../../aspose.email.storage.pst/messageinfo/sensitivity/) { get; } | Получает чувствительность сообщения. |
| [Subject](../../aspose.email.storage.pst/messageinfo/subject/) { get; } | Получает тему сообщения. |

## Замечания

Используйте `PersonalStorage.ExtractMessage` для загрузки полного сообщения вместе с его телом и вложениями.

### См. также

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


