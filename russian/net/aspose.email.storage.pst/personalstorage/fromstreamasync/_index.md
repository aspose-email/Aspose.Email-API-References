---
title: "PersonalStorage.FromStreamAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Асинхронно открывает PST или OST из потока для чтения и записи."
type: docs
weight: 440
url: /ru/net/aspose.email.storage.pst/personalstorage/fromstreamasync/
---
## FromStreamAsync(Stream, CancellationToken) {#fromstreamasync_2}

Асинхронно открывает PST или OST из потока для чтения и записи.

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток с данными PST или OST. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является открытое хранилище.

## Замечания

Поток закрывается при освобождении хранилища. Чтобы оставить его открытым, используйте перегрузку с [`PersonalStorageLoadOptions`](../../personalstorageloadoptions/) и установите её свойство `LeaveStreamOpen`.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStreamAsync(Stream, bool, CancellationToken) {#fromstreamasync_1}

Асинхронно открывает PST или OST из потока.

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, bool writable, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток с данными PST или OST. |
| записываемый | Boolean | `true` чтобы открыть PST для чтения и записи; `false` только для чтения. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является открытое хранилище.

## Замечания

Поток закрывается при освобождении хранилища. Чтобы оставить его открытым, используйте перегрузку с [`PersonalStorageLoadOptions`](../../personalstorageloadoptions/) и установите её свойство `LeaveStreamOpen`.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStreamAsync(Stream, PersonalStorageLoadOptions, CancellationToken) {#fromstreamasync}

Асинхронно открывает PST или OST из потока с указанными параметрами.

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, 
    PersonalStorageLoadOptions loadOptions, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток с данными PST или OST. |
| loadOptions | PersonalStorageLoadOptions | Параметры для открытия потока. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является открытое хранилище.

## Замечания

PST открывается для записи только если `PersonalStorageLoadOptions.Writable` равно `true`, что не является значением по умолчанию.

### См. также

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


