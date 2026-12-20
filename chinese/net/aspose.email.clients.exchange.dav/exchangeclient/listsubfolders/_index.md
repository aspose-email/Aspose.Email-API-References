---
title: "ExchangeClient.ListSubFolders"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。获取父级的子公共文件夹集合"
type: docs
weight: 310
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/listsubfolders/
---
## ListSubFolders(ExchangeFolderInfo) {#listsubfolders}

获取父项的子公共文件夹集合

```csharp
public ExchangeFolderInfoCollection ListSubFolders(ExchangeFolderInfo parentFolder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolder | ExchangeFolderInfo | 父级 [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/) |

### 返回值

[`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) that contains subfolders from the parent folder

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListSubFolders(string) {#listsubfolders_1}

获取父项的子文件夹集合

```csharp
public ExchangeFolderInfoCollection ListSubFolders(string parentFolderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹的 uri |

### 返回值

[`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) that contains subfolders from the parent folder

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* 为 `null` 或 `empty` |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


