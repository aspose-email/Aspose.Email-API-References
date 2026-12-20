---
title: "MailMessage.ValidateMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。验证 eml 消息是否符合 MIME 规范"
type: docs
weight: 600
url: /zh/net/aspose.email/mailmessage/validatemessage/
---
## ValidateMessage(string) {#validatemessage_1}

验证 eml 消息是否符合 MIME 规范。

```csharp
public static EmlValidationErrorCollection ValidateMessage(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件名（eml）。 |

### 返回值

一个包含已发现验证错误消息的 [`EmlValidationErrorCollection`](../../emlvalidationerrorcollection/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *fileName* 为 `null` 或 `empty`。 |
| FileNotFoundException | 指定的 *fileName* 不存在。 |

### 另请参见

* class [EmlValidationErrorCollection](../../emlvalidationerrorcollection/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## ValidateMessage(Stream) {#validatemessage}

验证 eml 消息是否符合 MIME 规范。

```csharp
public static EmlValidationErrorCollection ValidateMessage(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 一个包含 eml 格式消息的流。 |

### 返回值

一个包含已发现验证错误消息的 [`EmlValidationErrorCollection`](../../emlvalidationerrorcollection/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |

### 另请参见

* class [EmlValidationErrorCollection](../../emlvalidationerrorcollection/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


