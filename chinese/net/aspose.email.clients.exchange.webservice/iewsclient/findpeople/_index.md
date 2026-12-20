---
title: "IEWSClient.FindPeople"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。查找位于服务器全局地址列表 GAL 中的联系人。"
type: docs
weight: 860
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/findpeople/
---
## FindPeople(string, int) {#findpeople_1}

查找位于服务器全局地址列表 (GAL) 中的联系人。

```csharp
public Contact[] FindPeople(string queryString, int maxNumberOfItems)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryString | 字符串 | 表示联系人搜索条件。 |
| maxNumberOfItems | Int32 | 最大项目数。 |

### 返回值

一个表示联系信息的[`Contact`](../../../aspose.email.personalinfo/contact/)数组。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FindPeople(string, MailQuery, int) {#findpeople}

查找位于服务器上指定用户个人邮箱中的联系人。

```csharp
public Contact[] FindPeople(string folderUri, MailQuery query, int maxNumberOfItems)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 文件夹的 URI。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示联系搜索条件。 |
| maxNumberOfItems | Int32 | 最大项目数。 |

### 返回值

一个表示联系信息的[`Contact`](../../../aspose.email.personalinfo/contact/)数组。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


