---
title: "MboxrdStorageReader.ReadNextMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MboxrdStorageReader. Читает следующее сообщение из базового потока хранилища"
type: docs
weight: 40
url: /ru/net/aspose.email.storage.mbox/mboxrdstoragereader/readnextmessage/
---
## ReadNextMessage(out string) {#readnextmessage_2}

Читает следующее сообщение из базового потока хранилища.

```csharp
public override MailMessage ReadNextMessage(out string fromMarker)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fromMarker | String& | Получает маркер From при разборе файла хранилища MBox. |

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), если его можно прочитать, или **null**, если больше сообщений недоступно.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxrdStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxrdstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage(EmlLoadOptions) {#readnextmessage_1}

Читает следующее сообщение из базового потока хранилища.

```csharp
public override MailMessage ReadNextMessage(EmlLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| options | EmlLoadOptions | Указывает [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/) при чтении сообщения из хранилища Mbox. |

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), если его можно прочитать, или **null**, если больше сообщений недоступно.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxrdStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxrdstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage(out string, EmlLoadOptions) {#readnextmessage_3}

Читает следующее сообщение из базового потока хранилища.

```csharp
public override MailMessage ReadNextMessage(out string fromMarker, EmlLoadOptions options)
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
* class [MboxrdStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxrdstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage() {#readnextmessage}

Читает следующее сообщение из базового потока хранилища.

```csharp
public override MailMessage ReadNextMessage()
```

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), если его можно прочитать, или **null**, если больше сообщений недоступно.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxrdStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxrdstoragereader/)
* assembly [Aspose.Email](../../../)


