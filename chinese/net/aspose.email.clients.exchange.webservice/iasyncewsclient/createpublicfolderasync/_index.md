---
title: "IAsyncEwsClient.CreatePublicFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。在根公共文件夹中创建指定的公共文件夹"
type: docs
weight: 130
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createpublicfolderasync/
---
## CreatePublicFolderAsync(string, ExchangeFolderPermissionCollection, ExchangeFolderType, string, CancellationToken) {#createpublicfolderasync}

在根公共文件夹中创建指定的公共文件夹。

```csharp
public Task<ExchangeFolderInfo> CreatePublicFolderAsync(string name, 
    ExchangeFolderPermissionCollection permissions, ExchangeFolderType folderType, 
    string parentFolderUri = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 新文件夹的名称 |
| permissions | ExchangeFolderPermissionCollection | 新文件夹的权限 |
| folderType | ExchangeFolderType | 文件夹类型 |
| parentFolderUri | 字符串 | 父文件夹的 URI |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

返回文件夹信息

### 另请参见

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* enum [ExchangeFolderType](../../../aspose.email.clients.exchange/exchangefoldertype/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreatePublicFolderAsync(string, ExchangeFolderPermissionCollection, string, CancellationToken) {#createpublicfolderasync_1}

在根公共文件夹中创建指定的公共文件夹。

```csharp
public Task<ExchangeFolderInfo> CreatePublicFolderAsync(string name, 
    ExchangeFolderPermissionCollection permissions, string parentFolderUri = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 新文件夹的名称 |
| permissions | ExchangeFolderPermissionCollection | 新文件夹的权限 |
| parentFolderUri | 字符串 | 父文件夹的 URI |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

返回文件夹信息

### 另请参见

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


