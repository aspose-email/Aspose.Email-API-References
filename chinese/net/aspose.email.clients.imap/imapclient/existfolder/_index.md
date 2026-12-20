---
title: "ImapClient.ExistFolder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。检查此文件夹是否存在"
type: docs
weight: 620
url: /zh/net/aspose.email.clients.imap/imapclient/existfolder/
---
## ExistFolder(string) {#existfolder_2}

检查此文件夹是否存在

```csharp
public bool ExistFolder(string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 文件夹的名称 |

### 返回值

如果文件夹存在则返回 true，否则返回 false

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(string, out ImapFolderInfo) {#existfolder_3}

检查此文件夹是否存在，如果存在则提取文件夹信息

```csharp
public bool ExistFolder(string folderName, out ImapFolderInfo folderInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 文件夹的名称 |
| folderInfo | ImapFolderInfo& | 文件夹信息 |

### 返回值

如果文件夹存在则返回 true，否则返回 false

### 另请参见

* class [ImapFolderInfo](../../imapfolderinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(IConnection, string) {#existfolder}

检查此文件夹是否存在

```csharp
public bool ExistFolder(IConnection connection, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 文件夹的名称 |

### 返回值

如果文件夹存在则返回 true，否则返回 false

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ExistFolder(IConnection, string, out ImapFolderInfo) {#existfolder_1}

检查此文件夹是否存在，如果存在则提取文件夹信息

```csharp
public bool ExistFolder(IConnection connection, string folderName, out ImapFolderInfo folderInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 文件夹的名称 |
| folderInfo | ImapFolderInfo& | 文件夹信息 |

### 返回值

如果文件夹存在则返回 true，否则返回 false

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapFolderInfo](../../imapfolderinfo/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


