---
title: "CalendarWriter.CalendarWriter"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор CalendarWriter. Инициализирует новый экземпляр класса CalendarWriter, который создает указанный файл с параметрами по умолчанию."
type: docs
weight: 10
url: /ru/net/aspose.email.calendar/calendarwriter/calendarwriter/
---
## CalendarWriter(string) {#constructor_2}

Инициализирует новый экземпляр класса [`CalendarWriter`](../), который создает указанный файл с параметрами по умолчанию.

```csharp
public CalendarWriter(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | String | Путь к создаваемому файлу ICS. Существующий файл будет перезаписан. |

## Замечания

Параметры по умолчанию создают новый календарь, поэтому используйте `CalendarWriter` для добавления событий в уже существующий файл.

### См. также

* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)

---

## CalendarWriter(Stream) {#constructor}

Инициализирует новый экземпляр класса [`CalendarWriter`](../), который записывает в указанный поток с параметрами по умолчанию.

```csharp
public CalendarWriter(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. Он должен быть пустым. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| InvalidOperationException | `CreateNew` равно `true` и *stream* не пуст. |

### См. также

* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)

---

## CalendarWriter(string, AppointmentIcsSaveOptions) {#constructor_3}

Инициализирует новый экземпляр класса [`CalendarWriter`](../), который записывает в указанный файл с указанными параметрами.

```csharp
public CalendarWriter(string path, AppointmentIcsSaveOptions icsSaveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | String | Путь к файлу ICS. Когда `CreateNew` равно `false`, файл должен существовать, и события будут добавлены в него. |
| icsSaveOptions | AppointmentIcsSaveOptions | Параметры сохранения или `null` для использования значений по умолчанию. |

### См. также

* class [AppointmentIcsSaveOptions](../../appointmenticssaveoptions/)
* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)

---

## CalendarWriter(Stream, AppointmentIcsSaveOptions) {#constructor_1}

Инициализирует новый экземпляр класса [`CalendarWriter`](../), который записывает в указанный поток с указанными параметрами.

```csharp
public CalendarWriter(Stream stream, AppointmentIcsSaveOptions icsSaveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. Когда `CreateNew` равно `true` (значение по умолчанию), он должен быть пустым. |
| icsSaveOptions | AppointmentIcsSaveOptions | Параметры сохранения или `null` для использования значений по умолчанию. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| InvalidOperationException | `CreateNew` равно `true` и *stream* не пуст. |

### См. также

* class [AppointmentIcsSaveOptions](../../appointmenticssaveoptions/)
* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)


