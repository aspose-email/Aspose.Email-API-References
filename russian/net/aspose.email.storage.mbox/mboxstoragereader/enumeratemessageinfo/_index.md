---
title: "MboxStorageReader.EnumerateMessageInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MboxStorageReader. Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище"
type: docs
weight: 90
url: /ru/net/aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/
---
## EnumerateMessageInfo() {#enumeratemessageinfo}

Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище.

```csharp
public IEnumerable<MboxMessageInfo> EnumerateMessageInfo()
```

### Возвращаемое значение

IEnumerable, представляющий перечислитель, который проходит по сообщениям в хранилище.

### См. также

* class [MboxMessageInfo](../../mboxmessageinfo/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessageInfo(MailQuery) {#enumeratemessageinfo_1}

Перечисляет информацию о сообщениях, соответствующую указанному запросу.

```csharp
public IEnumerable<MboxMessageInfo> EnumerateMessageInfo(MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) используется для фильтрации сообщений. |

### Возвращаемое значение

Перечисляемая коллекция экземпляров [`MboxMessageInfo`](../../mboxmessageinfo/), соответствующих указанному запросу. Коллекция может быть пустой, если сообщения не соответствуют запросу.

### См. также

* class [MboxMessageInfo](../../mboxmessageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessageInfo(int, int) {#enumeratemessageinfo_2}

Перечисляет заданное количество записей информации о сообщениях, начиная с указанного индекса.

```csharp
public IEnumerable<MboxMessageInfo> EnumerateMessageInfo(int startIndex, int count)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | Int32 | Нулевой индекс первого сообщения для получения. Если *startIndex* больше или равен общему количеству элементов, генерируется ArgumentOutOfRangeException. |
| количество | Int32 | Максимальное количество записей информации о сообщениях для получения. Если установить значение -1, будут прочитаны все сообщения, начиная с начального индекса. |

### Возвращаемое значение

Перечисляемая коллекция экземпляров [`MboxMessageInfo`](../../mboxmessageinfo/), начиная с указанного индекса. Коллекция может быть пустой, если в указанном диапазоне нет сообщений.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Выбрасывается, когда *startIndex* больше или равен общему количеству доступных сообщений. |

### См. также

* class [MboxMessageInfo](../../mboxmessageinfo/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


