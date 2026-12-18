---
title: "Aspose::Email::Mapi::MapiPropertyContainer::SetProperty 方法"
linktitle: "SetProperty"
articleTitle: "SetProperty"
second_title: "Aspose.Email for C++"
description: "设置属性。"
type: docs
weight: 150
url: /zh/cpp/aspose.email.mapi/mapipropertycontainer/setproperty/
---

## SetProperty (1 of 8) {#setproperty_1}

设置属性。

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::ArrayPtr< uint8_t > data)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 标签。 |
| 数据 | 属性数据。 |

---

## SetProperty (2 of 8) {#setproperty_2}

设置 datetime 属性。

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::DateTime dateTime)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 标签。 |
| dateTime | 该 dateTime。 |

---

## SetProperty (3 of 8) {#setproperty_3}

使用 CurrentEncoding 设置字符串属性

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::String value)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 标签。 |
| 值 | 属性值。 |

---

## SetProperty (4 of 8) {#setproperty_4}

设置字符串属性。

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::String value, bool isUnicode)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 标签。 |
| 值 | 属性值。 |
| isUnicode | 如果为 true，则使用 Unicode 编码；否则使用 CurrentEncoding。 |

---

## SetProperty (5 of 8) {#setproperty_5}

设置字符串属性。

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::String value, OutlookMessageFormat format)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 标签。 |
| 值 | 属性值。 |
| format | 编码类型。如果 format == Unicode，则使用 Unicode 编码；否则使用 CurrentEncoding。 |

---

## SetProperty (6 of 8) {#setproperty_6}

设置字符串属性。

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::String value, System::SharedPtr < System::Text::Encoding > nonUnicodeEncoding)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 标签。 |
| 值 | 属性值。 |
| nonUnicodeEncoding | 如果消息是 Unicode，则使用 Unicode 编码；否则使用 nonUnicodeEncoding。 |

---

## SetProperty (7 of 8) {#setproperty_7}

设置属性。

**Returns:** virtual void Aspose::Email::Mapi::

```cpp
SetProperty(System::SharedPtr < MapiProperty > value)
```

| 参数 | 描述 |
| --- | --- |
| 值 | 该属性。 |

---

## SetProperty (8 of 8) {#setproperty_8}

设置 MAPI 属性。

**Returns:** virtual void Aspose::Email::Mapi::

```cpp
SetProperty(System::SharedPtr < PropertyDescriptor > pd, System::SharedPtr < System::Object > value)
```

| 参数 | 描述 |
| --- | --- |
| pd | 属性描述符。 |
| 值 | 属性数据。 |

