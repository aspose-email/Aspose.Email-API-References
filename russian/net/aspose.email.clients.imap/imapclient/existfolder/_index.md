---
title: "ImapClient.ExistFolder"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Проверяет, существует ли эта папка"
type: docs
weight: 620
url: /ru/net/aspose.email.clients.imap/imapclient/existfolder/
---
## ExistFolder(string) {#existfolder_2}

Проверьте, существует ли эта папка

```csharp
public bool ExistFolder(string folderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderName | String | Имя папки |

### Возвращаемое значение

Возвращает true, если папка существует, иначе возвращает false

### См. также

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(string, out ImapFolderInfo) {#existfolder_3}

Проверьте, существует ли эта папка, извлеките информацию о папке, если да

```csharp
public bool ExistFolder(string folderName, out ImapFolderInfo folderInfo)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderName | String | Имя папки |
| folderInfo | ImapFolderInfo& | Информация о папке |

### Возвращаемое значение

Возвращает true, если папка существует, иначе возвращает false

### См. также

* class [ImapFolderInfo](../../imapfolderinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(IConnection, string) {#existfolder}

Проверьте, существует ли эта папка

```csharp
public bool ExistFolder(IConnection connection, string folderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| folderName | String | Имя папки |

### Возвращаемое значение

Возвращает true, если папка существует, иначе возвращает false

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(IConnection, string, out ImapFolderInfo) {#existfolder_1}

Проверьте, существует ли эта папка, извлеките информацию о папке, если да

```csharp
public bool ExistFolder(IConnection connection, string folderName, out ImapFolderInfo folderInfo)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| folderName | String | Имя папки |
| folderInfo | ImapFolderInfo& | Информация о папке |

### Возвращаемое значение

Возвращает true, если папка существует, иначе возвращает false

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapFolderInfo](../../imapfolderinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


