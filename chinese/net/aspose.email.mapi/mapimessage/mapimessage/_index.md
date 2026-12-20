---
title: "MapiMessage.MapiMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 构造函数。初始化 MapiMessage 类的一个新实例，一个空消息"
type: docs
weight: 10
url: /zh/net/aspose.email.mapi/mapimessage/mapimessage/
---
## MapiMessage() {#constructor}

初始化 [`MapiMessage`](../) 类的一个新实例：一个空消息。

```csharp
public MapiMessage()
```

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## MapiMessage(OutlookMessageFormat) {#constructor_1}

初始化 [`MapiMessage`](../) 类的一个新实例：在指定格式中的空消息。

```csharp
public MapiMessage(OutlookMessageFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 格式 | OutlookMessageFormat | 消息的格式：Unicode 或 ANSI。 |

### 另请参见

* enum [OutlookMessageFormat](../../outlookmessageformat/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## MapiMessage(string, string, string, string, OutlookMessageFormat) {#constructor_3}

初始化 [`MapiMessage`](../) 类的一个新实例，包含发件人、收件人、主题和正文，使用指定的格式。

```csharp
public MapiMessage(string from, string to, string subject, string body, OutlookMessageFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | 字符串 | 发件人的地址。 |
| to | 字符串 | 收件人（To）的地址，以分号 (`;`) 分隔。 |
| 主题 | 字符串 | 主题。 |
| 正文 | 字符串 | 纯文本正文。 |
| 格式 | OutlookMessageFormat | 消息的格式：Unicode 或 ANSI。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *to* 为 `null` 或为空。 |
| ArgumentException | 在 *from* 或 *to* 中的地址无效。 |
| InvalidEnumArgumentException | *format* 不是有效值。 |

### 另请参见

* enum [OutlookMessageFormat](../../outlookmessageformat/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## MapiMessage(string, string, string, string) {#constructor_2}

初始化 [`MapiMessage`](../) 类的一个新实例，包含发件人、收件人、主题和正文，使用 Unicode 格式。

```csharp
public MapiMessage(string from, string to, string subject, string body)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | 字符串 | 发件人的地址。 |
| to | 字符串 | 收件人（To）的地址，以分号 (`;`) 分隔。 |
| 主题 | 字符串 | 主题。 |
| 正文 | 字符串 | 纯文本正文。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *to* 为 `null` 或为空。 |
| ArgumentException | 在 *from* 或 *to* 中的地址无效。 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


