---
title: "MapiPropertyContainer.TryGetPropertyString"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiPropertyContainer. Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей"
type: docs
weight: 170
url: /ru/net/aspose.email.mapi/mapipropertycontainer/trygetpropertystring/
---
## TryGetPropertyString(long, int) {#trygetpropertystring_3}

Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей.

```csharp
public string TryGetPropertyString(long tag, int codepage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| тег | Int64 | Тег свойства. |
| codepage | Int32 | Кодовая страница ANSI (8-битной) строки. |

### Возвращаемое значение

Значение или `null`, если свойство не существует.

### См. также

* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)

---

## TryGetPropertyString(long) {#trygetpropertystring_2}

Получает значение свойства как строку.

```csharp
public string TryGetPropertyString(long tag)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| тег | Int64 | Тег свойства. |

### Возвращаемое значение

Значение или `null`, если свойство не существует.

### См. также

* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)

---

## TryGetPropertyString(long, ref string, int) {#trygetpropertystring_1}

Получает значение свойства как строку, если свойство существует, декодируя ANSI‑строку с указанной кодовой страницей.

```csharp
public bool TryGetPropertyString(long tag, ref string value, int codepage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| тег | Int64 | Тег свойства. |
| value | String& | Когда этот метод возвращается, значение свойства, если оно существует; в противном случае значение остаётся неизменным. |
| codepage | Int32 | Кодовая страница ANSI (8-битной) строки. |

### Возвращаемое значение

`true`, если свойство существует; в противном случае `false`.

### См. также

* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)

---

## TryGetPropertyString(long, ref string) {#trygetpropertystring}

Получает значение свойства как строку, если свойство существует.

```csharp
public bool TryGetPropertyString(long tag, ref string value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| тег | Int64 | Тег свойства. |
| value | String& | Когда этот метод возвращается, значение свойства, если оно существует; в противном случае значение остаётся неизменным. |

### Возвращаемое значение

`true`, если свойство существует; в противном случае `false`.

### См. также

* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)


