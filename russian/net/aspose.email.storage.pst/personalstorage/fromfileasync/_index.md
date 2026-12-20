---
title: "PersonalStorage.FromFileAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Асинхронно открывает файл PST или OST для чтения и записи."
type: docs
weight: 430
url: /ru/net/aspose.email.storage.pst/personalstorage/fromfileasync/
---
## FromFileAsync(string, CancellationToken) {#fromfileasync_2}

Асинхронно открывает файл PST или OST для чтения и записи.

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является открытое хранилище.

## Замечания

Для открытия с записью требуется право записи в файл.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFileAsync(string, bool, CancellationToken) {#fromfileasync_1}

Асинхронно открывает файл PST или OST.

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, bool writable, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |
| записываемый | Boolean | `true` — открыть файл для чтения и записи; `false` — открыть его только для чтения. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является открытое хранилище.

## Замечания

Для открытия с записью требуется право записи в файл. Чтобы прочитать файл, который только для чтения или используется, откройте его с установленным *writable* в `false`.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFileAsync(string, PersonalStorageLoadOptions, CancellationToken) {#fromfileasync}

Асинхронно открывает файл PST или OST с указанными параметрами.

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, 
    PersonalStorageLoadOptions loadOptions, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |
| loadOptions | PersonalStorageLoadOptions | Параметры открытия файла. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является открытое хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | `LeaveStreamOpen` параметра *loadOptions* равно `true`; при открытии файла оно должно быть `false`. |

## Замечания

Файл открывается для записи только если `PersonalStorageLoadOptions.Writable` равно `true`, что не является значением по умолчанию.

### См. также

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


