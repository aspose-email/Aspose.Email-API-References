---
title: "MapiNote.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiNote. Сохраняет заметку в поток в указанном формате. Поддерживается только MSG"
type: docs
weight: 100
url: /ru/net/aspose.email.mapi/mapinote/save/
---
## Save(Stream, NoteSaveFormat) {#save_1}

Сохраняет заметку в поток в указанном формате. Поддерживается только MSG.

```csharp
public void Save(Stream stream, NoteSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveFormat | NoteSaveFormat | Формат. |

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

## Save(string, NoteSaveFormat) {#save_3}

Сохраняет заметку в файл в указанном формате. Поддерживается только MSG.

```csharp
public void Save(string filePath, NoteSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для записи. |
| saveFormat | NoteSaveFormat | Формат. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| NotSupportedException | *saveFormat* не поддерживается. |

### См. также

* enum [NoteSaveFormat](../../notesaveformat/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_2}

Сохраняет этот [`MapiNote`](../) в указанный файл.

```csharp
public void Save(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |

### См. также

* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Сохраняет этот [`MapiNote`](../) в указанный поток.

```csharp
public void Save(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)


