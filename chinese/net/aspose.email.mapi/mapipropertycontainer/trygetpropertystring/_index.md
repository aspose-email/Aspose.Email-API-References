---
title: "MapiPropertyContainer.TryGetPropertyString"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiPropertyContainer 方法。获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串"
type: docs
weight: 170
url: /zh/net/aspose.email.mapi/mapipropertycontainer/trygetpropertystring/
---
## TryGetPropertyString(long, int) {#trygetpropertystring_3}

获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。

```csharp
public string TryGetPropertyString(long tag, int codepage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | Int64 | 属性的标签。 |
| 代码页 | Int32 | ANSI（8 位）字符串的代码页。 |

### 返回值

该值；如果属性不存在，则为 `null`。

### 另请参见

* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)

---

## TryGetPropertyString(long) {#trygetpropertystring_2}

获取属性的值，作为字符串。

```csharp
public string TryGetPropertyString(long tag)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | Int64 | 属性的标签。 |

### 返回值

该值；如果属性不存在，则为 `null`。

### 另请参见

* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)

---

## TryGetPropertyString(long, ref string, int) {#trygetpropertystring_1}

如果属性存在，获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串。

```csharp
public bool TryGetPropertyString(long tag, ref string value, int codepage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | Int64 | 属性的标签。 |
| value | String& | 当此方法返回时，如果属性存在，则为属性的值；否则，值保持不变。 |
| 代码页 | Int32 | ANSI（8 位）字符串的代码页。 |

### 返回值

如果属性存在则为 `true`；否则为 `false`。

### 另请参见

* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)

---

## TryGetPropertyString(long, ref string) {#trygetpropertystring}

如果属性存在，获取属性的值，作为字符串。

```csharp
public bool TryGetPropertyString(long tag, ref string value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | Int64 | 属性的标签。 |
| value | String& | 当此方法返回时，如果属性存在，则为属性的值；否则，值保持不变。 |

### 返回值

如果属性存在则为 `true`；否则为 `false`。

### 另请参见

* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)


