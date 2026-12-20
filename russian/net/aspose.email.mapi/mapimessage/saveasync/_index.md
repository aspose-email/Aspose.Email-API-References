---
title: "MapiMessage.SaveAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiMessage. Сохраняет этот MapiMessage в указанный файл асинхронно."
type: docs
weight: 420
url: /ru/net/aspose.email.mapi/mapimessage/saveasync/
---
## SaveAsync(string, CancellationToken) {#saveasync_3}

Сохраняет этот [`MapiMessage`](../) в указанный файл асинхронно.

```csharp
public Task SaveAsync(string fileName, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла, в который будет сохранено сообщение. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *fileName* равно `null` или `empty`. |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, SaveOptions, CancellationToken) {#saveasync_2}

Сохраняет этот [`MapiMessage`](../) в указанный файл с указанными параметрами асинхронно.

```csharp
public Task SaveAsync(string fileName, SaveOptions options, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла, в который будет сохранено сообщение. |
| options | SaveOptions | Параметры сохранения сообщения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *fileName* равно `null` или `empty`. |
| ArgumentNullException | *options* равно `null`. |

### См. также

* class [SaveOptions](../../../aspose.email/saveoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_1}

Сохраняет этот [`MapiMessage`](../) в указанный поток асинхронно.

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, в который будет сохранено сообщение. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, SaveOptions, CancellationToken) {#saveasync}

Сохраняет этот [`MapiMessage`](../) в указанный поток с указанными параметрами асинхронно.

```csharp
public Task SaveAsync(Stream stream, SaveOptions options, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, в который будет сохранено сообщение. |
| options | SaveOptions | Параметры сохранения сообщения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |
| ArgumentNullException | *options* равно `null`. |

### См. также

* class [SaveOptions](../../../aspose.email/saveoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


