---
title: "Aspose::Email::Mapi::PropertyDescriptor::GetInstance 方法"
linktitle: "GetInstance"
articleTitle: "GetInstance"
second_title: "Aspose.Email for C++"
description: "检索 PidTagPropertyDescriptor 对象"
type: docs
weight: 70
url: /zh/cpp/aspose.email.mapi/propertydescriptor/getinstance/
---

## GetInstance (1 of 5) {#getinstance_1}

检索 PidTagPropertyDescriptor 对象

**Returns:** PidTagPropertyDescriptor object

```cpp
GetInstance(int32_t id, PropertyDataType dataType)
```

| 参数 | 描述 |
| --- | --- |
| id | 属性的 Id |
| dataType | 属性的数据类型 |

---

## GetInstance (2 of 5) {#getinstance_2}

检索 PidLidPropertyDescriptor 对象

**Returns:** PidLidPropertyDescriptor object

```cpp
GetInstance(int64_t lid, PropertyDataType dataType, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| lid | 属性的长 Id |
| dataType | 属性的数据类型 |
| propertySet | 属性的 PropertySet |

---

## GetInstance (3 of 5) {#getinstance_3}

检索 PidTagPropertyDescriptor 对象

**Returns:** PidTagPropertyDescriptor object

```cpp
GetInstance(int64_t tag)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 属性的标签 |

---

## GetInstance (4 of 5) {#getinstance_4}

从 MAPI 属性检索 PropertyDescriptor 对象

**Returns:** static System::SharedPtr < PropertyDescriptor > Aspose::Email::Mapi::

```cpp
GetInstance(System::SharedPtr < MapiProperty > property)
```

| 参数 | 描述 |
| --- | --- |
| 属性 | MapiProperty 对象 |

---

## GetInstance (5 of 5) {#getinstance_5}

检索 PidNamePropertyDescriptor 对象

**Returns:** PidNamePropertyDescriptor object

```cpp
GetInstance(System::String name, PropertyDataType dataType, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 属性的名称 |
| dataType | 属性的数据类型 |
| propertySet | 属性的 PropertySet |

