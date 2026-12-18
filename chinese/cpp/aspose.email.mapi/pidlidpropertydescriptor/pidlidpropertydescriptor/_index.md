---
title: "Aspose::Email::Mapi::PidLidPropertyDescriptor::PidLidPropertyDescriptor 构造函数"
linktitle: "PidLidPropertyDescriptor"
articleTitle: "PidLidPropertyDescriptor"
second_title: "Aspose.Email for C++"
description: "初始化 PidLidPropertyDescriptor 类的新实例，属性由无符号 32 位数量以及属性集标识。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/pidlidpropertydescriptor/pidlidpropertydescriptor/
---

## PidLidPropertyDescriptor (1 of 3) {#pidlidpropertydescriptor_1}

初始化 PidLidPropertyDescriptor 类的新实例，属性由无符号 32 位数量以及属性集标识。

**Returns:** Aspose::Email::Mapi::

```cpp
PidLidPropertyDescriptor(int64_t longId, PropertyDataType type, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| longId | long ID (LID)：一种无符号 32 位数量，结合 GUID 可定义命名属性。 |
| type | 指定属性允许的值的类型。 |
| propertySet | 标识具有相似用途的一组属性的 GUID。 |

---

## PidLidPropertyDescriptor (2 of 3) {#pidlidpropertydescriptor_2}

初始化 PidLidPropertyDescriptor 类的新实例，属性由无符号 32 位数量以及属性集标识。

**Returns:** Aspose::Email::Mapi::

```cpp
PidLidPropertyDescriptor(System::String canonicalName, int64_t longId, PropertyDataType type, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| canonicalName | 文档中用于引用该属性的名称。 |
| longId | long ID (LID)：一种无符号 32 位数量，结合 GUID 可定义命名属性。 |
| type | 指定属性允许的值的类型。 |
| propertySet | 标识具有相似用途的一组属性的 GUID。 |

---

## PidLidPropertyDescriptor (3 of 3) {#pidlidpropertydescriptor_3}

初始化 PidLidPropertyDescriptor 类的新实例，属性由无符号 32 位数量以及属性集标识。

**Returns:** Aspose::Email::Mapi::

```cpp
PidLidPropertyDescriptor(System::String canonicalName, System::String name, int64_t longId, PropertyDataType type, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| canonicalName | 文档中用于引用该属性的名称。 |
| 名称 | 文档中用于引用该属性的 MAPI 名称。 |
| longId | long ID (LID)：一种无符号 32 位数量，结合 GUID 可定义命名属性。 |
| type | 指定属性允许的值的类型。 |
| propertySet | 标识具有相似用途的一组属性的 GUID。 |

