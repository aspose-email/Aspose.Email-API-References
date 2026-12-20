---
title: "MboxStorageReader.ReadNextMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MboxStorageReader. Читает следующее сообщение из базового потока хранилища."
type: docs
weight: 140
url: /ru/net/aspose.email.storage.mbox/mboxstoragereader/readnextmessage/
---
## ReadNextMessage() {#readnextmessage}

Читает следующее сообщение из базового потока хранилища.

```csharp
public abstract MailMessage ReadNextMessage()
```

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), если его можно прочитать, или **null**, если больше сообщений недоступно.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage(out string) {#readnextmessage_2}

Читает следующее сообщение из базового потока хранилища.

```csharp
public abstract MailMessage ReadNextMessage(out string fromMarker)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fromMarker | String& | Получает маркер From при разборе файла хранилища MBox. |

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), если его можно прочитать, или **null**, если больше сообщений недоступно.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage(EmlLoadOptions) {#readnextmessage_1}

Читает следующее сообщение из базового потока хранилища.

```csharp
public abstract MailMessage ReadNextMessage(EmlLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| options | EmlLoadOptions | Указывает [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/) при чтении сообщения из хранилища Mbox. |

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), если его можно прочитать, или **null**, если больше сообщений недоступно.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage(out string, EmlLoadOptions) {#readnextmessage_3}

Читает следующее сообщение из базового потока хранилища.

```csharp
public abstract MailMessage ReadNextMessage(out string fromMarker, EmlLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fromMarker | String& | Получает маркер From при разборе файла хранилища MBox. |
| options | EmlLoadOptions | Указывает [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/) при чтении сообщения из хранилища Mbox. |

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), если его можно прочитать, или **null**, если больше сообщений недоступно.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


