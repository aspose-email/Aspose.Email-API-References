---
title: "接口 IMapiMessageItem"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.IMapiMessageItem 接口。Outlook 项目、邮件、约会、任务、联系人、笔记、日志条目和分发列表的通用接口"
type: docs
weight: 16730
url: /zh/net/aspose.email.mapi/imapimessageitem/
---
## IMapiMessageItem interface

Outlook 项目的通用接口：邮件、约会、任务、联系人、笔记、日志条目和通讯组列表。

```csharp
public interface IMapiMessageItem
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Body](../../aspose.email.mapi/imapimessageitem/body/) { get; set; } | 获取或设置项目的纯文本正文。 |
| [MessageClass](../../aspose.email.mapi/imapimessageitem/messageclass/) { get; } | 获取项目的消息类，例如 `IPM.Note` 或 `IPM.Contact`。 |
| [Subject](../../aspose.email.mapi/imapimessageitem/subject/) { get; set; } | 获取或设置项目的主题。 |
| [SupportedType](../../aspose.email.mapi/imapimessageitem/supportedtype/) { get; } | 获取项目的类型，由其消息类决定。 |

## 备注

由 [`MapiMessage`](../mapimessage/) 实现，并由从 [`MapiMessageItemBase`](../mapimessageitembase/) 派生的项目类实现。[`ToMapiMessageItem`](../mapimessage/tomapimessageitem/) 返回与消息类匹配的项目类，因此请检查 [`SupportedType`](./supportedtype/) 或结果的运行时类型。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


