---
title: "PersonalStorage.EnumerateMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Перечисляет сообщения папки с указанным идентификатором записи."
type: docs
weight: 190
url: /ru/net/aspose.email.storage.pst/personalstorage/enumeratemessages/
---
## EnumerateMessages(string) {#enumeratemessages}

Перечисляет сообщения папки с указанным идентификатором записи.

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(string entryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | Идентификатор записи папки. |

### Возвращаемое значение

Информация о сообщениях. Они читаются из файла по мере перечисления последовательности.

### См. также

* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(string, int, int) {#enumeratemessages_1}

Перечисляет диапазон сообщений папки с указанным идентификатором записи.

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(string entryId, int startIndex, int count)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | Идентификатор записи папки. |
| startIndex | Int32 | Нулевой индекс первого сообщения для возврата. |
| количество | Int32 | Максимальное количество сообщений для возврата. |

### Возвращаемое значение

Информация о сообщениях. Они читаются из файла по мере перечисления последовательности.

### См. также

* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


