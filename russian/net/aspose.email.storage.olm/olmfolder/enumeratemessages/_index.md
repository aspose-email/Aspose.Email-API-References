---
title: "OlmFolder.EnumerateMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод OlmFolder. Предоставляет перечислитель, поддерживающий итерацию сообщений в папке"
type: docs
weight: 70
url: /ru/net/aspose.email.storage.olm/olmfolder/enumeratemessages/
---
## EnumerateMessages() {#enumeratemessages}

Предоставляет перечислитель, поддерживающий итерацию сообщений в папке.

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages()
```

### Возвращаемое значение

IEnumerable, представляющий перечислитель, который перебирает сообщения в папке.

### См. также

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(int, int) {#enumeratemessages_2}

Предоставляет перечислитель, поддерживающий итерацию сообщений в папке.

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages(int startIndex, int count)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | Int32 | Индекс начального сообщения. |
| количество | Int32 | Количество сообщений, которые будут получены. |

### Возвращаемое значение

IEnumerable, представляющий перечислитель, который перебирает сообщения в папке.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | выбрасывает исключение, если startIndex меньше 0. |
| ArgumentOutOfRangeException | выбрасывает исключение, если startIndex больше или равен общему количеству сообщений, содержащихся в папке. |

## Замечания

Если параметр "count" меньше 0 или больше оставшегося количества сообщений, будет возвращено оставшееся количество сообщений.

### См. также

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MailQuery) {#enumeratemessages_1}

Предоставляет перечислитель, поддерживающий итерацию сообщений в папке.

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages(MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) которая представляет запрос поиска. |

### Возвращаемое значение

IEnumerable, представляющий перечислитель, который перебирает сообщения в папке.

### См. также

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)


