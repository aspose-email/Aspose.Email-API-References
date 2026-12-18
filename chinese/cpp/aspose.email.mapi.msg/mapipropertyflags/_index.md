---
title: "MapiPropertyFlags 枚举"
linktitle: "MapiPropertyFlags"
articleTitle: "MapiPropertyFlags"
second_title: "Aspose.Email for C++"
description: "表示可在 MAPI 属性上设置的标志。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi.msg/mapipropertyflags/
---

## MapiPropertyFlags enumeration (3 values)

表示可在 MAPI 属性上设置的标志。

| 值 | 描述 |
| --- | --- |
| PROPATTR_MANDATORY | 如果此标志对某属性被设置，则该属性不得从 .msg 文件中删除（无论其位于哪个存储），并且实现必须在任何尝试删除时返回错误。当实现依赖于该属性一旦写入 .msg 文件后始终存在的情况下，会设置此标志。 |
| PROPATTR_READABLE | 如果此标志未在某属性上设置，则该属性不得从 .msg 文件中读取，且实现必须在任何尝试读取时返回错误。除非存在实现特定的原因阻止读取，否则此标志会在所有属性上设置。 |
| PROPATTR_WRITABLE | 如果此标志未在属性上设置，则该属性必须不能被修改或删除，且实现必须在任何尝试这样做时返回错误。此标志在实现依赖属性可写的情况下设置。 |

