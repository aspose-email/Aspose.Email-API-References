---
title: "MessageObject.MessageObject"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MessageObject 构造函数。初始化 MessageObject 类的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email.mapi.msg/messageobject/messageobject/
---
## MessageObject(Stream, MessageObjectLoadFormat) {#constructor}

初始化 [`MessageObject`](../) 类的新实例。

```csharp
public MessageObject(Stream stream, MessageObjectLoadFormat loadFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于初始化此对象的流。 |
| loadFormat | MessageObjectLoadFormat | 消息对象存储的源格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果给定的流为 null。 |
| ArgumentOutOfRangeException | 如果指定的 *loadFormat* 不受支持。 |

### 另请参见

* enum [MessageObjectLoadFormat](../../messageobjectloadformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)

---

## MessageObject(string, MessageObjectLoadFormat) {#constructor_1}

初始化 [`MessageObject`](../) 类的新实例。

```csharp
public MessageObject(string fileName, MessageObjectLoadFormat loadFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要读取的文件名。 |
| loadFormat | MessageObjectLoadFormat | 消息对象存储的源格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 如果指定的 *loadFormat* 不受支持。 |

## 备注

此外，可能会抛出与 FileMode) 调用相同的一组异常。

### 另请参见

* enum [MessageObjectLoadFormat](../../messageobjectloadformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)


