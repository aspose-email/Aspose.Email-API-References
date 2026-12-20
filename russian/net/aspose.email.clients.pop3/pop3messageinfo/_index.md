---
title: "Класс Pop3MessageInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Pop3.Pop3MessageInfo. Pop3MessageInfo представляет информацию о электронном сообщении, полученную с сервера Pop3"
type: docs
weight: 15840
url: /ru/net/aspose.email.clients.pop3/pop3messageinfo/
---
## Pop3MessageInfo class

Pop3MessageInfo представляет информацию о электронном сообщении, полученную с сервера Pop3.

```csharp
public sealed class Pop3MessageInfo : MessageInfoBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [Bcc](../../aspose.email.clients/messageinfobase/bcc/) { get; } | Получает скрытую копию (Bcc) электронного сообщения. |
| virtual [CC](../../aspose.email.clients/messageinfobase/cc/) { get; } | Получает копию (Cc) электронного сообщения. |
| virtual [Date](../../aspose.email.clients/messageinfobase/date/) { get; } | Дата создания указывает дату и время, когда создатель сообщения отметил, что сообщение завершено и готово к вводу в систему доставки почты. Например, это может быть момент, когда пользователь нажимает кнопку "send" или "submit" в приложении. В любом случае, она специально не предназначена для передачи времени фактической транспортировки сообщения, а отражает время, когда человек или иной создатель поместил сообщение в окончательную форму, готовую к транспортировке. (Например, пользователь портативного компьютера, не подключенный к сети, может поставить сообщение в очередь для доставки. Дата создания предназначена содержать дату и время, когда пользователь поставил сообщение в очередь, а не время, когда пользователь подключился к сети для отправки сообщения.) |
| [From](../../aspose.email.clients/messageinfobase/from/) { get; } | Получает список авторов этого сообщения. |
| [Headers](../../aspose.email.clients/messageinfobase/headers/) { get; } | Получает заголовки электронного сообщения. |
| [ListUnsubscribe](../../aspose.email.clients/messageinfobase/listunsubscribe/) { get; } | Поле List-Unsubscribe описывает команду (предпочтительно используя почту) для непосредственного отписывания пользователя (удаления его из списка). Для получения более подробной информации см. https://tools.ietf.org/html/rfc2369 |
| [MessageId](../../aspose.email.clients/messageinfobase/messageid/) { get; } | Получает идентификатор сообщения. |
| virtual [Properties](../../aspose.email.clients/messageinfobase/properties/) { get; } | Получает свойства MAPI. |
| [ReplyTo](../../aspose.email.clients/messageinfobase/replyto/) { get; } | Получает список адресов, которые должны получать ответы на это сообщение. |
| [Sender](../../aspose.email.clients/messageinfobase/sender/) { get; } | Получает отправителя этого сообщения. |
| [SequenceNumber](../../aspose.email.clients.pop3/pop3messageinfo/sequencenumber/) { get; } | Получает номер последовательности сообщения электронной почты. |
| [Size](../../aspose.email.clients/messageinfobase/size/) { get; } | Получает размер сообщения электронной почты. |
| [Subject](../../aspose.email.clients/messageinfobase/subject/) { get; } | Получает тему сообщения электронной почты. |
| virtual [To](../../aspose.email.clients/messageinfobase/to/) { get; } | Получает получателей сообщения электронной почты. |
| [UniqueId](../../aspose.email.clients.pop3/pop3messageinfo/uniqueid/) { get; } | Получает уникальный идентификатор сообщения электронной почты. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/messageinfobase/dispose/)() | Выполняет задачи, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| override [ToString](../../aspose.email.clients.pop3/pop3messageinfo/tostring/)() | Возвращает строку, представляющую текущий объект. |

### См. также

* class [MessageInfoBase](../../aspose.email.clients/messageinfobase/)
* namespace [Aspose.Email.Clients.Pop3](../../aspose.email.clients.pop3/)
* assembly [Aspose.Email](../../)


