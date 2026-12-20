---
title: "MapiDistributionList.SaveAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiDistributionList method. Сохраняет указанный файл асинхронно"
type: docs
weight: 80
url: /ru/net/aspose.email.mapi/mapidistributionlist/saveasync/
---
## SaveAsync(string, MapiDistributionListSaveOptions, CancellationToken) {#saveasync_2}

Асинхронно сохраняет указанное имя файла.

```csharp
public Task SaveAsync(string fileName, MapiDistributionListSaveOptions options, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла. |
| options | MapiDistributionListSaveOptions | Дополнительные параметры для сохранения DistributionList. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Выбрасывается, если DistributionList пуст. |
| NotSupportedException | Выбрасывается, если DistributionList сохраняется в WebDav. |

### См. также

* class [MapiDistributionListSaveOptions](../../mapidistributionlistsaveoptions/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, MapiDistributionListSaveOptions, CancellationToken) {#saveasync}

Асинхронно сохраняет указанный поток.

```csharp
public Task SaveAsync(Stream stream, MapiDistributionListSaveOptions options, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток. |
| options | MapiDistributionListSaveOptions | Дополнительные параметры для сохранения DistributionList. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Выбрасывается, если DistributionList пуст. |
| NotSupportedException | Выбрасывается, если DistributionList сохраняется в WebDav. |

### См. также

* class [MapiDistributionListSaveOptions](../../mapidistributionlistsaveoptions/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, CancellationToken) {#saveasync_3}

Асинхронно сохраняет указанное имя файла.

```csharp
public Task SaveAsync(string fileName, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### См. также

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_1}

Асинхронно сохраняет указанный поток.

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### См. также

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


