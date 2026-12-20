---
title: "MapiPropertyFlags"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 120
url: /zh/python-net/aspose.email.mapi.msg/mapipropertyflags/
---

## MapiPropertyFlags enumeration

表示可以在 MAPI 属性上设置的标志。

## Members
| 成员名称 | 描述 |
| :- | :- |
| MANDATORY | 如果此标志被设置在属性上，则该属性 **MUST NOT** 从 .msg 文件中删除（无论它位于哪个存储中），实现必须在任何尝试这样做时返回错误。此标志在实现依赖该属性一旦写入 .msg 文件后始终存在的情况下被设置。 |
| READABLE | 如果此标志未在属性上设置，则该属性 **MUST** 不得从 .msg 文件中读取，且实现必须在任何尝试读取时返回错误。此标志在所有属性上默认设置，除非有实现特定的原因阻止属性从 .msg 文件中读取。 |
| WRITABLE | 如果此标志未在属性上设置，则该属性 **MUST** 不得被修改或删除，且实现必须在任何尝试这样做时返回错误。此标志在实现依赖属性可写的情况下被设置。 |

### 另请参阅

* namespace [aspose.email.mapi.msg](/email/python-net/aspose.email.mapi.msg/)
* assembly [Aspose.Email](/email/python-net/)

