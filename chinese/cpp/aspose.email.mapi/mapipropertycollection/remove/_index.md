---
title: "Aspose::Email::Mapi::MapiPropertyCollection::Remove 方法"
linktitle: "删除"
articleTitle: "删除"
second_title: "Aspose.Email for C++"
description: "从集合中移除具有指定标签的属性。"
type: docs
weight: 190
url: /zh/cpp/aspose.email.mapi/mapipropertycollection/remove/
---

## Remove (1 of 3) {#remove_1}

从集合中移除具有指定标签的属性。

**Returns:** true if the property is successfully removed; otherwise, false.

```cpp
Remove(const int64_t & key)
```

| 参数 | 描述 |
| --- | --- |
| 键 | 要移除的属性的标签。 |

---

## Remove (2 of 3) {#remove_2}

**Returns:** bool Aspose::Email::Mapi::

```cpp
Remove(const System::Collections::Generic::KeyValuePair< int64_t, System::SharedPtr < MapiProperty >> & item)
```

| 参数 | 描述 |
| --- | --- |
| 项 |  |

---

## Remove (3 of 3) {#remove_3}

从集合中移除具有指定属性描述符的属性。

**Returns:** true if the property is successfully removed; otherwise, false.

```cpp
Remove(const System::SharedPtr < PropertyDescriptor > & pd)
```

| 参数 | 描述 |
| --- | --- |
| pd | 要移除的属性的属性描述符。 |

