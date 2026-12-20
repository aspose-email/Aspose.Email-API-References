---
title: "CalendarReader.CalendarReader"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор CalendarReader. Инициализирует новый экземпляр класса CalendarReader, который читает указанный файл с параметрами по умолчанию"
type: docs
weight: 10
url: /ru/net/aspose.email.calendar/calendarreader/calendarreader/
---
## CalendarReader(string) {#constructor_2}

Инициализирует новый экземпляр класса [`CalendarReader`](../), который читает указанный файл с параметрами по умолчанию.

```csharp
public CalendarReader(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | String | Путь к файлу ICS. |

### Исключения

| исключение | условие |
| --- | --- |
| FileNotFoundException | Файл, указанный в *path*, не существует. |
| InvalidOperationException | `AppointmentLoadOptions.EventIndex` находится за пределами последнего события. |

### См. также

* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)

---

## CalendarReader(string, AppointmentLoadOptions) {#constructor_3}

Инициализирует новый экземпляр класса [`CalendarReader`](../), который читает указанный файл с указанными параметрами.

```csharp
public CalendarReader(string path, AppointmentLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | String | Путь к файлу ICS. |
| options | AppointmentLoadOptions | Параметры, управляющие загрузкой, или `null` для использования значений по умолчанию. |

### Исключения

| исключение | условие |
| --- | --- |
| FileNotFoundException | Файл, указанный в *path*, не существует. |
| InvalidOperationException | `AppointmentLoadOptions.EventIndex` находится за пределами последнего события. |

### См. также

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)

---

## CalendarReader(Stream) {#constructor}

Инициализирует новый экземпляр класса [`CalendarReader`](../), который читает указанный поток с параметрами по умолчанию.

```csharp
public CalendarReader(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток данных iCalendar. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | `AppointmentLoadOptions.EventIndex` находится за пределами последнего события. |

### См. также

* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)

---

## CalendarReader(Stream, AppointmentLoadOptions) {#constructor_1}

Инициализирует новый экземпляр класса [`CalendarReader`](../), который читает указанный поток с указанными параметрами.

```csharp
public CalendarReader(Stream stream, AppointmentLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток данных iCalendar. |
| options | AppointmentLoadOptions | Параметры, управляющие загрузкой, или `null` для использования значений по умолчанию. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | `AppointmentLoadOptions.EventIndex` находится за пределами последнего события. |

### См. также

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)


