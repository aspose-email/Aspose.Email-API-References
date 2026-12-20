---
title: "Класс JmapMessageInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Jmap.JmapMessageInfo. Метаданные JMAP‑письма. Id отличается от MIME MessageId."
type: docs
weight: 15660
url: /ru/net/aspose.email.clients.jmap/jmapmessageinfo/
---
## JmapMessageInfo class

Метаданные письма JMAP. Id отличается от MIME MessageId.

```csharp
public sealed class JmapMessageInfo : MessageInfoBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AccountId](../../aspose.email.clients.jmap/jmapmessageinfo/accountid/) { get; } | Получает аккаунт, содержащий это письмо. |
| virtual [Bcc](../../aspose.email.clients/messageinfobase/bcc/) { get; } | Получает скрытую копию (Bcc) электронного сообщения. |
| [BlobId](../../aspose.email.clients.jmap/jmapmessageinfo/blobid/) { get; } | Получает полный ID MIME‑блоба. |
| virtual [CC](../../aspose.email.clients/messageinfobase/cc/) { get; } | Получает копию (Cc) электронного сообщения. |
| virtual [Date](../../aspose.email.clients/messageinfobase/date/) { get; } | Дата создания указывает дату и время, когда создатель сообщения отметил, что сообщение завершено и готово к вводу в систему доставки почты. Например, это может быть момент, когда пользователь нажимает кнопку "send" или "submit" в приложении. В любом случае, она специально не предназначена для передачи времени фактической транспортировки сообщения, а отражает время, когда человек или иной создатель поместил сообщение в окончательную форму, готовую к транспортировке. (Например, пользователь портативного компьютера, не подключенный к сети, может поставить сообщение в очередь для доставки. Дата создания предназначена содержать дату и время, когда пользователь поставил сообщение в очередь, а не время, когда пользователь подключился к сети для отправки сообщения.) |
| [FolderIds](../../aspose.email.clients.jmap/jmapmessageinfo/folderids/) { get; } | Получает только для чтения список членств в папках. |
| [From](../../aspose.email.clients/messageinfobase/from/) { get; } | Получает список авторов этого сообщения. |
| [HasAttachments](../../aspose.email.clients.jmap/jmapmessageinfo/hasattachments/) { get; } | Получает информацию о наличии вложений в сообщении. |
| [Headers](../../aspose.email.clients/messageinfobase/headers/) { get; } | Получает заголовки электронного сообщения. |
| [Id](../../aspose.email.clients.jmap/jmapmessageinfo/id/) { get; } | Получает JMAP‑ID письма. |
| [Keywords](../../aspose.email.clients.jmap/jmapmessageinfo/keywords/) { get; } | Получает только для чтения список ключевых слов, включая неизвестные пользовательские ключевые слова. |
| [ListUnsubscribe](../../aspose.email.clients/messageinfobase/listunsubscribe/) { get; } | Поле List-Unsubscribe описывает команду (предпочтительно используя почту) для непосредственного отписывания пользователя (удаления его из списка). Для получения более подробной информации см. https://tools.ietf.org/html/rfc2369 |
| [MessageId](../../aspose.email.clients/messageinfobase/messageid/) { get; } | Получает идентификатор сообщения. |
| [Preview](../../aspose.email.clients.jmap/jmapmessageinfo/preview/) { get; } | Получает сгенерированный сервером предварительный просмотр текста. |
| virtual [Properties](../../aspose.email.clients/messageinfobase/properties/) { get; } | Получает свойства MAPI. |
| [ReceivedAt](../../aspose.email.clients.jmap/jmapmessageinfo/receivedat/) { get; } | Получает полученную метку времени с её оригинальным смещением, если присутствует. |
| [ReplyTo](../../aspose.email.clients/messageinfobase/replyto/) { get; } | Получает список адресов, которые должны получать ответы на это сообщение. |
| [Sender](../../aspose.email.clients/messageinfobase/sender/) { get; } | Получает отправителя этого сообщения. |
| [Size](../../aspose.email.clients/messageinfobase/size/) { get; } | Получает размер сообщения электронной почты. |
| [Subject](../../aspose.email.clients/messageinfobase/subject/) { get; } | Получает тему сообщения электронной почты. |
| [ThreadId](../../aspose.email.clients.jmap/jmapmessageinfo/threadid/) { get; } | Получает идентификатор потока. |
| virtual [To](../../aspose.email.clients/messageinfobase/to/) { get; } | Получает получателей сообщения электронной почты. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/messageinfobase/dispose/)() | Выполняет задачи, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| override [ToString](../../aspose.email.clients/messageinfobase/tostring/)() | Строка, представляющая текущий объект. |

### См. также

* class [MessageInfoBase](../../aspose.email.clients/messageinfobase/)
* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


