---
title: "MapiDistributionList.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiDistributionList method. Загружает MapiDistributionList из указанного файла"
type: docs
weight: 30
url: /ru/net/aspose.email.mapi/mapidistributionlist/load/
---
## Load(string) {#load_1}

Загружает [`MapiDistributionList`](../) из указанного файла.

```csharp
public static MapiDistributionList Load(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiDistributionList`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |
| InvalidOperationException | Файл не содержит элемента списка рассылки. |

### См. также

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает [`MapiDistributionList`](../) из указанного потока.

```csharp
public static MapiDistributionList Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiDistributionList`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит элемента списка рассылки. |

### См. также

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


