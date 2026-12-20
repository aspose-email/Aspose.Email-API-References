---
title: "IEWSClient.ListContacts"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。列出服务器上指定文件夹中的联系人"
type: docs
weight: 1090
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/listcontacts/
---
## ListContacts(string) {#listcontacts}

列出服务器上指定文件夹中的联系人

```csharp
public MapiContact[] ListContacts(string folderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 文件夹的 URI |

### 返回值

一个已读取的 [`MapiContact`](../../../aspose.email.mapi/mapicontact/) 数组，表示联系信息

### 另请参见

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListContacts(string, IEnumerable&lt;PropertyDescriptor&gt;) {#listcontacts_1}

列出服务器上指定文件夹中的联系人

```csharp
public MapiContact[] ListContacts(string folderUri, IEnumerable<PropertyDescriptor> mapiProperties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于搜索联系人的文件夹 |
| mapiProperties | IEnumerable`1 | 所需的附加 MAPI 属性 |

### 返回值

一个已读取的 [`MapiContact`](../../../aspose.email.mapi/mapicontact/) 数组，表示联系信息

### 另请参见

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


