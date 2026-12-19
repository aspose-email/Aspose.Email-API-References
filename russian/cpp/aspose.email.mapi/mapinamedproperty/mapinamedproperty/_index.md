---
title: "Aspose::Email::Mapi::MapiNamedProperty::MapiNamedProperty конструктор"
linktitle: "MapiNamedProperty"
articleTitle: "MapiNamedProperty"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса MapiNamedProperty."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapinamedproperty/mapinamedproperty/
---

## MapiNamedProperty (1 of 7) {#mapinamedproperty_1}

Инициализирует новый экземпляр класса MapiNamedProperty.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty()
```

---

## MapiNamedProperty (2 of 7) {#mapinamedproperty_2}

Инициализирует новый экземпляр класса MapiNamedProperty.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(int64_t propertyTag, System::String nameIdentifier, System::Guid propertyGuid, System::ArrayPtr< uint8_t > propertyValue)
```

| Параметр | Описание |
| --- | --- |
| propertyTag | Тег свойства представляет 32‑битное значение, которое содержит тип свойства и идентификатор свойства. Низшие 16 бит представляют тип свойства. Старшие 16 бит представляют идентификатор свойства. |
| nameIdentifier | Идентификатор имени, который используется для ссылки на именованное свойство. |
| propertyGuid | Уникальный идентификатор свойства. |
| propertyValue | Значение свойства. |

---

## MapiNamedProperty (3 of 7) {#mapinamedproperty_3}

Инициализирует новый экземпляр класса MapiNamedProperty.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(int64_t propertyTag, int64_t nameIdentifier, System::Guid propertyGuid, System::ArrayPtr< uint8_t > propertyValue)
```

| Параметр | Описание |
| --- | --- |
| propertyTag | Тег свойства представляет 32‑битное значение, которое содержит тип свойства и идентификатор свойства. Низшие 16 бит представляют тип свойства. Старшие 16 бит представляют идентификатор свойства. |
| nameIdentifier | Идентификатор имени, который используется для ссылки на именованное свойство. |
| propertyGuid | Уникальный идентификатор свойства. |
| propertyValue | Значение свойства. |

---

## MapiNamedProperty (4 of 7) {#mapinamedproperty_4}

Инициализирует новый экземпляр класса MapiNamedProperty.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(System::SharedPtr < INamedPropertyTagProvider > tagProvider, System::SharedPtr < PidLidPropertyDescriptor > pd, System::SharedPtr < System::Object > data)
```

| Параметр | Описание |
| --- | --- |
| tagProvider | Хранилище свойств, которое может предоставлять тег для именованного свойства |
| pd | Дескриптор свойства |
| данные | Значение свойства. |

---

## MapiNamedProperty (5 of 7) {#mapinamedproperty_5}

Инициализирует новый экземпляр класса MapiNamedProperty.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(System::SharedPtr < INamedPropertyTagProvider > tagProvider, System::SharedPtr < PidNamePropertyDescriptor > pd, System::SharedPtr < System::Object > data)
```

| Параметр | Описание |
| --- | --- |
| tagProvider | Хранилище свойств, которое может предоставлять тег для именованного свойства |
| pd | Дескриптор свойства |
| данные | Значение свойства. |

---

## MapiNamedProperty (6 of 7) {#mapinamedproperty_6}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(System::String nameIdentifier, System::Guid propertyGuid, System::SharedPtr < MapiProperty > property)
```

| Параметр | Описание |
| --- | --- |
| nameIdentifier |  |
| propertyGuid |  |
| свойство |  |

---

## MapiNamedProperty (7 of 7) {#mapinamedproperty_7}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiNamedProperty(int64_t nameIdentifier, System::Guid propertyGuid, System::SharedPtr < MapiProperty > property)
```

| Параметр | Описание |
| --- | --- |
| nameIdentifier |  |
| propertyGuid |  |
| свойство |  |

