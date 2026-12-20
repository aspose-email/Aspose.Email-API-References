---
title: "MapiTask.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiTask. Сохраняет задачу в поток в указанном формате. Поддерживается только MSG"
type: docs
weight: 250
url: /ru/net/aspose.email.mapi/mapitask/save/
---
## Save(Stream, TaskSaveFormat) {#save_1}

Сохраняет задачу в поток в указанном формате. Поддерживается только MSG.

```csharp
public void Save(Stream stream, TaskSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveFormat | TaskSaveFormat | Формат. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |
| NotSupportedException | *saveFormat* не является `Msg`. |

### См. также

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## Save(string, TaskSaveFormat) {#save_3}

Сохраняет задачу в файл в указанном формате. Поддерживается только MSG.

```csharp
public void Save(string filePath, TaskSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для записи. |
| saveFormat | TaskSaveFormat | Формат. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| NotSupportedException | *saveFormat* не является `Msg`. |

### См. также

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_2}

Сохраняет этот [`MapiTask`](../) в указанный файл.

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

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Сохраняет этот [`MapiTask`](../) в указанный поток.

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

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)


