---
title: "MessageObject.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MessageObject 方法。将当前消息对象保存到指定文件"
type: docs
weight: 70
url: /zh/net/aspose.email.mapi.msg/messageobject/save/
---
## Save(string, MessageObjectSaveFormat) {#save_1}

将当前消息对象保存到指定的文件。

```csharp
public void Save(string fileName, MessageObjectSaveFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的名称。 |
| 格式 | MessageObjectSaveFormat | 输出数据的格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 如果 *format* 值无效。 |

## 备注

此外，可能会抛出与 String) 调用相同的一组异常。

### 另请参见

* enum [MessageObjectSaveFormat](../../messageobjectsaveformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, MessageObjectSaveFormat) {#save}

将当前消息对象保存到指定的流。

```csharp
public void Save(Stream stream, MessageObjectSaveFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| 格式 | MessageObjectSaveFormat | 输出数据的格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *stream* 为 null。 |
| ArgumentOutOfRangeException | 如果 *format* 值无效。 |

### 另请参见

* enum [MessageObjectSaveFormat](../../messageobjectsaveformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)


