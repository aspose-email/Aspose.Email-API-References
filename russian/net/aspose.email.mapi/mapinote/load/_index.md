---
title: "MapiNote.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiNote. Загружает MapiNote из указанного файла."
type: docs
weight: 20
url: /ru/net/aspose.email.mapi/mapinote/load/
---
## Load(string) {#load_1}

Загружает [`MapiNote`](../) из указанного файла.

```csharp
public static MapiNote Load(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiNote`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |
| InvalidOperationException | Файл не содержит элемент заметки. |

### См. также

* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает [`MapiNote`](../) из указанного потока.

```csharp
public static MapiNote Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiNote`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемент заметки. |

### См. также

* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)


