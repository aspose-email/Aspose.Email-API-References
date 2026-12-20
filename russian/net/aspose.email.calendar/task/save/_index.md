---
title: "Task.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Task. Сохраняет задачу в поток в формате iCalendar ICS."
type: docs
weight: 210
url: /ru/net/aspose.email.calendar/task/save/
---
## Save(Stream) {#save}

Сохраняет задачу в поток в формате iCalendar (ICS).

```csharp
public virtual void Save(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |

### См. также

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_3}

Сохраняет задачу в файл iCalendar (ICS).

```csharp
public virtual void Save(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |

### См. также

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)

---

## Save(string, TaskSaveOptions) {#save_4}

Сохраняет задачу в файл с указанными параметрами.

```csharp
public virtual void Save(string filePath, TaskSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |
| saveOptions | TaskSaveOptions | Параметры сохранения. Их тип, [`TaskIcsSaveOptions`](../../taskicssaveoptions/) или [`TaskMsgSaveOptions`](../../taskmsgsaveoptions/), определяет формат; `null` сохраняет в формате iCalendar. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [TaskSaveOptions](../../tasksaveoptions/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, TaskSaveOptions) {#save_1}

Сохраняет задачу в поток с указанными параметрами.

```csharp
public virtual void Save(Stream stream, TaskSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveOptions | TaskSaveOptions | Параметры сохранения. Их тип, [`TaskIcsSaveOptions`](../../taskicssaveoptions/) или [`TaskMsgSaveOptions`](../../taskmsgsaveoptions/), определяет формат; `null` сохраняет в формате iCalendar. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |

### См. также

* class [TaskSaveOptions](../../tasksaveoptions/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


