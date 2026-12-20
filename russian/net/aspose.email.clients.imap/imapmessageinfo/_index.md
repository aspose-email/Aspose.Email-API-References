---
title: "Класс ImapMessageInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Imap.ImapMessageInfo. Представляет объект сообщения Imap"
type: docs
weight: 15180
url: /ru/net/aspose.email.clients.imap/imapmessageinfo/
---
## ImapMessageInfo class

Представляет объект сообщения Imap.

```csharp
public sealed class ImapMessageInfo : MessageInfoBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Answered](../../aspose.email.clients.imap/imapmessageinfo/answered/) { get; } | Возвращает значение, указывающее, содержит ли свойство Flags флаг Answered. |
| virtual [Bcc](../../aspose.email.clients/messageinfobase/bcc/) { get; } | Получает скрытую копию (Bcc) электронного сообщения. |
| virtual [CC](../../aspose.email.clients/messageinfobase/cc/) { get; } | Получает копию (Cc) электронного сообщения. |
| [ConversationId](../../aspose.email.clients.imap/imapmessageinfo/conversationid/) { get; } | Возвращает значение, указывающее идентификатор беседы. |
| virtual [Date](../../aspose.email.clients/messageinfobase/date/) { get; } | Дата создания указывает дату и время, когда создатель сообщения отметил, что сообщение завершено и готово к вводу в систему доставки почты. Например, это может быть момент, когда пользователь нажимает кнопку "send" или "submit" в приложении. В любом случае, она специально не предназначена для передачи времени фактической транспортировки сообщения, а отражает время, когда человек или иной создатель поместил сообщение в окончательную форму, готовую к транспортировке. (Например, пользователь портативного компьютера, не подключенный к сети, может поставить сообщение в очередь для доставки. Дата создания предназначена содержать дату и время, когда пользователь поставил сообщение в очередь, а не время, когда пользователь подключился к сети для отправки сообщения.) |
| [Deleted](../../aspose.email.clients.imap/imapmessageinfo/deleted/) { get; } | Возвращает значение, указывающее, содержит ли свойство Flags флаг Deleted. |
| [Draft](../../aspose.email.clients.imap/imapmessageinfo/draft/) { get; } | Возвращает значение, указывающее, содержит ли свойство Flags флаг Draft. |
| [ExtraParameters](../../aspose.email.clients.imap/imapmessageinfo/extraparameters/) { get; } | Возвращает дополнительные параметры сообщения. |
| [Flagged](../../aspose.email.clients.imap/imapmessageinfo/flagged/) { get; } | Возвращает значение, указывающее, содержит ли свойство Flags флаг Flagged. |
| [Flags](../../aspose.email.clients.imap/imapmessageinfo/flags/) { get; } | Возвращает флаги сообщения. |
| [From](../../aspose.email.clients/messageinfobase/from/) { get; } | Получает список авторов этого сообщения. |
| [Headers](../../aspose.email.clients/messageinfobase/headers/) { get; } | Получает заголовки электронного сообщения. |
| [InternalDate](../../aspose.email.clients.imap/imapmessageinfo/internaldate/) { get; } | Внутренняя дата и время сообщения на сервере. Это не дата и время из заголовка [RFC-2822], а дата и время, отражающие момент получения сообщения. - В случае сообщений, доставленных через [SMTP], это ДОЛЖНО быть датой и временем окончательной доставки сообщения, как определено в [SMTP]. - В случае сообщений, доставленных командой IMAP4rev1 COPY, это ДОЛЖНО быть внутренней датой и временем исходного сообщения. - В случае сообщений, доставленных командой IMAP4rev1 APPEND, это ДОЛЖНО быть датой и временем, указанными в описании команды APPEND. - Во всех остальных случаях значение определяется реализацией. |
| [IsRead](../../aspose.email.clients.imap/imapmessageinfo/isread/) { get; } | Возвращает значение, указывающее, содержит ли свойство Flags флаг Read. |
| [ListUnsubscribe](../../aspose.email.clients/messageinfobase/listunsubscribe/) { get; } | Поле List-Unsubscribe описывает команду (предпочтительно используя почту) для непосредственного отписывания пользователя (удаления его из списка). Для получения более подробной информации см. https://tools.ietf.org/html/rfc2369 |
| [MessageId](../../aspose.email.clients/messageinfobase/messageid/) { get; } | Получает идентификатор сообщения. |
| [ModificationSequence](../../aspose.email.clients.imap/imapmessageinfo/modificationsequence/) { get; } | Возвращает последовательность модификаций этого сообщения. Подробнее: https://tools.ietf.org/html/rfc7162 |
| [ParentFolder](../../aspose.email.clients.imap/imapmessageinfo/parentfolder/) { get; } | Возвращает родительскую папку сообщения |
| virtual [Properties](../../aspose.email.clients/messageinfobase/properties/) { get; } | Получает свойства MAPI. |
| [Recent](../../aspose.email.clients.imap/imapmessageinfo/recent/) { get; } | Возвращает значение, указывающее, содержит ли свойство Flags флаг Recent. |
| [ReplyTo](../../aspose.email.clients/messageinfobase/replyto/) { get; } | Получает список адресов, которые должны получать ответы на это сообщение. |
| [Sender](../../aspose.email.clients/messageinfobase/sender/) { get; } | Получает отправителя этого сообщения. |
| [SequenceNumber](../../aspose.email.clients.imap/imapmessageinfo/sequencenumber/) { get; } | Возвращает номер последовательности сообщения. |
| [Size](../../aspose.email.clients/messageinfobase/size/) { get; } | Получает размер сообщения электронной почты. |
| [Subject](../../aspose.email.clients/messageinfobase/subject/) { get; } | Получает тему сообщения электронной почты. |
| virtual [To](../../aspose.email.clients/messageinfobase/to/) { get; } | Получает получателей сообщения электронной почты. |
| [UniqueId](../../aspose.email.clients.imap/imapmessageinfo/uniqueid/) { get; } | Возвращает уникальный идентификатор сообщения. |

## Методы

| Имя | Описание |
| --- | --- |
| [ContainsKeyword](../../aspose.email.clients.imap/imapmessageinfo/containskeyword/)(string) | Возвращает значение, указывающее, содержит ли свойство Flags флаг Keyword. |
| virtual [Dispose](../../aspose.email.clients/messageinfobase/dispose/)() | Выполняет задачи, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| override [ToString](../../aspose.email.clients.imap/imapmessageinfo/tostring/)() | Возвращает строку, представляющую текущий объект. |

### См. также

* class [MessageInfoBase](../../aspose.email.clients/messageinfobase/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


