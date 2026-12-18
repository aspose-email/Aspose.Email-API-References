---
title: "Aspose::Email::Mapi::MapiNamedProperty::MapiNamedProperty 构造函数"
linktitle: "MapiNamedProperty"
articleTitle: "MapiNamedProperty"
second_title: "Aspose.Email for C++"
description: "初始化 MapiNamedProperty 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapinamedproperty/mapinamedproperty/
---

## MapiNamedProperty (1 of 7) {#mapinamedproperty_1}

初始化 MapiNamedProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty()
```

---

## MapiNamedProperty (2 of 7) {#mapinamedproperty_2}

初始化 MapiNamedProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(int64_t propertyTag, System::String nameIdentifier, System::Guid propertyGuid, System::ArrayPtr< uint8_t > propertyValue)
```

| 参数 | 描述 |
| --- | --- |
| propertyTag | 属性标签表示一个包含属性类型和属性 ID 的 32 位值。低位 16 位表示属性类型。高位 16 位表示属性 ID。 |
| nameIdentifier | 用于引用命名属性的名称标识符。 |
| propertyGuid | 属性的唯一标识符。 |
| propertyValue | 属性值。 |

---

## MapiNamedProperty (3 of 7) {#mapinamedproperty_3}

初始化 MapiNamedProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(int64_t propertyTag, int64_t nameIdentifier, System::Guid propertyGuid, System::ArrayPtr< uint8_t > propertyValue)
```

| 参数 | 描述 |
| --- | --- |
| propertyTag | 属性标签表示一个包含属性类型和属性 ID 的 32 位值。低位 16 位表示属性类型。高位 16 位表示属性 ID。 |
| nameIdentifier | 用于引用命名属性的名称标识符。 |
| propertyGuid | 属性的唯一标识符。 |
| propertyValue | 属性值。 |

---

## MapiNamedProperty (4 of 7) {#mapinamedproperty_4}

初始化 MapiNamedProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(System::SharedPtr < INamedPropertyTagProvider > tagProvider, System::SharedPtr < PidLidPropertyDescriptor > pd, System::SharedPtr < System::Object > data)
```

| 参数 | 描述 |
| --- | --- |
| tagProvider | 可以为命名属性提供标签的属性存储。 |
| pd | 属性描述符 |
| 数据 | 属性值。 |

---

## MapiNamedProperty (5 of 7) {#mapinamedproperty_5}

初始化 MapiNamedProperty 类的新实例。

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(System::SharedPtr < INamedPropertyTagProvider > tagProvider, System::SharedPtr < PidNamePropertyDescriptor > pd, System::SharedPtr < System::Object > data)
```

| 参数 | 描述 |
| --- | --- |
| tagProvider | 可以为命名属性提供标签的属性存储。 |
| pd | 属性描述符 |
| 数据 | 属性值。 |

---

## MapiNamedProperty (6 of 7) {#mapinamedproperty_6}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(System::String nameIdentifier, System::Guid propertyGuid, System::SharedPtr < MapiProperty > property)
```

| 参数 | 描述 |
| --- | --- |
| nameIdentifier |  |
| propertyGuid |  |
| 属性 |  |

---

## MapiNamedProperty (7 of 7) {#mapinamedproperty_7}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(int64_t nameIdentifier, System::Guid propertyGuid, System::SharedPtr < MapiProperty > property)
```

| 参数 | 描述 |
| --- | --- |
| nameIdentifier |  |
| propertyGuid |  |
| 属性 |  |

