---
title: "Aspose::Email::Mapi::Msg::MessageObject 类"
linktitle: "MessageObject"
articleTitle: "MessageObject"
second_title: "Aspose.Email for C++"
description: "表示 Outlook 邮件对象。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi.msg/messageobject/
---

## MessageObject class

**Inherits:** Aspose::Email::Mapi::Msg::IMessageObjectPropertyContainer

表示 Outlook 邮件对象。评估限制：在加载消息时仅读取 1 个附件和 1 个收件人，保存消息时将添加水印。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MessageObject (3 overloads)](./messageobject/) | 初始化 MessageObject 类的新实例，内部用于嵌入式消息。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_Attachments](./get_attachments/) | 获取 MessageObject 的附件。 |
| [get_Codepage](./get_codepage/) | 获取用于在使用 MapiType::PT_STRING8 类型时对字符串属性进行编码/解码的代码页。 |
| [get_Properties](./get_properties/) | 获取 MessageObject 的属性。 |
| [get_Recipients](./get_recipients/) | 获取 MessageObject 的收件人。 |
| [GetIdForNamedProperty](./getidfornamedproperty/) | 获取用于命名属性的 ID，命名属性是特殊属性，其 ID 应在范围 [0x8000,0xfffe] 内，且从 0x8000 起顺序对齐。使用此方法查找可用的 ID，因为自行计算可能很困难。 |
| [Save (2 overloads)](./save/) | 将当前消息对象保存到指定的流中。 |

