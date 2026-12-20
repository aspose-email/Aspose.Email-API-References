---
title: "Appointment.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод назначения. Сохраняет запись в файл iCalendar ICS."
type: docs
weight: 380
url: /ru/net/aspose.email.calendar/appointment/save/
---
## Save(string) {#save_3}

Сохраняет встречу в файл iCalendar (ICS).

```csharp
public void Save(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(string, AppointmentSaveFormat) {#save_4}

Сохраняет встречу в файл в указанном формате с параметрами по умолчанию.

```csharp
public void Save(string filePath, AppointmentSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |
| saveFormat | AppointmentSaveFormat | Формат, в котором сохранять. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| NotSupportedException | *saveFormat* не поддерживается. |

### См. также

* enum [AppointmentSaveFormat](../../appointmentsaveformat/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(string, AppointmentSaveOptions) {#save_5}

Сохраняет встречу в файл с указанными параметрами.

```csharp
public void Save(string filePath, AppointmentSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |
| saveOptions | AppointmentSaveOptions | Параметры сохранения. Их тип, [`AppointmentIcsSaveOptions`](../../appointmenticssaveoptions/) или [`AppointmentMsgSaveOptions`](../../appointmentmsgsaveoptions/), определяет формат. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| ArgumentNullException | *saveOptions* равно `null`. |
| NotSupportedException | Тип *saveOptions* не поддерживается. |

### См. также

* class [AppointmentSaveOptions](../../appointmentsaveoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Сохраняет встречу в поток в формате iCalendar (ICS).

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

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, AppointmentSaveFormat) {#save_1}

Сохраняет встречу в поток в указанном формате с параметрами по умолчанию.

```csharp
public void Save(Stream stream, AppointmentSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveFormat | AppointmentSaveFormat | Формат, в котором сохранять. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *saveFormat* не поддерживается. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* enum [AppointmentSaveFormat](../../appointmentsaveformat/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, AppointmentSaveOptions) {#save_2}

Сохраняет встречу в поток с указанными параметрами.

```csharp
public void Save(Stream stream, AppointmentSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveOptions | AppointmentSaveOptions | Параметры сохранения. Их тип, [`AppointmentIcsSaveOptions`](../../appointmenticssaveoptions/) или [`AppointmentMsgSaveOptions`](../../appointmentmsgsaveoptions/), определяет формат. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* или *saveOptions* равно `null`. |
| NotSupportedException | Тип *saveOptions* не поддерживается. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* class [AppointmentSaveOptions](../../appointmentsaveoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


