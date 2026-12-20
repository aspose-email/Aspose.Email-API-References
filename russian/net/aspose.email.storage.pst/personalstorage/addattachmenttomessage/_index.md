---
title: "PersonalStorage.AddAttachmentToMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Добавляет вложение к указанному сообщению, используя предоставленный поток в качестве содержимого вложения."
type: docs
weight: 130
url: /ru/net/aspose.email.storage.pst/personalstorage/addattachmenttomessage/
---
## AddAttachmentToMessage(MessageInfo, string, Stream) {#addattachmenttomessage_1}

Добавляет вложение к указанному сообщению, используя предоставленный поток в качестве содержимого вложения.

```csharp
public void AddAttachmentToMessage(MessageInfo messageInfo, string name, Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfo | MessageInfo | Объект [`MessageInfo`](../../messageinfo/), представляющий целевое сообщение. |
| name | String | Имя добавляемого вложения. |
| поток | Stream | Поток, содержащий данные вложения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если *messageInfo*, *name* или *stream* равны `null` или пусты. |

## Замечания

Предоставленный *stream* не закрывается и не освобождается этим методом.

### См. также

* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## AddAttachmentToMessage(MessageInfo, string) {#addattachmenttomessage}

Добавляет вложение к указанному сообщению, используя файл, расположенный по предоставленному пути.

```csharp
public void AddAttachmentToMessage(MessageInfo messageInfo, string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfo | MessageInfo | Объект [`MessageInfo`](../../messageinfo/), представляющий целевое сообщение. |
| filePath | String | Полный путь к файлу, который будет добавлен в качестве вложения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если *messageInfo* или *filePath* равны `null` или пусты. |
| FileNotFoundException | Выбрасывается, если файл, указанный в *filePath*, не существует. |

### См. также

* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## AddAttachmentToMessage(string, string, Stream) {#addattachmenttomessage_3}

Добавляет вложение к сообщению, идентифицированному указанным идентификатором записи, используя предоставленный поток.

```csharp
public void AddAttachmentToMessage(string entryId, string name, Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | Идентификатор entry ID целевого сообщения. |
| name | String | Имя добавляемого вложения. |
| поток | Stream | Поток, содержащий данные вложения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если *entryId*, *name* или *stream* равны `null` или пусты. |

## Замечания

Предоставленный *stream* не закрывается и не освобождается этим методом.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## AddAttachmentToMessage(string, string) {#addattachmenttomessage_2}

Добавляет вложение к сообщению, идентифицированному указанным идентификатором записи, используя файл, расположенный по предоставленному пути.

```csharp
public void AddAttachmentToMessage(string entryId, string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | Идентификатор entry ID целевого сообщения. |
| filePath | String | Полный путь к файлу, который будет добавлен в качестве вложения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Выбрасывается, если *entryId* или *filePath* равны `null` или пусты. |
| FileNotFoundException | Выбрасывается, если файл, указанный в *filePath*, не существует. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


