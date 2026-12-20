---
title: "PersonalStorage.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Открывает PST‑файл для чтения в хранилище, созданном конструктором, принимающим TraversalExceptionsCallback."
type: docs
weight: 320
url: /ru/net/aspose.email.storage.pst/personalstorage/load/
---
## Load(string) {#load_1}

Открывает файл PST для чтения, для хранилища, созданного конструктором, принимающим `TraversalExceptionsCallback`.

```csharp
public bool Load(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |

### Возвращаемое значение

`true`, если файл загружен и его можно обходить; иначе `false`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *fileName* равно `null` или пусто. |

## Замечания

Файл открыт только для чтения. Проблемы, обнаруженные при чтении, передаются в обратный вызов, переданный конструктору, вместо того чтобы бросаться как исключения.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Открывает PST из потока для чтения, для хранилища, созданного конструктором, принимающим `TraversalExceptionsCallback`.

```csharp
public bool Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток с данными PST. |

### Возвращаемое значение

`true`, если поток загружен и его можно обходить; иначе `false`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |

## Замечания

Проблемы, обнаруженные при чтении, передаются в обратный вызов, переданный конструктору, вместо того чтобы бросаться.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


