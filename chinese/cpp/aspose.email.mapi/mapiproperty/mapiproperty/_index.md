---
title: "Aspose::Email::Mapi::MapiProperty::MapiProperty 构造函数"
linktitle: "MapiProperty"
articleTitle: "MapiProperty"
second_title: "Aspose.Email for C++"
description: "初始化 MapiProperty 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapiproperty/mapiproperty/
---

## MapiProperty (1 of 9) {#mapiproperty_1}

初始化 MapiProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty(int64_t tag, System::ArrayPtr< uint8_t > data)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 属性的标签键。 |
| 数据 | 属性的二进制数据。 |

---

## MapiProperty (2 of 9) {#mapiproperty_2}

初始化 MapiProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty(int64_t tag)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 属性的标签键。 |

---

## MapiProperty (3 of 9) {#mapiproperty_3}

初始化 MapiProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty(System::SharedPtr < PidTagPropertyDescriptor > pd, System::SharedPtr < System::Object > data)
```

| 参数 | 描述 |
| --- | --- |
| pd | 属性描述符 |
| 数据 | 属性的数据。 |

---

## MapiProperty (4 of 9) {#mapiproperty_4}

初始化 MapiProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty(System::SharedPtr < PidLidPropertyDescriptor > pd, System::SharedPtr < System::Object > data)
```

| 参数 | 描述 |
| --- | --- |
| pd | 属性描述符 |
| 数据 | 属性的数据。 |

---

## MapiProperty (5 of 9) {#mapiproperty_5}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty(System::SharedPtr < PidTagPropertyDescriptor > pd, System::SharedPtr < System::Collections::Generic::IList< System::SharedPtr < System::Object >>> values)
```

| 参数 | 描述 |
| --- | --- |
| pd |  |
| 值 |  |

---

## MapiProperty (6 of 9) {#mapiproperty_6}

初始化 MapiProperty 类的新实例。此重载用于创建多值属性，PT_MV_*。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty(int64_t tag, System::SharedPtr < System::Collections::Generic::IList< System::SharedPtr < System::Object >>> values)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 属性标签。 |
| 值 | 这些值。 |

---

## MapiProperty (7 of 9) {#mapiproperty_7}

初始化 MapiProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty(int64_t tag, int64_t signedParam, System::ArrayPtr< uint8_t > data)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 属性标签。 |
| signedParam | 已签名的。 |
| 数据 | 属性数据。 |

---

## MapiProperty (8 of 9) {#mapiproperty_8}

初始化 MapiProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty(System::String name, int64_t tag, int64_t signedParam, System::ArrayPtr< uint8_t > data)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 名称。 |
| 标签 | 属性的标签键。 |
| signedParam | 指示数据是否已签名。 |
| 数据 | 属性的二进制数据。 |

---

## MapiProperty (9 of 9) {#mapiproperty_9}

初始化 MapiProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiProperty()
```

