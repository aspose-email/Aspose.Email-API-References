---
title: "Aspose::Email::Mapi::PidTagPropertyDescriptor::PidTagPropertyDescriptor 构造函数"
linktitle: "PidTagPropertyDescriptor"
articleTitle: "PidTagPropertyDescriptor"
second_title: "Aspose.Email for C++"
description: "初始化 PidTagPropertyDescriptor 类的新实例，该属性由 16 位属性 ID 和 16 位属性类型定义。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/pidtagpropertydescriptor/pidtagpropertydescriptor/
---

## PidTagPropertyDescriptor (1 of 5) {#pidtagpropertydescriptor_1}

初始化 PidTagPropertyDescriptor 类的新实例。该属性由 16 位属性 ID 和 16 位属性类型定义。标记属性的属性 ID 范围为 0x001 至 0x7FFF。0x8000 至 0x8FFF 范围内的属性 ID 保留用于分配给命名属性。

**Returns:** Aspose::Email::Mapi::

```cpp
PidTagPropertyDescriptor(int32_t id, PropertyDataType type)
```

| 参数 | 描述 |
| --- | --- |
| id | 标识已标记属性的无符号 16 位数量。 |
| type | 指定属性允许的值的类型。 |

---

## PidTagPropertyDescriptor (2 of 5) {#pidtagpropertydescriptor_2}

初始化 PidTagPropertyDescriptor 类的新实例。该属性由 16 位属性 ID 和 16 位属性类型定义。标记属性的属性 ID 范围为 0x001 至 0x7FFF。0x8000 至 0x8FFF 范围内的属性 ID 保留用于分配给命名属性。

**Returns:** Aspose::Email::Mapi::

```cpp
PidTagPropertyDescriptor(System::String canonicalName, int32_t id, PropertyDataType type)
```

| 参数 | 描述 |
| --- | --- |
| canonicalName | 文档中用于引用该属性的名称。 |
| id | 标识已标记属性的无符号 16 位数量。 |
| type | 指定属性允许的值的类型。 |

---

## PidTagPropertyDescriptor (3 of 5) {#pidtagpropertydescriptor_3}

初始化 PidTagPropertyDescriptor 类的新实例。该属性由 16 位属性 ID 和 16 位属性类型定义。标记属性的属性 ID 范围为 0x001 至 0x7FFF。0x8000 至 0x8FFF 范围内的属性 ID 保留用于分配给命名属性。

**Returns:** Aspose::Email::Mapi::

```cpp
PidTagPropertyDescriptor(System::String canonicalName, System::String name, int32_t id, PropertyDataType type)
```

| 参数 | 描述 |
| --- | --- |
| canonicalName | 文档中用于引用该属性的名称。 |
| 名称 | 文档中用于引用该属性的 MAPI 名称。 |
| id | 标识已标记属性的无符号 16 位数量。 |
| type | 指定属性允许的值的类型。 |

---

## PidTagPropertyDescriptor (4 of 5) {#pidtagpropertydescriptor_4}

初始化 PidTagPropertyDescriptor 类的新实例。该属性由 16 位属性 ID 和 16 位属性类型定义。标记属性的属性 ID 范围为 0x001 至 0x7FFF。0x8000 至 0x8FFF 范围内的属性 ID 保留用于分配给命名属性。

**Returns:** Aspose::Email::Mapi::

```cpp
PidTagPropertyDescriptor(int64_t tag)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 标签是一个 32 位数字，其中位 16 到 31 包含唯一的属性标识符，位 0 到 15 包含属性类型。 |

---

## PidTagPropertyDescriptor (5 of 5) {#pidtagpropertydescriptor_5}

初始化 PidTagPropertyDescriptor 类的新实例。该属性由 16 位属性 ID 和 16 位属性类型定义。标记属性的属性 ID 范围为 0x001 至 0x7FFF。0x8000 至 0x8FFF 范围内的属性 ID 保留用于分配给命名属性。

**Returns:** Aspose::Email::Mapi::

```cpp
PidTagPropertyDescriptor(System::String canonicalName, System::String name, int64_t tag)
```

| 参数 | 描述 |
| --- | --- |
| canonicalName | 文档中用于引用该属性的名称。 |
| 名称 | 文档中用于引用该属性的 MAPI 名称。 |
| 标签 | 标签是一个 32 位数字，其中位 16 到 31 包含唯一的属性标识符，位 0 到 15 包含属性类型。 |

