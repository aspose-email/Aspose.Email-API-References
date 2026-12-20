---
title: "MapiCalendar.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiCalendar. Загружает MapiCalendar из указанного файла"
type: docs
weight: 30
url: /ru/net/aspose.email.mapi/mapicalendar/load/
---
## Load(string) {#load_1}

Загружает [`MapiCalendar`](../) из указанного файла.

```csharp
public static MapiCalendar Load(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiCalendar`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |
| InvalidOperationException | Файл не содержит ни элемента календаря, ни iCalendar. |

## Замечания

Принимает оба формата, которые может создавать [`Save`](../save/): файл Outlook MSG, содержащий элемент календаря, и файл iCalendar (читаемый так же, как [`FromIcs`](../fromics/), с определением кодировки). Это делает `MapiCalendar.Load(path)` обратным к `calendar.Save(path)`, который по умолчанию записывает iCalendar.

### См. также

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает [`MapiCalendar`](../) из указанного потока.

```csharp
public static MapiCalendar Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiCalendar`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит ни элемента календаря, ни iCalendar. |

## Замечания

Принимает оба формата, которые может создавать [`Save`](../save/): файл Outlook MSG, содержащий элемент календаря, и файл iCalendar (читаемый так же, как [`FromIcs`](../fromics/), с определением кодировки). Это делает `MapiCalendar.Load(path)` обратным к `calendar.Save(path)`, который по умолчанию записывает iCalendar.

Поток читается с начала, независимо от его текущей позиции.

### См. также

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


