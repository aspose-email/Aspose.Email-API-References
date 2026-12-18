---
title: "Aspose::Email::Clients::EmailClient::CreateConnection 方法"
linktitle: "CreateConnection"
articleTitle: "CreateConnection"
second_title: "Aspose.Email for C++"
description: "创建新的独立连接用于未关联线程的操作（非默认连接）。"
type: docs
weight: 30
url: /zh/cpp/aspose.email.clients/emailclient/createconnection/
---

## CreateConnection (1 of 2) {#createconnection_1}

为未关联线程的操作（非默认连接）创建新的独立连接。此方法的调用方式类似于调用 CreateConnection(createAsDefaultConnection = false)。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档了解更多信息。

**Returns:** Returns connection object

```cpp
CreateConnection()
```

---

## CreateConnection (2 of 2) {#createconnection_2}

创建新的（默认或独立）连接用于操作。请在文档中查看更多关于 EmailClient.ConnectionAsgmtMode 属性的信息。

**Returns:** Returns connection object

```cpp
CreateConnection(bool createAsDefaultConnection)
```

| 参数 | 描述 |
| --- | --- |
| createAsDefaultConnection | 指示是否需要为当前线程创建默认连接 |

