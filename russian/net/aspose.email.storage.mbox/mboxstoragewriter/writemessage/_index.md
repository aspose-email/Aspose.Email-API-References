---
title: "MboxStorageWriter.WriteMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MboxStorageWriter. Записывает сообщение в базовый поток хранилища."
type: docs
weight: 30
url: /ru/net/aspose.email.storage.mbox/mboxstoragewriter/writemessage/
---
## WriteMessage(MailMessage) {#writemessage}

Записывает сообщение во вложенный поток хранилища.

```csharp
public abstract string WriteMessage(MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Сообщение, в которое будет записано. |

### Возвращаемое значение

Строковый идентификатор добавленного сообщения.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageWriter](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragewriter/)
* assembly [Aspose.Email](../../../)

---

## WriteMessage(MailMessage, out string) {#writemessage_1}

Записывает сообщение во вложенный поток хранилища.

```csharp
public abstract string WriteMessage(MailMessage message, out string fromMarker)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Сообщение, в которое будет записано. |
| fromMarker | String& | Получает маркер From при записи файла хранилища MBox. |

### Возвращаемое значение

Строковый идентификатор добавленного сообщения.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageWriter](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragewriter/)
* assembly [Aspose.Email](../../../)


