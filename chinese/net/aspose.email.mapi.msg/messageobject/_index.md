---
title: "类 MessageObject"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.Msg.MessageObject 类。表示 Outlook 消息对象。评估限制为在加载消息时仅读取 1 个附件和 1 个收件人，保存消息时将添加水印"
type: docs
weight: 17790
url: /zh/net/aspose.email.mapi.msg/messageobject/
---
## MessageObject class

表示 Outlook 邮件对象。评估限制：加载消息时仅读取 1 个附件和 1 个收件人，保存消息时将添加水印。

```csharp
public sealed class MessageObject : IMessageObjectPropertyContainer
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MessageObject](messageobject/#constructor)(Stream, MessageObjectLoadFormat) | 初始化 `MessageObject` 类的新实例。 |
| [MessageObject](messageobject/#constructor_1)(string, MessageObjectLoadFormat) | 初始化 `MessageObject` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Attachments](../../aspose.email.mapi.msg/messageobject/attachments/) { get; } | 获取 `MessageObject` 的附件。 |
| [Codepage](../../aspose.email.mapi.msg/messageobject/codepage/) { get; } | 获取用于在使用 PT_STRING8 类型时对字符串属性进行编码/解码的代码页。 |
| [Properties](../../aspose.email.mapi.msg/messageobject/properties/) { get; } | 获取 `MessageObject` 的属性。 |
| [Recipients](../../aspose.email.mapi.msg/messageobject/recipients/) { get; } | 获取 `MessageObject` 的收件人。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetIdForNamedProperty](../../aspose.email.mapi.msg/messageobject/getidfornamedproperty/)() | 获取用于命名属性的 id，命名属性是特殊属性，其 id 应在范围 [0x8000,0xfffe] 内，从 0x8000 开始顺序对齐。使用此方法查找可用的 id，因为自行计算可能很困难。 |
| [Save](../../aspose.email.mapi.msg/messageobject/save/#save)(Stream, MessageObjectSaveFormat) | 将当前消息对象保存到指定的流。 |
| [Save](../../aspose.email.mapi.msg/messageobject/save/#save_1)(string, MessageObjectSaveFormat) | 将当前消息对象保存到指定的文件。 |

### 另请参见

* interface [IMessageObjectPropertyContainer](../imessageobjectpropertycontainer/)
* namespace [Aspose.Email.Mapi.Msg](../../aspose.email.mapi.msg/)
* assembly [Aspose.Email](../../)


