---
title: "Aspose::Email::Mapi::MapiDistributionList 类"
linktitle: "MapiDistributionList"
articleTitle: "MapiDistributionList"
second_title: "Aspose.Email for C++"
description: "表示一个 MAPI 通讯组项目。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapidistributionlist/
---

## MapiDistributionList class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

表示一个 MAPI 通讯组项目。

此类充当 MapiMessage 的包装器，以简化处理来自 MAPI 属性的分发列表信息的过程。它提供了更直观的接口，用于在 MAPI 消息中访问和操作分发列表数据。

以下示例演示如何从 MapiMessage 获取 MapiDistributionList 对象。

```csharp
var msg = MapiMessage.Load("distributionList.msg");
 
// 检查加载的消息是否为受支持的分发列表类型
if (msg.SupportedType == MapiItemType.DistList)
{
 // 将 MAPI 消息转换为 MapiDistributionList 对象
    var mapiDistributionList = (MapiDistributionList)msg.ToMapiMessageItem();
 
 // 显示一些分发列表信息
    Console.WriteLine(mapiDistributionList.DisplayName);
    Console.WriteLine(mapiDistributionList.Members.Count);
}
```

```vb
Dim msg = MapiMessage.Load("distributionList.msg")
 
' Check if the loaded message is a supported distribution list type
If msg.SupportedType = MapiItemType.DistList Then
    ' Convert the MAPI message to a MapiDistributionList object
    Dim mapiDistributionList = DirectCast(msg.ToMapiMessageItem(), MapiDistributionList)
 
 ' Display some distribution list info
    Console.WriteLine(mapiDistributionList.DisplayName)
    Console.WriteLine(mapiDistributionList.Members.Count)
End If
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiDistributionList (3 overloads)](./mapidistributionlist/) | 初始化 MapiDistributionList 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | 将联系人对象转换为 MAPI 消息 |
| [FromVCF (2 overloads)](./fromvcf/) | 从 VCF 流加载 MapiDistributionList。 |
| [get_DisplayName](./get_displayname/) | 获取个人分发列表的用户可见名称。 |
| [get_Members](./get_members/) | 获取个人分发列表成员的列表。 |
| [GetUnderlyingMessage](./getunderlyingmessage/) | 检索底层的 MapiMessage 对象。 |
| [Save (4 overloads)](./save/) | 保存指定的流。 |
| [set_DisplayName](./set_displayname/) | 设置个人分发列表的用户可见名称。 |

