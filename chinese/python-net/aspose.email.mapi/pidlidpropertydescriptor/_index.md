---
title: "PidLidPropertyDescriptor"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 770
url: /zh/python-net/aspose.email.mapi/pidlidpropertydescriptor/
---

## PidLidPropertyDescriptor class

类包含属性描述信息。

PidLidPropertyDescriptor 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| PidLidPropertyDescriptor(long_id, type, property_set) | 初始化 PidLidPropertyDescriptor 类的新实例 |
| PidLidPropertyDescriptor(canonical_name, long_id, type, property_set) | 初始化 PidLidPropertyDescriptor 类的新实例 |
| PidLidPropertyDescriptor(canonical_name, name, long_id, type, property_set) | 初始化 PidLidPropertyDescriptor 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| use_8_bit_string_as_unicode | 指定是否应将 PropertyDataType.String8 解释为 PropertyDataType.String |
| data_type | 属性值类型，如 [MS-OXCDATA] 中所述，指定属性允许的值的类型。 |
| multiple_values_data_type | 指示数据类型是否包含多个值 |
| canonical_name | 文档中用于引用属性的名称。<br/>            标准名称的前缀标识属性对实现者的基本特性。<br/>            标准命名结构使用三类前缀来标记标准属性名称：<br/>            * PidLid 前缀：通过无符号 32 位数量以及属性集标识的属性。<br/>            * PidName 前缀：通过字符串名称以及属性集标识的属性。<br/>            * PidTag 前缀：通过无符号 16 位数量标识的属性。 |
| name | 获取标识属性的字符串。 |
| long_id | 获取一个无符号 32 位数量，该数量与属性集一起标识命名属性。 |
| property_set | GUID，用于标识具有相似用途的一组属性。 |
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

