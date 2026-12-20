---
title: "PersonalStorage.CreateAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Асинхронно создаёт новый файл PST."
type: docs
weight: 420
url: /ru/net/aspose.email.storage.pst/personalstorage/createasync/
---
## CreateAsync(string, FileFormatVersion, CancellationToken) {#createasync_2}

Асинхронно создает новый файл PST.

```csharp
public static Task<PersonalStorage> CreateAsync(string fileName, FileFormatVersion version, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к создаваемому файлу. Файл не должен существовать. |
| версия | FileFormatVersion | Версия PST. Поддерживается только `FileFormatVersion.Unicode`. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является новый PST, открытый для записи.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | *version* — `FileFormatVersion.ANSI`. |
| ArgumentNullException | *fileName* равно `null` или пусто. |
| IOException | Файл с именем *fileName* уже существует. |

## Замечания

Можно создавать только Unicode PST файлы.

### См. также

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## CreateAsync(Stream, FileFormatVersion, CancellationToken) {#createasync_1}

Асинхронно создает новый PST в потоке.

```csharp
public static Task<PersonalStorage> CreateAsync(Stream stream, FileFormatVersion version, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, в который будет записан PST. |
| версия | FileFormatVersion | Версия PST. Поддерживается только `FileFormatVersion.Unicode`. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является новый PST, открытый для записи.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | *version* — `FileFormatVersion.ANSI`. |
| ArgumentNullException | *stream* равно `null`. |

## Замечания

Можно создавать только Unicode PST файлы. Поток закрывается при освобождении хранилища. Используйте перегрузку с параметром leaveStreamOpen, чтобы оставить его открытым.

### См. также

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## CreateAsync(Stream, FileFormatVersion, bool, CancellationToken) {#createasync}

Асинхронно создает новый PST в потоке.

```csharp
public static Task<PersonalStorage> CreateAsync(Stream stream, FileFormatVersion version, 
    bool leaveStreamOpen, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, в который будет записан PST. |
| версия | FileFormatVersion | Версия PST. Поддерживается только `FileFormatVersion.Unicode`. |
| leaveStreamOpen | Boolean | `true` — оставить *stream* открытым при освобождении хранилища. |
| token | CancellationToken | Токен для отмены операции. |

### Возвращаемое значение

Задача, результатом которой является новый PST, открытый для записи.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | *version* — `FileFormatVersion.ANSI`. |
| ArgumentNullException | *stream* равно `null`. |

## Замечания

Можно создавать только Unicode PST файлы.

### См. также

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


