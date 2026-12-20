---
title: "IAsyncEwsClient.ListSubFoldersByPageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。使用分页在给定的父文件夹中搜索指定的文件夹。方法支持分页。"
type: docs
weight: 490
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listsubfoldersbypageasync/
---
## IAsyncEwsClient.ListSubFoldersByPageAsync method

在给定的父文件夹中使用分页搜索指定文件夹。方法支持分页。

```csharp
public Task<ExchangeFolderPageInfo> ListSubFoldersByPageAsync(string parentFolderUri, 
    PageInfo page, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹 URI |
| 页面 | PageInfo | 页面信息 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

如果指定了文件夹名称，则返回包含找到的文件夹的 [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)；否则，返回所有子文件夹。

### 另请参见

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


