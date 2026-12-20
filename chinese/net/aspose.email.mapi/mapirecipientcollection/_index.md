---
title: "类 MapiRecipientCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiRecipientCollection 类。Outlook 项目的收件人"
type: docs
weight: 17590
url: /zh/net/aspose.email.mapi/mapirecipientcollection/
---
## MapiRecipientCollection class

Outlook 项目的收件人。

```csharp
public class MapiRecipientCollection : Collection<MapiRecipient>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiRecipientCollection](mapirecipientcollection/)() | 初始化 `MapiRecipientCollection` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.mapi/mapirecipientcollection/add/#add_2)(MapiRecipient) | 将现有收件人添加到集合的末尾。 |
| [Add](../../aspose.email.mapi/mapirecipientcollection/add/#add)(string, string, MapiRecipientType) | 添加收件人。 |
| [Add](../../aspose.email.mapi/mapirecipientcollection/add/#add_1)(string, string, string, MapiRecipientType) | 添加具有指定类型地址的收件人。 |
| [Insert](../../aspose.email.mapi/mapirecipientcollection/insert/#insert)(int, MapiRecipient) | 在指定位置插入收件人。 |

## 示例

此示例向消息添加收件人、抄送和密送。

[C#]

```csharp
using (var msg = new MapiMessage("from@domain.com", "to@domain.com", "Report", "The report is attached."))
{
    msg.Recipients.Add("cc@domain.com", "Copy Recipient", MapiRecipientType.MAPI_CC);
    msg.Recipients.Add("bcc@domain.com", "Hidden Recipient", MapiRecipientType.MAPI_BCC);

    foreach (MapiRecipient recipient in msg.Recipients)
    {
        Console.WriteLine($"{recipient.RecipientType}: {recipient.DisplayName} <{recipient.EmailAddress}>");
    }

    msg.Save("report.msg");
}
```

[Visual Basic]

```csharp
Using msg = New MapiMessage("from@domain.com", "to@domain.com", "Report", "The report is attached.")
    msg.Recipients.Add("cc@domain.com", "Copy Recipient", MapiRecipientType.MAPI_CC)
    msg.Recipients.Add("bcc@domain.com", "Hidden Recipient", MapiRecipientType.MAPI_BCC)

    For Each recipient As MapiRecipient In msg.Recipients
        Console.WriteLine($"{recipient.RecipientType}: {recipient.DisplayName} <{recipient.EmailAddress}>")
    Next

    msg.Save("report.msg")
End Using
```

### 另请参见

* class [MapiRecipient](../mapirecipient/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


