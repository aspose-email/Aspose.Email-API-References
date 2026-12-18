---
title: "MapiItemType 枚举"
linktitle: "MapiItemType"
articleTitle: "MapiItemType"
second_title: "Aspose.Email for C++"
description: "表示一种 MAPI 项目类型，可显式转换为从 IMapiMessageItem 接口派生的相应类的对象。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapiitemtype/
---

## MapiItemType enumeration (8 values)

表示一种 MAPI 项目类型，可显式转换为从 IMapiMessageItem 接口派生的相应类的对象。

| 值 | 描述 |
| --- | --- |
| 无 | 不支持的类型。MapiMessage 无法转换为适当的项目类型。 |
| 消息 | 电子邮件消息。此类型无需转换。 |
| 联系人 | 联系人项。可以转换为 MapiContact。if (mapiMessage.SupportedType == MapiItemType.Contact ) { var contact = ( MapiContact )mapiMessage.ToMapiMessageItem(); } |
| 日历 | 日历项。可以转换为 MapiCalendar。if (mapiMessage.SupportedType == MapiItemType.Calendar ) { var calendar = ( MapiCalendar )mapiMessage.ToMapiMessageItem(); } |
| DistList | 一个通讯组列表。可以转换为 MapiDistributionList . if (mapiMessage.SupportedType == MapiItemType.DistList) { var distList = ( MapiDistributionList )mapiMessage.ToMapiMessageItem(); } |
| 日志 | 一个日志条目。可以转换为 MapiJournal . if (mapiMessage.SupportedType == MapiItemType.Journal) { var journal = ( MapiJournal )mapiMessage.ToMapiMessageItem(); } |
| 备注 | 一个便签。可以转换为 MapiNote . if (mapiMessage.SupportedType == MapiItemType.Note ) { var note = ( MapiNote )mapiMessage.ToMapiMessageItem(); } |
| 任务 | 一个任务项。可以转换为 MapiTask . if (mapiMessage.SupportedType == MapiItemType.Task ) { var task = ( MapiTask )mapiMessage.ToMapiMessageItem(); } |

