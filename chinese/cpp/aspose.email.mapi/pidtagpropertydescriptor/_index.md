---
title: "Aspose::Email::Mapi::PidTagPropertyDescriptor 类"
linktitle: "PidTagPropertyDescriptor"
articleTitle: "PidTagPropertyDescriptor"
second_title: "Aspose.Email for C++"
description: "类包含属性描述信息。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/pidtagpropertydescriptor/
---

## PidTagPropertyDescriptor class

**Inherits:** Aspose::Email::Mapi::PropertyDescriptor

类包含属性描述信息。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PidTagPropertyDescriptor (5 overloads)](./pidtagpropertydescriptor/) | 初始化 PidTagPropertyDescriptor 类的新实例。该属性由 16 位属性 ID 和 16 位属性类型定义。标记属性的属性 ID 范围为 0x001 至 0x7FFF。0x8000 至 0x8FFF 范围内的属性 ID 保留用于分配给命名属性。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Equals (2 overloads)](./equals/) | 指示当前对象是否等于同类型的另一个对象。 |
| [get_Id](./get_id/) | 获取标识标记属性的无符号 16 位数值。属性 ID 不一定唯一。除 0x6800 至 0x7BFF 范围的属性 ID 外，属性 ID 与数据类型的组合是唯一的。0x6800 至 0x7BFF 范围的属性 ID 由消息类定义。 |
| [get_Tag](./get_tag/) | 属性标签是一个 32 位数字，其中位 16 到 31 包含唯一的属性标识符，位 0 到 15 包含属性类型。 |
| [GetHashCode](./gethashcode/) | 作为类型的哈希函数。 |
| [to_PidTagPropertyDescriptor](./to_pidtagpropertydescriptor/) | 将标签值转换为标记属性 |
| [ToString](./tostring/) | 返回表示属性描述的字符串。 |
| [operator!=](./operator/) | 确定指定的对象是否彼此不相等。 |
| [operator==](./operator/) | 确定指定的对象是否彼此相等。 |

