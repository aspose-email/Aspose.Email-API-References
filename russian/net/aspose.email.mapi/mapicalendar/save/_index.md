---
title: "MapiCalendar.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiCalendar. Сохраняет элемент календаря в файл с указанными параметрами"
type: docs
weight: 260
url: /ru/net/aspose.email.mapi/mapicalendar/save/
---
## Save(string, MapiCalendarSaveOptions) {#save_5}

Сохраняет элемент календаря в файл с указанными параметрами.

```csharp
public void Save(string filePath, MapiCalendarSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для записи. |
| saveOptions | MapiCalendarSaveOptions | Параметры; они также выбирают формат: [`MapiCalendarIcsSaveOptions`](../../mapicalendaricssaveoptions/) для iCalendar, [`MapiCalendarMsgSaveOptions`](../../mapicalendarmsgsaveoptions/) для MSG. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| NotSupportedException | Формат *saveOptions* не поддерживается. |

### См. также

* class [MapiCalendarSaveOptions](../../mapicalendarsaveoptions/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, MapiCalendarSaveOptions) {#save_2}

Сохраняет элемент календаря в поток с указанными параметрами.

```csharp
public void Save(Stream stream, MapiCalendarSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveOptions | MapiCalendarSaveOptions | Параметры; они также выбирают формат: [`MapiCalendarIcsSaveOptions`](../../mapicalendaricssaveoptions/) для iCalendar, [`MapiCalendarMsgSaveOptions`](../../mapicalendarmsgsaveoptions/) для MSG. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* или *saveOptions* равно `null`. |
| NotSupportedException | Формат *saveOptions* не поддерживается. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* class [MapiCalendarSaveOptions](../../mapicalendarsaveoptions/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_3}

Сохраняет элемент календаря в файл iCalendar (.ics) с параметрами по умолчанию.

```csharp
public void Save(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для записи. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(string, AppointmentSaveFormat) {#save_4}

Сохраняет элемент календаря в файл в указанном формате с параметрами по умолчанию.

```csharp
public void Save(string filePath, AppointmentSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для записи. |
| saveFormat | AppointmentSaveFormat | Формат: ICS или MSG. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| NotSupportedException | *saveFormat* не поддерживается. |

### См. также

* enum [AppointmentSaveFormat](../../../aspose.email.calendar/appointmentsaveformat/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Сохраняет элемент календаря в поток в формате iCalendar с параметрами по умолчанию.

```csharp
public void Save(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, AppointmentSaveFormat) {#save_1}

Сохраняет элемент календаря в поток в указанном формате с параметрами по умолчанию.

```csharp
public void Save(Stream stream, AppointmentSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveFormat | AppointmentSaveFormat | Формат: ICS или MSG. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *saveFormat* не поддерживается. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* enum [AppointmentSaveFormat](../../../aspose.email.calendar/appointmentsaveformat/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


