---
title: "IAsyncEwsClient.ListContactsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。列出位于服务器上指定文件夹中的联系人"
type: docs
weight: 420
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listcontactsasync/
---
## IAsyncEwsClient.ListContactsAsync method

列出服务器上位于指定文件夹中的联系人。

```csharp
public Task<IEnumerable<MapiContact>> ListContactsAsync(string folderUri, 
    IEnumerable<PropertyDescriptor> mapiProperties = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于搜索联系人的文件夹。 |
| mapiProperties | IEnumerable`1 | 所需的额外 MAPI 属性。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

一个读取的 [`MapiContact`](../../../aspose.email.mapi/mapicontact/) 数组，表示联系信息。

### 另请参见

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


