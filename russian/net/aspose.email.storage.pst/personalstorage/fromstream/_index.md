---
title: "PersonalStorage.FromStream"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Открывает PST или OST из потока."
type: docs
weight: 40
url: /ru/net/aspose.email.storage.pst/personalstorage/fromstream/
---
## FromStream(Stream, bool) {#fromstream_2}

Открывает PST или OST из потока.

```csharp
public static PersonalStorage FromStream(Stream stream, bool writable)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток с данными PST или OST. |
| записываемый | Boolean | `true` чтобы открыть PST для чтения и записи; `false` только для чтения. |

### Возвращаемое значение

Открытое хранилище.

## Замечания

Поток закрывается при освобождении хранилища. Чтобы оставить его открытым, используйте перегрузку с [`PersonalStorageLoadOptions`](../../personalstorageloadoptions/) и установите её свойство `LeaveStreamOpen`.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStream(Stream, PersonalStorageLoadOptions) {#fromstream_1}

Открывает PST или OST из потока с указанными параметрами.

```csharp
public static PersonalStorage FromStream(Stream stream, PersonalStorageLoadOptions loadOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток с данными PST или OST. |
| loadOptions | PersonalStorageLoadOptions | Параметры для открытия потока. |

### Возвращаемое значение

Открытое хранилище.

## Замечания

PST открывается для записи только если `PersonalStorageLoadOptions.Writable` равно `true`, что не является значением по умолчанию.

### См. также

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStream(Stream) {#fromstream}

Открывает PST или OST из потока для чтения и записи.

```csharp
public static PersonalStorage FromStream(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток с данными PST или OST. |

### Возвращаемое значение

Открытое хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |

## Замечания

Поток закрывается при освобождении хранилища. Чтобы оставить его открытым, используйте перегрузку с [`PersonalStorageLoadOptions`](../../personalstorageloadoptions/) и установите её свойство `LeaveStreamOpen`.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


