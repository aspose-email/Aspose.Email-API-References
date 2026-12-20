---
title: "IAsyncEwsClient.ListSubFoldersAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。获取父文件夹下的子文件夹集合"
type: docs
weight: 480
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listsubfoldersasync/
---
## IAsyncEwsClient.ListSubFoldersAsync method

获取父项的子文件夹集合

```csharp
public Task<ExchangeFolderInfoCollection> ListSubFoldersAsync(string mailbox, 
    string parentFolderUri, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailbox | 字符串 | 用于初始化文件夹 ID 类的邮箱。 |
| parentFolderUri | 字符串 | 一个父文件夹 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

[`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) that contains subfolders from the parent folder

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


