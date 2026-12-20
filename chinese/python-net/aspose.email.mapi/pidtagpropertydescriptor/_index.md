---
title: "PidTagPropertyDescriptor"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 790
url: /zh/python-net/aspose.email.mapi/pidtagpropertydescriptor/
---

## PidTagPropertyDescriptor class

类包含属性描述信息。

PidTagPropertyDescriptor 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| PidTagPropertyDescriptor(id, type) | 初始化 PidTagPropertyDescriptor 类的新实例 |
| PidTagPropertyDescriptor(canonical_name, id, type) | 初始化 PidTagPropertyDescriptor 类的新实例 |
| PidTagPropertyDescriptor(canonical_name, name, id, type) | 初始化 PidTagPropertyDescriptor 类的新实例 |
| PidTagPropertyDescriptor(tag) | 初始化 PidTagPropertyDescriptor 类的新实例 |
| PidTagPropertyDescriptor(canonical_name, name, tag) | 初始化 PidTagPropertyDescriptor 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| use_8_bit_string_as_unicode | 指定是否应将 PropertyDataType.String8 解释为 PropertyDataType.String |
| data_type | 属性值类型，如 [MS-OXCDATA] 中所述，指定属性允许的值的类型。 |
| multiple_values_data_type | 指示数据类型是否包含多个值 |
| canonical_name | 文档中用于引用属性的名称。<br/>            标准名称的前缀标识属性对实现者的基本特性。<br/>            标准命名结构使用三类前缀来标记标准属性名称：<br/>            * PidLid 前缀：通过无符号 32 位数量以及属性集标识的属性。<br/>            * PidName 前缀：通过字符串名称以及属性集标识的属性。<br/>            * PidTag 前缀：通过无符号 16 位数量标识的属性。 |
| name | 获取标识属性的字符串。 |
| id | 获取标识已标记属性的无符号 16 位数量。<br/>            属性 ID 不一定唯一。<br/>            除了 0x6800 到 0x7BFF 范围内的属性 ID 外，<br/>            属性 ID 与数据类型的组合是唯一的。<br/>            0x6800 到 0x7BFF 范围内的属性 ID 由消息类定义。 |
| tag | 属性标签是一个 32 位数字，包含位 16 到 31 的唯一属性标识符以及位 0 到 15 的属性类型。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| get_instance(id, data_type) |  |
| get_instance(tag) |  |
| get_instance(lid, data_type, property_set) |  |
| get_instance(name, data_type, property_set) |  |
| get_instance(property) |  |
| parse(data) |  |
| equals(other) |  |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

