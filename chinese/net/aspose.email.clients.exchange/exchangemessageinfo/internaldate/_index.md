---
title: "ExchangeMessageInfo.InternalDate"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeMessageInfo 属性。服务器上消息的内部日期和时间。这不是 RFC2822 头部中的日期和时间，而是反映消息接收时间的日期和时间。对于通过 SMTP 递送的消息，这应当是根据 SMTP 定义的消息最终递送的日期和时间。对于通过 IMAP4rev1 COPY 命令递送的消息，这应当是源消息的内部日期和时间。对于通过 IMAP4rev1 APPEND 命令递送的消息，这应当是 APPEND 命令描述中指定的日期和时间。所有其他情况由实现决定。"
type: docs
weight: 30
url: /zh/net/aspose.email.clients.exchange/exchangemessageinfo/internaldate/
---
## ExchangeMessageInfo.InternalDate property

服务器上消息的内部日期和时间。这不是 [RFC-2822] 头部中的日期和时间，而是反映消息何时被接收的日期和时间。- 对于通过 [SMTP] 递送的消息，这应该是根据 [SMTP] 定义的消息最终递送的日期和时间。- 对于通过 IMAP4rev1 COPY 命令递送的消息，这应该是源消息的内部日期和时间。- 对于通过 IMAP4rev1 APPEND 命令递送的消息，这应该是 APPEND 命令描述中指定的日期和时间。- 其他所有情况均由实现定义。

```csharp
public virtual DateTime InternalDate { get; }
```

### 另请参见

* class [ExchangeMessageInfo](../)
* namespace [Aspose.Email.Clients.Exchange](../../exchangemessageinfo/)
* assembly [Aspose.Email](../../../)


