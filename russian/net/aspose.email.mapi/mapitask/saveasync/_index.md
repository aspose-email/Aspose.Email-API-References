---
title: "MapiTask.SaveAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiTask. Сохраняет этот MapiTask в указанный поток, используя заданный формат, асинхронно. Поддерживаемый формат сохранения — MSG"
type: docs
weight: 260
url: /ru/net/aspose.email.mapi/mapitask/saveasync/
---
## SaveAsync(Stream, TaskSaveFormat, CancellationToken) {#saveasync}

Сохраняет этот [`MapiTask`](../) в указанный поток, используя заданный формат, асинхронно. Поддерживаемый формат сохранения — MSG.

```csharp
public Task SaveAsync(Stream stream, TaskSaveFormat saveFormat, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения. |
| saveFormat | TaskSaveFormat | Формат сохранения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |
| NotSupportedException | Указанный формат не поддерживается. |

### См. также

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, TaskSaveFormat, CancellationToken) {#saveasync_2}

Сохраняет этот [`MapiTask`](../) в файл, используя заданный формат, асинхронно. Поддерживаемый формат сохранения — MSG.

```csharp
public Task SaveAsync(string filePath, TaskSaveFormat saveFormat, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла. |
| saveFormat | TaskSaveFormat | Формат сохранения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| NotSupportedException | Некоторая опция сохранения не поддерживается |

### См. также

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_1}

Сохраняет этот [`MapiTask`](../) в указанный поток асинхронно. Поддерживаемый формат сохранения — MSG.

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, CancellationToken) {#saveasync_3}

Сохраняет этот [`MapiTask`](../) в файл асинхронно. Поддерживаемый формат сохранения — MSG.

```csharp
public Task SaveAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |

### См. также

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)


