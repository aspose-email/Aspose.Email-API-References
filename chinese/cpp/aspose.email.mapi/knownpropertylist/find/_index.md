---
title: "Aspose::Email::Mapi::KnownPropertyList::Find 方法"
linktitle: "查找"
articleTitle: "查找"
second_title: "Aspose.Email for C++"
description: "根据其 PropertySet 在列表中查找属性。"
type: docs
weight: 50
url: /zh/cpp/aspose.email.mapi/knownpropertylist/find/
---

## Find (1 of 9) {#find_1}

根据其 PropertySet 在列表中查找属性。

**Returns:** Array of PropertyDescriptor objects with required PropertySet if found in the list; otherwise empty array.

```cpp
Find(const System::ArrayPtr< System::Guid > & propertySets)
```

| 参数 | 描述 |
| --- | --- |
| propertySets | 要查找的 PropertySet |

---

## Find (2 of 9) {#find_2}

在列表中查找 PidTagPropertyDescriptor 属性

**Returns:** PidTagPropertyDescriptor Array of objects with defined tag if found in the list; otherwise empty array.

```cpp
Find(int32_t id)
```

| 参数 | 描述 |
| --- | --- |
| id | 要查找的 id |

---

## Find (3 of 9) {#find_3}

在列表中查找 PidTagPropertyDescriptor 属性

**Returns:** PidTagPropertyDescriptor object with defined tag if found in the list; otherwise null.

```cpp
Find(int32_t id, PropertyDataType type)
```

| 参数 | 描述 |
| --- | --- |
| id | 要查找的 id |
| type | 属性的数据类型 |

---

## Find (4 of 9) {#find_4}

根据所需参数在列表中查找 PidLidPropertyDescriptor 属性

**Returns:** PidLidPropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(int64_t lid, PropertyDataType type, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| lid | 属性的长 Id |
| type | 属性的数据类型 |
| propertySet | 属性的 PropertySet |

---

## Find (5 of 9) {#find_5}

根据所需参数在列表中查找 PidLidPropertyDescriptor 属性。这是简化的搜索操作，不进行数据类型比较。

**Returns:** PidLidPropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(int64_t lid, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| lid | 属性的长 Id |
| propertySet | 属性的 PropertySet |

---

## Find (6 of 9) {#find_6}

在列表中查找 PidTagPropertyDescriptor 属性

**Returns:** PidTagPropertyDescriptor object with defined tag if found in the list; otherwise null.

```cpp
Find(int64_t tag)
```

| 参数 | 描述 |
| --- | --- |
| 标签 | 要查找的 Tag |

---

## Find (7 of 9) {#find_7}

在列表中查找具有指定名称的属性

**Returns:** PropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(System::String name)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 用于引用该属性的名称。 |

---

## Find (8 of 9) {#find_8}

根据所需参数在列表中查找 PidNamePropertyDescriptor 属性

**Returns:** PidNamePropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(System::String name, PropertyDataType type, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 属性的名称 |
| type | 属性的数据类型 |
| propertySet | 属性的 PropertySet |

---

## Find (9 of 9) {#find_9}

根据所需参数在列表中查找 PidNamePropertyDescriptor 属性。这是简化的搜索操作，不进行数据类型比较。

**Returns:** PidNamePropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(System::String name, System::Guid propertySet)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 属性的名称 |
| propertySet | 属性的 PropertySet |

