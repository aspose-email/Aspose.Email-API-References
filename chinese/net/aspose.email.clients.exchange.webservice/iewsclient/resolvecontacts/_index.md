---
title: "IEWSClient.ResolveContacts"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。解析模糊的邮箱显示名称。注意，返回的联系人最大数量为 100。这是所使用的 Exchange 命令的限制。"
type: docs
weight: 1370
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/
---
## ResolveContacts(string) {#resolvecontacts}

解析模糊的邮箱显示名称。注意：返回的联系人最大数量为 100。这是所使用的 Exchange 命令的限制。

```csharp
public Contact[] ResolveContacts(string unresolvedEntry)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| unresolvedEntry | 字符串 | 要解析的联系人的名称。 |

### 返回值

一个包含 [`Contact`](../../../aspose.email.personalinfo/contact/) 对象的数组。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ResolveContacts(string, ExchangeListContactsOptions) {#resolvecontacts_1}

解析模糊的电子邮件地址和显示名称。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。

```csharp
public Contact[] ResolveContacts(string unresolvedEntry, ExchangeListContactsOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| unresolvedEntry | 字符串 | 要解析的联系人的名称 |
| options | ExchangeListContactsOptions | 枚举联系人列表选项 |

### 返回值

表示联系人信息的 Contacts

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *unresolvedEntry* 为 `null` 或 `empty` |

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


