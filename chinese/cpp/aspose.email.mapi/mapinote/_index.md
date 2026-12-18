---
title: "Aspose::Email::Mapi::MapiNote 类"
linktitle: "MapiNote"
articleTitle: "MapiNote"
second_title: "Aspose.Email for C++"
description: "表示一个 MAPI 便笺（\"sticky note\"）项目。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapinote/
---

## MapiNote class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

表示一个 MAPI 便笺（"sticky note"）项目。

此类用作 MapiMessage 的包装器，以简化从 MAPI 属性处理笔记信息的过程。它提供了更直观的接口，用于访问和操作 MAPI 消息中的笔记数据。

以下示例演示如何从 MapiMessage 获取 MapiNote 对象。

```csharp
var msg = MapiMessage.Load("note.msg");
 
// 检查加载的消息是否为受支持的笔记类型
if (msg.SupportedType == MapiItemType.Note)
{
 // 将 MAPI 消息转换为 MapiNote 对象
    var mapiNote = (MapiNote)msg.ToMapiMessageItem();
 
 // 显示一些笔记信息
    Console.WriteLine(mapiNote.Color);
    Console.WriteLine(mapiNote.Body);
}
```

```vb
Dim msg = MapiMessage.Load("note.msg")
 
' Check if the loaded message is a supported note type
If msg.SupportedType = MapiItemType.Note Then
    ' Convert the MAPI message to a MapiNote object
    Dim mapiNote = DirectCast(msg.ToMapiMessageItem(), MapiNote)
 
 ' Display some note info
    Console.WriteLine(mapiNote.Color)
    Console.WriteLine(mapiNote.Body)
End If
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiNote (3 overloads)](./mapinote/) | 初始化 MapiNote 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | 将笔记对象转换为 mapi 消息 |
| [get_Color](./get_color/) | 获取 Note 对象的建议背景颜色 |
| [get_CreationDate](./get_creationdate/) | 获取笔记的创建日期 |
| [get_Height](./get_height/) | 获取可见消息窗口的高度（像素） |
| [get_Width](./get_width/) | 获取可见消息窗口的宽度（像素） |
| [get_XPosition](./get_xposition/) | 获取用户界面在屏幕左边缘显示 Note 对象的距离（像素） |
| [get_YPosition](./get_yposition/) | 获取用户界面在屏幕上边缘显示 Note 对象的距离（像素） |
| [GetUnderlyingMessage](./getunderlyingmessage/) | 检索底层的 MapiMessage 对象。 |
| [Save (2 overloads)](./save/) | 使用指定格式将此 MapiNote 保存到给定流中。 |
| [set_Color](./set_color/) | 设置 Note 对象的建议背景颜色 |
| [set_CreationDate](./set_creationdate/) | 设置笔记的创建日期 |
| [set_Height](./set_height/) | 设置可见消息窗口的高度（像素） |
| [set_Width](./set_width/) | 设置可见消息窗口的宽度（像素） |
| [set_XPosition](./set_xposition/) | 设置用户界面在屏幕左边缘显示 Note 对象的距离（像素） |
| [set_YPosition](./set_yposition/) | 设置用户界面在屏幕上边缘显示 Note 对象的距离（像素） |

