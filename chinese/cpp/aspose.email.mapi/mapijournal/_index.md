---
title: "Aspose::Email::Mapi::MapiJournal 类"
linktitle: "MapiJournal"
articleTitle: "MapiJournal"
second_title: "Aspose.Email for C++"
description: "表示一个 MAPI 日志项目。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapijournal/
---

## MapiJournal class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

表示一个 MAPI 日志项目。

此类作为 MapiMessage 的包装器，以简化从 MAPI 属性处理日志信息的过程。它提供了更直观的接口，用于访问和操作 MAPI 消息中的日志数据。

以下示例演示如何从 MapiMessage 获取 MapiJournal 对象。

```csharp
var msg = MapiMessage.Load("journal.msg");
 
// 检查加载的消息是否为受支持的日志类型
if (msg.SupportedType == MapiItemType.Journal)
{
 // 将 MAPI 消息转换为 MapiJournal 对象
    var mapiJournal = (MapiJournal)msg.ToMapiMessageItem();
 
 // 显示一些日志信息
    Console.WriteLine(mapiJournal.StartTime);
    Console.WriteLine(mapiJournal.Description);
}
```

```vb
Dim msg = MapiMessage.Load("journal.msg")
 
' Check if the loaded message is a supported journal type
If msg.SupportedType = MapiItemType.Journal Then
    ' Convert the MAPI message to a MapiJournal object
    Dim mapiJournal = DirectCast(msg.ToMapiMessageItem(), MapiJournal)
 
 ' Display some journal info
    Console.WriteLine(mapiJournal.StartTime)
    Console.WriteLine(mapiJournal.Description)
End If
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiJournal (3 overloads)](./mapijournal/) | 初始化 MapiJournal 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | 将日志对象转换为 mapi 消息 |
| [get_BriefDescription](./get_briefdescription/) | 获取正在记录的活动的简要描述。 |
| [get_Description](./get_description/) | 获取正在记录的活动的描述。 |
| [get_DocumentStatus](./get_documentstatus/) | 获取文档的的状态。 |
| [get_Duration](./get_duration/) | 获取活动的持续时间。 |
| [get_EndTime](./get_endtime/) | 获取活动结束的时间。 |
| [get_Flags](./get_flags/) | 获取包含关于 Journal 对象的元数据的标志。 |
| [get_StartTime](./get_starttime/) | 获取活动开始的时间。 |
| [GetUnderlyingMessage](./getunderlyingmessage/) | 检索底层的 MapiMessage 对象。 |
| [Save (2 overloads)](./save/) | 保存指定的流。 |
| [set_BriefDescription](./set_briefdescription/) | 设置正在记录的活动的简要描述。 |
| [set_Description](./set_description/) | 设置正在记录的活动的描述。 |
| [set_DocumentStatus](./set_documentstatus/) | 设置文档的状态。 |
| [set_EndTime](./set_endtime/) | 设置活动结束的时间。 |
| [set_Flags](./set_flags/) | 设置包含关于 Journal 对象的元数据的标志。 |
| [set_StartTime](./set_starttime/) | 设置活动开始的时间。 |

