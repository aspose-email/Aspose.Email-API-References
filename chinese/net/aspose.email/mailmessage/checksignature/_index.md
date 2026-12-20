---
title: "MailMessage.CheckSignature"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。验证 EML 文件中消息的签名"
type: docs
weight: 580
url: /zh/net/aspose.email/mailmessage/checksignature/
---
## CheckSignature(string) {#checksignature_1}

验证 EML 文件中消息的签名。

```csharp
public static bool CheckSignature(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | EML 文件的路径。 |

### 返回值

`true` 如果签名有效；否则为 `false`。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *fileName* 为 `null` 或 `empty`。 |
| FileNotFoundException | 文件不存在。 |
| NotSupportedException | 不支持该签名类型。 |
| InvalidOperationException | 消息未签名，或未指定签名类型。 |

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(Stream) {#checksignature}

验证从流中读取的 EML 格式消息的签名。

```csharp
public static bool CheckSignature(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 返回值

`true` 如果签名有效；否则为 `false`。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | 不支持该签名类型。 |
| InvalidOperationException | 消息未签名，或未指定签名类型。 |

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature()

验证邮件的签名。

```csharp
public virtual X509Certificate2[] CheckSignature()
```

### 返回值

签名者的证书。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 消息未签名，或签名无效。 |

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


