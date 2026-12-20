---
title: "ImapClient.ListFolders"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。获取邮箱中文件夹的列表"
type: docs
weight: 840
url: /zh/net/aspose.email.clients.imap/imapclient/listfolders/
---
## ListFolders(IConnection) {#listfolders_1}

获取邮箱中的文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(IConnection connection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(IConnection, string) {#listfolders_3}

获取指定文件夹中的子文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(IConnection connection, string parentFolder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| parentFolder | 字符串 | 文件夹的名称 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(IConnection, bool) {#listfolders_2}

获取邮箱中的文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(IConnection connection, bool loadFullInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| loadFullInfo | 布尔 | 如果为 true，表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders() {#listfolders}

获取邮箱中的文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders()
```

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(string) {#listfolders_7}

获取指定文件夹中的子文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(string parentFolder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolder | 字符串 | 文件夹的名称 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(bool) {#listfolders_6}

获取邮箱中的文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(bool loadFullInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| loadFullInfo | 布尔 | 如果为 true，表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(string, bool) {#listfolders_8}

获取指定文件夹中的子文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(string parentFolder, bool loadFullInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolder | 字符串 | 文件夹的名称 |
| loadFullInfo | 布尔 | 如果为 true，表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(IConnection, string, bool) {#listfolders_4}

获取指定文件夹中的子文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(IConnection connection, string parentFolder, 
    bool loadFullInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| parentFolder | 字符串 | 文件夹的名称 |
| loadFullInfo | 布尔 | 如果为 true，表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(string, bool, ListFoldersOptions, ListFoldersReturnOptions) {#listfolders_9}

获取指定文件夹中的子文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(string parentFolder, bool loadFullInfo, 
    ListFoldersOptions options, ListFoldersReturnOptions returnOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolder | 字符串 | 文件夹的名称 |
| loadFullInfo | 布尔 | 如果为 true，表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |
| options | ListFoldersOptions | 操作选项 |
| returnOptions | ListFoldersReturnOptions | 返回操作选项 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* enum [ListFoldersOptions](../../listfoldersoptions/)
* enum [ListFoldersReturnOptions](../../listfoldersreturnoptions/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(IConnection, string, bool, ListFoldersOptions, ListFoldersReturnOptions) {#listfolders_5}

获取指定文件夹中的子文件夹列表

```csharp
public ImapFolderInfoCollection ListFolders(IConnection connection, string parentFolder, 
    bool loadFullInfo, ListFoldersOptions options, ListFoldersReturnOptions returnOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| parentFolder | 字符串 | 文件夹的名称 |
| loadFullInfo | 布尔 | 如果为 true，表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |
| options | ListFoldersOptions | 操作选项 |
| returnOptions | ListFoldersReturnOptions | 返回操作选项 |

### 返回值

ImapFolderInfo 对象的集合

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* enum [ListFoldersOptions](../../listfoldersoptions/)
* enum [ListFoldersReturnOptions](../../listfoldersreturnoptions/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


