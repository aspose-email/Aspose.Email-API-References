---
title: "MapiPropertyCollection.Remove"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiPropertyCollection 方法。移除具有指定标签的属性"
type: docs
weight: 140
url: /zh/net/aspose.email.mapi/mapipropertycollection/remove/
---
## Remove(long) {#remove_1}

移除具有指定标签的属性。

```csharp
public bool Remove(long key)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 键 | Int64 | 要删除的属性的标签。 |

### 返回值

`true` 如果属性已被移除；如果集合不包含该属性则为 `false`。

### 另请参见

* class [MapiPropertyCollection](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycollection/)
* assembly [Aspose.Email](../../../)

---

## Remove(PropertyDescriptor) {#remove}

移除具有指定描述符的属性。

```csharp
public bool Remove(PropertyDescriptor pd)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pd | PropertyDescriptor | 要移除的属性的描述符。 |

### 返回值

`true` 如果属性已被移除；如果集合不包含该属性则为 `false`。

### 另请参见

* class [PropertyDescriptor](../../propertydescriptor/)
* class [MapiPropertyCollection](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycollection/)
* assembly [Aspose.Email](../../../)

---

## Remove(KeyValuePair&lt;long, MapiProperty&gt;) {#remove_2}

移除标签和属性对。

```csharp
public bool Remove(KeyValuePair<long, MapiProperty> item)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | KeyValuePair`2 | 要移除的键值对。 |

### 返回值

`true` 如果键值对已被移除；否则为 `false`。

### 另请参见

* class [MapiProperty](../../mapiproperty/)
* class [MapiPropertyCollection](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycollection/)
* assembly [Aspose.Email](../../../)


