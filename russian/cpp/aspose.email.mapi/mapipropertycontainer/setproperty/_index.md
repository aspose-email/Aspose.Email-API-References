---
title: "Aspose::Email::Mapi::MapiPropertyContainer::SetProperty метод"
linktitle: "SetProperty"
articleTitle: "SetProperty"
second_title: "Aspose.Email for C++"
description: "Установить свойство."
type: docs
weight: 150
url: /ru/cpp/aspose.email.mapi/mapipropertycontainer/setproperty/
---

## SetProperty (1 of 8) {#setproperty_1}

Установить свойство.

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::ArrayPtr< uint8_t > data)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег. |
| данные | Данные свойства. |

---

## SetProperty (2 of 8) {#setproperty_2}

Установите свойство datetime.

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::DateTime dateTime)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег. |
| dateTime | Дата и время. |

---

## SetProperty (3 of 8) {#setproperty_3}

Установите строковое свойство с CurrentEncoding

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::String value)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег. |
| значение | Значение свойства. |

---

## SetProperty (4 of 8) {#setproperty_4}

Установите строковое свойство.

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::String value, bool isUnicode)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег. |
| значение | Значение свойства. |
| isUnicode | Если true, используется кодировка Unicode, иначе CurrentEncoding. |

---

## SetProperty (5 of 8) {#setproperty_5}

Установите строковое свойство.

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::String value, OutlookMessageFormat format)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег. |
| значение | Значение свойства. |
| format | Тип кодировки. Если format == Unicode, используется кодировка Unicode, иначе CurrentEncoding. |

---

## SetProperty (6 of 8) {#setproperty_6}

Установите строковое свойство.

**Returns:** void Aspose::Email::Mapi::

```cpp
SetProperty(int64_t tag, System::String value, System::SharedPtr < System::Text::Encoding > nonUnicodeEncoding)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег. |
| значение | Значение свойства. |
| nonUnicodeEncoding | Если сообщение Unicode, используется кодировка Unicode, иначе nonUnicodeEncoding. |

---

## SetProperty (7 of 8) {#setproperty_7}

Устанавливает свойство.

**Returns:** virtual void Aspose::Email::Mapi::

```cpp
SetProperty(System::SharedPtr < MapiProperty > value)
```

| Параметр | Описание |
| --- | --- |
| значение | Свойство. |

---

## SetProperty (8 of 8) {#setproperty_8}

Устанавливает свойство MAPI.

**Returns:** virtual void Aspose::Email::Mapi::

```cpp
SetProperty(System::SharedPtr < PropertyDescriptor > pd, System::SharedPtr < System::Object > value)
```

| Параметр | Описание |
| --- | --- |
| pd | Свойство дескриптора. |
| значение | Данные свойства. |

