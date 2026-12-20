---
title: "MboxStorageReader.EnumerateMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MboxStorageReader. Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище"
type: docs
weight: 100
url: /ru/net/aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/
---
## EnumerateMessages() {#enumeratemessages}

Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище.

```csharp
public IEnumerable<MailMessage> EnumerateMessages()
```

### Возвращаемое значение

IEnumerable, представляющий перечислитель, который проходит по сообщениям в хранилище.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MailQuery) {#enumeratemessages_4}

Перечисляет почтовые сообщения, соответствующие указанному запросу.

```csharp
public IEnumerable<MailMessage> EnumerateMessages(MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) используется для фильтрации сообщений. |

### Возвращаемое значение

Перечисляемая коллекция экземпляров [`MailMessage`](../../../aspose.email/mailmessage/), соответствующих указанному запросу. Коллекция может быть пустой, если нет совпадающих сообщений.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(int, int) {#enumeratemessages_5}

Перечисляет заданное количество почтовых сообщений, начиная с указанного индекса.

```csharp
public IEnumerable<MailMessage> EnumerateMessages(int startIndex, int count)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | Int32 | Нулевой индекс первого сообщения для получения. Если *startIndex* больше или равен общему количеству элементов, генерируется ArgumentOutOfRangeException. |
| количество | Int32 | Максимальное количество сообщений для получения. Если установлено -1, будут прочитаны все сообщения, начиная с начального индекса. |

### Возвращаемое значение

Перечисляемая коллекция экземпляров [`MailMessage`](../../../aspose.email/mailmessage/), начиная с указанного индекса. Коллекция может быть пустой, если в указанном диапазоне нет сообщений.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Выбрасывается, когда *startIndex* больше или равен общему количеству доступных сообщений. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(EmlLoadOptions) {#enumeratemessages_1}

Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище.

```csharp
public IEnumerable<MailMessage> EnumerateMessages(EmlLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| options | EmlLoadOptions | Указывает [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/) при чтении сообщения из хранилища Mbox. |

### Возвращаемое значение

IEnumerable, представляющий перечислитель, который проходит по сообщениям в хранилище.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(EmlLoadOptions, MailQuery) {#enumeratemessages_2}

Перечисляет почтовые сообщения, соответствующие указанному запросу, используя предоставленные параметры загрузки.

```csharp
public IEnumerable<MailMessage> EnumerateMessages(EmlLoadOptions options, MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| options | EmlLoadOptions | [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/) указывает, как следует читать EML. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) используется для фильтрации сообщений. |

### Возвращаемое значение

Перечисляемая коллекция экземпляров [`MailMessage`](../../../aspose.email/mailmessage/), соответствующих указанному запросу. Коллекция может быть пустой, если нет совпадающих сообщений.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(EmlLoadOptions, int, int) {#enumeratemessages_3}

Перечисляет заданное количество почтовых сообщений, начиная с указанного индекса, используя предоставленные параметры загрузки.

```csharp
public IEnumerable<MailMessage> EnumerateMessages(EmlLoadOptions options, int startIndex, int count)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| options | EmlLoadOptions | [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/) указывает, как следует загружать файлы EML. |
| startIndex | Int32 | Нулевой индекс первого сообщения для получения. Если *startIndex* больше или равен общему количеству элементов, генерируется ArgumentOutOfRangeException. |
| количество | Int32 | Максимальное количество сообщений для получения. Если установлено -1, будут прочитаны все сообщения, начиная с начального индекса. |

### Возвращаемое значение

Перечисляемая коллекция экземпляров [`MailMessage`](../../../aspose.email/mailmessage/), начиная с указанного индекса. Коллекция может быть пустой, если в указанном диапазоне нет сообщений.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Выбрасывается, когда *startIndex* больше или равен общему количеству доступных сообщений. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


