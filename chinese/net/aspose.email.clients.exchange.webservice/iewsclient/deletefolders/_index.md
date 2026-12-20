---
title: "IEWSClient.DeleteFolders"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。删除指定的文件夹"
type: docs
weight: 610
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/deletefolders/
---
## DeleteFolders(ExchangeFolderInfoCollection) {#deletefolders}

删除指定的文件夹

```csharp
public void DeleteFolders(ExchangeFolderInfoCollection folders)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | ExchangeFolderInfoCollection | 一个 [`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)，其中包含要删除的文件夹信息 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* 为 `null` |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(StringCollection) {#deletefolders_2}

删除指定的文件夹

```csharp
public void DeleteFolders(StringCollection folderUris)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUris | StringCollection | 文件夹 URI |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* 为 `null` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(ExchangeFolderInfoCollection, bool) {#deletefolders_1}

删除指定的文件夹

```csharp
public void DeleteFolders(ExchangeFolderInfoCollection folders, bool deletePermanently)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | ExchangeFolderInfoCollection | 一个 [`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)，其中包含要删除的文件夹信息 |
| deletePermanently | 布尔 | 指示文件夹是应永久删除还是应移动到 DeletedItems 文件夹 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* 为 `null` |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(StringCollection, bool) {#deletefolders_3}

删除文件夹

```csharp
public void DeleteFolders(StringCollection folderUris, bool deletePermanently)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUris | StringCollection | 文件夹的 Uri |
| deletePermanently | 布尔 | 指示文件夹是应永久删除还是应移动到 DeletedItems 文件夹 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* 为 `null` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


