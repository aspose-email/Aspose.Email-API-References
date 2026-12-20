---
title: "MapiDistributionList.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiDistributionList method. Сохраняет распределительный список в файл в формате MSG."
type: docs
weight: 70
url: /ru/net/aspose.email.mapi/mapidistributionlist/save/
---
## Save(string) {#save_2}

Сохраняет список рассылки в файл в формате MSG.

```csharp
public void Save(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу для записи. |

### См. также

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## Save(string, MapiDistributionListSaveOptions) {#save_3}

Сохраняет список рассылки в файл с указанными параметрами.

```csharp
public void Save(string fileName, MapiDistributionListSaveOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу для записи. |
| options | MapiDistributionListSaveOptions | Параметры; [`SaveFormat`](../../contactsaveoptions/saveformat/) выбирает MSG или vCard. В формате vCard каждый участник записывается как отдельный vCard. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Формат — vCard, и список не содержит участников. |
| NotSupportedException | Формат — WebDAV, в который нельзя сохранить распределительный список. |

### См. также

* class [MapiDistributionListSaveOptions](../../mapidistributionlistsaveoptions/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Сохраняет список рассылки в поток в формате MSG.

```csharp
public void Save(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |

### См. также

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, MapiDistributionListSaveOptions) {#save_1}

Сохраняет список рассылки в поток с указанными параметрами.

```csharp
public void Save(Stream stream, MapiDistributionListSaveOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| options | MapiDistributionListSaveOptions | Параметры; [`SaveFormat`](../../contactsaveoptions/saveformat/) выбирает MSG или vCard. В формате vCard каждый участник записывается как отдельный vCard. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Формат — vCard, и список не содержит участников. |
| NotSupportedException | Формат — WebDAV, в который нельзя сохранить распределительный список. |

### См. также

* class [MapiDistributionListSaveOptions](../../mapidistributionlistsaveoptions/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


