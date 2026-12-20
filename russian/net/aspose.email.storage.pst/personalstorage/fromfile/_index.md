---
title: "PersonalStorage.FromFile"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Открывает файл PST или OST для чтения и записи."
type: docs
weight: 30
url: /ru/net/aspose.email.storage.pst/personalstorage/fromfile/
---
## FromFile(string) {#fromfile}

Открывает файл PST или OST для чтения и записи.

```csharp
public static PersonalStorage FromFile(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |

### Возвращаемое значение

Открытое хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *fileName* равно `null` или пусто. |

## Замечания

Для открытия с записью требуется право записи в файл. Чтобы прочитать файл, который только для чтения или используется, используйте перегрузку с параметром writable и передайте `false`.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFile(string, bool) {#fromfile_2}

Открывает файл PST или OST.

```csharp
public static PersonalStorage FromFile(string fileName, bool writable)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |
| записываемый | Boolean | `true` — открыть файл для чтения и записи; `false` — открыть его только для чтения. |

### Возвращаемое значение

Открытое хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *fileName* равно `null` или пусто. |

## Замечания

Для открытия с записью требуется право записи в файл. Чтобы прочитать файл, который только для чтения или используется, откройте его с установленным *writable* в `false`.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFile(string, PersonalStorageLoadOptions) {#fromfile_1}

Открывает файл PST или OST с указанными параметрами.

```csharp
public static PersonalStorage FromFile(string fileName, PersonalStorageLoadOptions loadOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |
| loadOptions | PersonalStorageLoadOptions | Параметры открытия файла. |

### Возвращаемое значение

Открытое хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *fileName* равно `null` или пусто. |
| ArgumentException | `LeaveStreamOpen` параметра *loadOptions* равно `true`; при открытии файла оно должно быть `false`. |

## Замечания

Файл открывается для записи только если `PersonalStorageLoadOptions.Writable` равно `true`, что не является значением по умолчанию.

### См. также

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


