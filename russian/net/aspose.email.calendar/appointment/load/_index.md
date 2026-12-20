---
title: "Appointment.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Appointment. Загружает встречу из iCalendar файла формата ICS."
type: docs
weight: 20
url: /ru/net/aspose.email.calendar/appointment/load/
---
## Load(string) {#load_3}

Загружает встречу из файла iCalendar (ICS).

```csharp
public static Appointment Load(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу ICS. |

### Возвращаемое значение

Встреча, считанная из файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| FileNotFoundException | Файл, указанный в *filePath*, не существует. |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | Файл не содержит событий, либо нет события по индексу, указанному в параметрах. |

## Замечания

Если есть несколько событий, загружается первое. Используйте [`CalendarReader`](../../calendarreader/) для чтения всех из них или установите `AppointmentLoadOptions.EventIndex`, чтобы выбрать другое.

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(string, AppointmentLoadOptions) {#load_4}

Загружает встречу из файла iCalendar (ICS) с указанными параметрами.

```csharp
public static Appointment Load(string filePath, AppointmentLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу ICS. |
| options | AppointmentLoadOptions | Параметры, управляющие загрузкой, например, какое событие файла читать. |

### Возвращаемое значение

Встреча, считанная из файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| FileNotFoundException | Файл, указанный в *filePath*, не существует. |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | Файл не содержит событий, либо нет события по индексу, указанному в параметрах. |

### См. также

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает встречу из потока данных iCalendar (ICS).

```csharp
public static Appointment Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Возвращаемое значение

Запись встречи, прочитанная из потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | Данные не содержат событий, либо нет события с индексом, указанным в параметрах. |

## Замечания

Если есть несколько событий, загружается первое. Используйте [`CalendarReader`](../../calendarreader/) для чтения всех из них или установите `AppointmentLoadOptions.EventIndex`, чтобы выбрать другое.

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, bool) {#load_2}

Загружает встречу из потока данных iCalendar (ICS), при необходимости преобразуя её время в локальный часовой пояс.

```csharp
public static Appointment Load(Stream stream, bool applyLocalTimeZone)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| applyLocalTimeZone | Boolean | `true` — преобразовать время начала и окончания в локальный часовой пояс компьютера. |

### Возвращаемое значение

Запись встречи, прочитанная из потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | Данные не содержат событий, либо нет события с индексом, указанным в параметрах. |

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, AppointmentLoadOptions) {#load_1}

Загружает встречу из потока данных iCalendar (ICS) с указанными параметрами.

```csharp
public static Appointment Load(Stream stream, AppointmentLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| options | AppointmentLoadOptions | Параметры, управляющие загрузкой, или `null` для использования значений по умолчанию. |

### Возвращаемое значение

Запись встречи, прочитанная из потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | Данные не содержат событий, либо нет события с индексом, указанным в параметрах. |

### См. также

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


