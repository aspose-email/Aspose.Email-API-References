---
title: "Класс ExchangeMessageInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Exchange.ExchangeMessageInfo. ExchangeMessageInfo представляет информацию о электронном сообщении, полученную из хранилища Exchange."
type: docs
weight: 2000
url: /ru/net/aspose.email.clients.exchange/exchangemessageinfo/
---
## ExchangeMessageInfo class

Объект ExchangeMessageInfo представляет информацию о электронном письме, полученную из хранилища Exchange.

```csharp
public abstract class ExchangeMessageInfo : MessageInfoBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [Attachments](../../aspose.email.clients.exchange/exchangemessageinfo/attachments/) { get; } | Получает вложения сообщения |
| virtual [Bcc](../../aspose.email.clients/messageinfobase/bcc/) { get; } | Получает скрытую копию (Bcc) электронного сообщения. |
| virtual [CC](../../aspose.email.clients/messageinfobase/cc/) { get; } | Получает копию (Cc) электронного сообщения. |
| virtual [Date](../../aspose.email.clients/messageinfobase/date/) { get; } | Дата создания указывает дату и время, когда создатель сообщения отметил, что сообщение завершено и готово к вводу в систему доставки почты. Например, это может быть момент, когда пользователь нажимает кнопку "send" или "submit" в приложении. В любом случае, она специально не предназначена для передачи времени фактической транспортировки сообщения, а отражает время, когда человек или иной создатель поместил сообщение в окончательную форму, готовую к транспортировке. (Например, пользователь портативного компьютера, не подключенный к сети, может поставить сообщение в очередь для доставки. Дата создания предназначена содержать дату и время, когда пользователь поставил сообщение в очередь, а не время, когда пользователь подключился к сети для отправки сообщения.) |
| [From](../../aspose.email.clients/messageinfobase/from/) { get; } | Получает список авторов этого сообщения. |
| virtual [HasAttachments](../../aspose.email.clients.exchange/exchangemessageinfo/hasattachments/) { get; } | Получает значение, указывающее, содержит ли сообщение хотя бы одно вложение. |
| [Headers](../../aspose.email.clients/messageinfobase/headers/) { get; } | Получает заголовки электронного сообщения. |
| virtual [InternalDate](../../aspose.email.clients.exchange/exchangemessageinfo/internaldate/) { get; } | Внутренняя дата и время сообщения на сервере. Это не дата и время из заголовка [RFC-2822], а дата и время, отражающие момент получения сообщения. - В случае сообщений, доставленных через [SMTP], это ДОЛЖНО быть датой и временем окончательной доставки сообщения, как определено в [SMTP]. - В случае сообщений, доставленных командой IMAP4rev1 COPY, это ДОЛЖНО быть внутренней датой и временем исходного сообщения. - В случае сообщений, доставленных командой IMAP4rev1 APPEND, это ДОЛЖНО быть датой и временем, указанными в описании команды APPEND. - Во всех остальных случаях значение определяется реализацией. |
| virtual [IsRead](../../aspose.email.clients.exchange/exchangemessageinfo/isread/) { get; } | Получает значение, указывающее, было ли сообщение прочитано. |
| [ListUnsubscribe](../../aspose.email.clients/messageinfobase/listunsubscribe/) { get; } | Поле List-Unsubscribe описывает команду (предпочтительно используя почту) для непосредственного отписывания пользователя (удаления его из списка). Для получения более подробной информации см. https://tools.ietf.org/html/rfc2369 |
| virtual [MessageClass](../../aspose.email.clients.exchange/exchangemessageinfo/messageclass/) { get; } | Получает строку, представляющую класс сообщения. Свойство соответствует свойству MAPI PidTagMessageClass. |
| [MessageId](../../aspose.email.clients/messageinfobase/messageid/) { get; } | Получает идентификатор сообщения. |
| virtual [MessageInfoType](../../aspose.email.clients.exchange/exchangemessageinfo/messageinfotype/) { get; } | Получает тип сообщения |
| virtual [Properties](../../aspose.email.clients/messageinfobase/properties/) { get; } | Получает свойства MAPI. |
| [ReplyTo](../../aspose.email.clients/messageinfobase/replyto/) { get; } | Получает список адресов, которые должны получать ответы на это сообщение. |
| [Sender](../../aspose.email.clients/messageinfobase/sender/) { get; } | Получает отправителя этого сообщения. |
| [Size](../../aspose.email.clients/messageinfobase/size/) { get; } | Получает размер сообщения электронной почты. |
| [Subject](../../aspose.email.clients/messageinfobase/subject/) { get; } | Получает тему сообщения электронной почты. |
| virtual [To](../../aspose.email.clients/messageinfobase/to/) { get; } | Получает получателей сообщения электронной почты. |
| virtual [UniqueUri](../../aspose.email.clients.exchange/exchangemessageinfo/uniqueuri/) { get; } | Получает уникальный URI сообщения. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/messageinfobase/dispose/)() | Выполняет задачи, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| override [ToString](../../aspose.email.clients/messageinfobase/tostring/)() | Строка, представляющая текущий объект. |

### См. также

* class [MessageInfoBase](../../aspose.email.clients/messageinfobase/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


