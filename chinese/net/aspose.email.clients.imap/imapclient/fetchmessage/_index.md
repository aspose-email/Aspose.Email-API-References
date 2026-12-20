---
title: "ImapClient.FetchMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。获取消息"
type: docs
weight: 660
url: /zh/net/aspose.email.clients.imap/imapclient/fetchmessage/
---
## FetchMessage(IConnection, int) {#fetchmessage}

获取消息

```csharp
public MailMessage FetchMessage(IConnection connection, int sequenceNumber)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(IConnection, int, bool) {#fetchmessage_1}

获取消息

```csharp
public MailMessage FetchMessage(IConnection connection, int sequenceNumber, bool ignoreAttachment)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumber | Int32 | 消息的序列号 |
| ignoreAttachment | 布尔 | 一个定义是否不加载附件的值。如果设置为 `true`，则仅获取消息头、消息体和附件信息。附件内容不被加载 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(int) {#fetchmessage_3}

获取消息

```csharp
public MailMessage FetchMessage(int sequenceNumber)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(int, bool) {#fetchmessage_4}

获取消息

```csharp
public MailMessage FetchMessage(int sequenceNumber, bool ignoreAttachment)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | Int32 | 消息的序列号 |
| ignoreAttachment | 布尔 | 一个定义是否不加载附件的值。如果设置为 `true`，则仅获取消息头、消息体和附件信息。附件内容不被加载 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(IConnection, string) {#fetchmessage_2}

获取消息

```csharp
public MailMessage FetchMessage(IConnection connection, string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uniqueId | 字符串 | 消息的唯一标识符 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(string) {#fetchmessage_5}

获取消息

```csharp
public MailMessage FetchMessage(string uniqueId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | 字符串 | 消息的唯一标识符 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


