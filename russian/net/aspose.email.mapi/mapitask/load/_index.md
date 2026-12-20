---
title: "MapiTask.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiTask. Загружает MapiTask из указанного файла"
type: docs
weight: 30
url: /ru/net/aspose.email.mapi/mapitask/load/
---
## Load(string) {#load_1}

Загружает [`MapiTask`](../) из указанного файла.

```csharp
public static MapiTask Load(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiTask`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |
| InvalidOperationException | Файл не содержит элемент задачи. |

### См. также

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает [`MapiTask`](../) из указанного потока.

```csharp
public static MapiTask Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiTask`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемент задачи. |

### См. также

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)


