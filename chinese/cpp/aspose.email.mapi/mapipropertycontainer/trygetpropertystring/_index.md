---
title: "Aspose::Email::Mapi::MapiPropertyContainer::TryGetPropertyString 方法"
linktitle: "TryGetPropertyString"
articleTitle: "TryGetPropertyString"
second_title: "Aspose.Email for C++"
description: "尝试使用指定标签获取属性数据为字符串。"
type: docs
weight: 220
url: /zh/cpp/aspose.email.mapi/mapipropertycontainer/trygetpropertystring/
---

## TryGetPropertyString (1 of 4) {#trygetpropertystring_1}

尝试使用指定标签获取属性数据为字符串。

**Returns:** String that contains the contents of property data.

```cpp
TryGetPropertyString(int64_t tag)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 属性标签键。 |

---

## TryGetPropertyString (2 of 4) {#trygetpropertystring_2}

尝试使用指定的标签和代码页获取属性数据为字符串。

**Returns:** String that contains the contents of property data.

```cpp
TryGetPropertyString(int64_t tag, int32_t codepage)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 属性标签键。 |
| 代码页 | 代码页。 |

---

## TryGetPropertyString (3 of 4) {#trygetpropertystring_3}

获取指定属性的值，类型为 String。返回值指示操作是否成功。

**Returns:** true if s was converted successfully; otherwise, false.

```cpp
TryGetPropertyString(int64_t tag, System::String & value)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | MAPI 属性标签。 |
| 值 | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数在传入时未初始化。 |

---

## TryGetPropertyString (4 of 4) {#trygetpropertystring_4}

获取指定属性的值，类型为 String。返回值指示操作是否成功。

**Returns:** true if s was converted successfully; otherwise, false.

```cpp
TryGetPropertyString(int64_t tag, System::String & value, int32_t codepage)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | MAPI 属性标签。 |
| 值 | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数在传入时未初始化。 |
| 代码页 | 用于获取字符串值的指定代码页。 |

