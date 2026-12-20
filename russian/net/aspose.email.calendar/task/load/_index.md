---
title: "Task.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Task. Загружает задачу из iCalendar файла формата ICS."
type: docs
weight: 20
url: /ru/net/aspose.email.calendar/task/load/
---
## Load(string) {#load_1}

Загружает задачу из файла iCalendar (ICS).

```csharp
public static Task Load(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу ICS. |

### Возвращаемое значение

Задача, прочитанная из файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| FileNotFoundException | Файл, указанный в *filePath*, не существует. |

### См. также

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает задачу из потока данных iCalendar (ICS).

```csharp
public static Task Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Возвращаемое значение

Задача, прочитанная из потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равен `null` |
| NotSupportedException | *stream* не поддерживает чтение |

### См. также

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


