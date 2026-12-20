---
title: "MapiNote.SaveAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiNote. Сохраняет этот MapiNote в указанный поток, используя заданный формат, асинхронно. Поддерживаемый формат сохранения — MSG"
type: docs
weight: 110
url: /ru/net/aspose.email.mapi/mapinote/saveasync/
---
## SaveAsync(Stream, NoteSaveFormat, CancellationToken) {#saveasync}

Сохраняет этот [`MapiNote`](../) в указанный поток, используя заданный формат, асинхронно. Поддерживаемый формат сохранения — MSG.

```csharp
public Task SaveAsync(Stream stream, NoteSaveFormat saveFormat, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения. |
| saveFormat | NoteSaveFormat | Формат сохранения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |
| NotSupportedException | Указанный формат не поддерживается. |

### См. также

* enum [NoteSaveFormat](../../notesaveformat/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, NoteSaveFormat, CancellationToken) {#saveasync_1}

Сохраняет этот [`MapiNote`](../) в файл, используя заданный формат, асинхронно. Поддерживаемый формат сохранения — MSG.

```csharp
public Task SaveAsync(string filePath, NoteSaveFormat saveFormat, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла. |
| saveFormat | NoteSaveFormat | Формат сохранения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| NotSupportedException | Некоторая опция сохранения не поддерживается |

### См. также

* enum [NoteSaveFormat](../../notesaveformat/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)


