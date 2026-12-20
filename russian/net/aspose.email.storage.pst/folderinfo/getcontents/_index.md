---
title: "FolderInfo.GetContents"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Получает информацию о сообщениях в папке, при необходимости читая повреждённый список сообщений"
type: docs
weight: 280
url: /ru/net/aspose.email.storage.pst/folderinfo/getcontents/
---
## GetContents(bool) {#getcontents_4}

Получает информацию о сообщениях в папке, при необходимости читая повреждённый список сообщений.

```csharp
public MessageInfoCollection GetContents(bool tryToReadCorruptedContents)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| tryToReadCorruptedContents | Boolean | `true` — попытаться прочитать список сообщений, даже если его части повреждены; используйте, когда `GetContents()` не удаётся из‑за повреждённого файла. `false` даёт тот же результат, что и `GetContents()`. |

### Возвращаемое значение

Информация о сообщениях. Используйте `PersonalStorage.ExtractMessage` для загрузки полного сообщения.

### См. также

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents() {#getcontents}

Получает информацию обо всех сообщениях в папке.

```csharp
public MessageInfoCollection GetContents()
```

### Возвращаемое значение

Информация о сообщениях. Используйте `PersonalStorage.ExtractMessage` для загрузки полного сообщения.

## Замечания

Весь список читается в память. Для большой папки `EnumerateMessages` читает сообщения по одному.

### См. также

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MessageKind) {#getcontents_1}

Получает информацию о сообщениях указанного типа.

```csharp
public MessageInfoCollection GetContents(MessageKind kind)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| kind | MessageKind | Обычные сообщения, элементы связанной с папкой информации (FAI) или оба типа. |

### Возвращаемое значение

Информация о сообщениях. Используйте `PersonalStorage.ExtractMessage` для загрузки полного сообщения.

### См. также

* class [MessageInfoCollection](../../messageinfocollection/)
* enum [MessageKind](../../messagekind/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MailQuery) {#getcontents_2}

Получает информацию о сообщениях, соответствующих запросу.

```csharp
public MessageInfoCollection GetContents(MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | Запрос поиска, построенный с помощью [`PersonalStorageQueryBuilder`](../../personalstoragequerybuilder/). |

### Возвращаемое значение

Информация о сообщениях. Используйте `PersonalStorage.ExtractMessage` для загрузки полного сообщения.

### См. также

* class [MessageInfoCollection](../../messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MailQuery, int, int) {#getcontents_3}

Получает информацию о диапазоне сообщений, соответствующих запросу.

```csharp
public MessageInfoCollection GetContents(MailQuery query, int startIndex, int count)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | Запрос поиска, построенный с помощью [`PersonalStorageQueryBuilder`](../../personalstoragequerybuilder/). |
| startIndex | Int32 | Нулевой индекс первого сообщения для возврата. |
| количество | Int32 | Максимальное количество сообщений для возврата. |

### Возвращаемое значение

Информация о сообщениях. Используйте `PersonalStorage.ExtractMessage` для загрузки полного сообщения.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | *startIndex* меньше 0. |
| ArgumentOutOfRangeException | *startIndex* больше либо равен количеству сообщений в папке, что включает любой начальный индекс в пустой папке. |

## Замечания

Если *count* отрицательно или больше количества оставшихся сообщений, возвращаются все оставшиеся сообщения.

### См. также

* class [MessageInfoCollection](../../messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(int, int) {#getcontents_5}

Получает информацию о диапазоне сообщений в папке.

```csharp
public MessageInfoCollection GetContents(int startIndex, int count)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | Int32 | Нулевой индекс первого сообщения для возврата. |
| количество | Int32 | Максимальное количество сообщений для возврата. |

### Возвращаемое значение

Информация о сообщениях. Используйте `PersonalStorage.ExtractMessage` для загрузки полного сообщения.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | *startIndex* меньше 0. |
| ArgumentOutOfRangeException | *startIndex* больше либо равен количеству сообщений в папке, что включает любой начальный индекс в пустой папке. |

## Замечания

Если *count* отрицательно или больше количества оставшихся сообщений, возвращаются все оставшиеся сообщения.

### См. также

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


