---
title: "Aspose::Email::Mapi::MapiPropertyContainer::TryGetPropertyString метод"
linktitle: "TryGetPropertyString"
articleTitle: "TryGetPropertyString"
second_title: "Aspose.Email for C++"
description: "Попробовать получить данные свойства в виде строки с указанным тегом."
type: docs
weight: 220
url: /ru/cpp/aspose.email.mapi/mapipropertycontainer/trygetpropertystring/
---

## TryGetPropertyString (1 of 4) {#trygetpropertystring_1}

Попробовать получить данные свойства в виде строки с указанным тегом.

**Returns:** String that contains the contents of property data.

```cpp
TryGetPropertyString(int64_t tag)
```

| Параметр | Описание |
| --- | --- |
| тег | Ключ тега свойства. |

---

## TryGetPropertyString (2 of 4) {#trygetpropertystring_2}

Попробуйте получить данные свойства в виде строки с указанным тегом и кодовой страницей.

**Returns:** String that contains the contents of property data.

```cpp
TryGetPropertyString(int64_t tag, int32_t codepage)
```

| Параметр | Описание |
| --- | --- |
| тег | Ключ тега свойства. |
| кодовая страница | Кодовая страница. |

---

## TryGetPropertyString (3 of 4) {#trygetpropertystring_3}

Получает значение указанного свойства как тип String. Возвращаемое значение указывает, удалось ли выполнить операцию.

**Returns:** true if s was converted successfully; otherwise, false.

```cpp
TryGetPropertyString(int64_t tag, System::String & value)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег свойства MAPI. |
| значение | При возврате этого метода содержит значение указанного свойства, если оно существует. Этот параметр передаётся без инициализации. |

---

## TryGetPropertyString (4 of 4) {#trygetpropertystring_4}

Получает значение указанного свойства как тип String. Возвращаемое значение указывает, удалось ли выполнить операцию.

**Returns:** true if s was converted successfully; otherwise, false.

```cpp
TryGetPropertyString(int64_t tag, System::String & value, int32_t codepage)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег свойства MAPI. |
| значение | При возврате этого метода содержит значение указанного свойства, если оно существует. Этот параметр передаётся без инициализации. |
| кодовая страница | Указанная кодовая страница, используемая для получения строкового значения. |

