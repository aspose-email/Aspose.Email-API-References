---
title: "MapiCalendar.SaveAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiCalendar. Асинхронно сохраняет календарь в файл с указанными параметрами сохранения."
type: docs
weight: 270
url: /ru/net/aspose.email.mapi/mapicalendar/saveasync/
---
## SaveAsync(string, MapiCalendarSaveOptions, CancellationToken) {#saveasync_4}

Асинхронно сохраняет календарь в файл с указанными параметрами сохранения.

```csharp
public Task SaveAsync(string filePath, MapiCalendarSaveOptions saveOptions, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу |
| saveOptions | MapiCalendarSaveOptions | Параметры сохранения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty` |
| NotSupportedException | указанные параметры сохранения не поддерживаются |

### См. также

* class [MapiCalendarSaveOptions](../../mapicalendarsaveoptions/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, MapiCalendarSaveOptions, CancellationToken) {#saveasync_1}

Асинхронно сохраняет календарь в поток с указанными параметрами сохранения.

```csharp
public Task SaveAsync(Stream stream, MapiCalendarSaveOptions saveOptions, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения |
| saveOptions | MapiCalendarSaveOptions | Параметры сохранения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *saveOptions* или *stream* равен `null` |
| NotSupportedException | указанные параметры сохранения не поддерживаются |
| NotSupportedException | поток не поддерживает запись |

### См. также

* class [MapiCalendarSaveOptions](../../mapicalendarsaveoptions/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, CancellationToken) {#saveasync_5}

Асинхронно сохраняет объект календаря в файл в формате iCalendar, используя параметры сохранения по умолчанию.

```csharp
public Task SaveAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty` |

### См. также

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, AppointmentSaveFormat, CancellationToken) {#saveasync_3}

Асинхронно сохраняет объект календаря в файл в указанном формате, используя параметры сохранения по умолчанию.

```csharp
public Task SaveAsync(string filePath, AppointmentSaveFormat saveFormat, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу |
| saveFormat | AppointmentSaveFormat | Формат сохранения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty` |
| NotSupportedException | Указанный *saveFormat* не поддерживается |

### См. также

* enum [AppointmentSaveFormat](../../../aspose.email.calendar/appointmentsaveformat/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_2}

Асинхронно сохраняет объект календаря в файл в формате iCalendar, используя параметры сохранения по умолчанию.

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равен `null` |
| NotSupportedException | поток не поддерживает запись |

### См. также

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, AppointmentSaveFormat, CancellationToken) {#saveasync}

Асинхронно сохраняет объект календаря в поток в указанном формате, используя параметры сохранения по умолчанию.

```csharp
public Task SaveAsync(Stream stream, AppointmentSaveFormat saveFormat, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения |
| saveFormat | AppointmentSaveFormat | Формат сохранения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равен `null` |
| NotSupportedException | Указанный *saveFormat* не поддерживается |
| NotSupportedException | поток не поддерживает запись |

### См. также

* enum [AppointmentSaveFormat](../../../aspose.email.calendar/appointmentsaveformat/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


