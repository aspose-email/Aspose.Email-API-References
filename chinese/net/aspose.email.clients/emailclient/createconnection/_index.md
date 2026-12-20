---
title: "EmailClient.CreateConnection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmailClient 方法。创建一个新的独立连接，用于与线程不关联且非默认连接的操作。此方法的调用方式类似于调用 CreateConnectioncreateAsDefaultConnection false。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档以获取更多信息。"
type: docs
weight: 280
url: /zh/net/aspose.email.clients/emailclient/createconnection/
---
## CreateConnection() {#createconnection}

为未关联线程的操作创建新的独立连接（非默认连接）。此方法的调用方式类似于调用 CreateConnection(createAsDefaultConnection = false)。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。

```csharp
public virtual IConnection CreateConnection()
```

### 返回值

返回连接对象

### 另请参见

* interface [IConnection](../../iconnection/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)

---

## CreateConnection(bool) {#createconnection_1}

为操作创建新的（默认或独立）连接。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。

```csharp
public virtual IConnection CreateConnection(bool createAsDefaultConnection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| createAsDefaultConnection | 布尔 | 指示是否需要为当前线程创建默认连接 |

### 返回值

返回连接对象

### 另请参见

* interface [IConnection](../../iconnection/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)


