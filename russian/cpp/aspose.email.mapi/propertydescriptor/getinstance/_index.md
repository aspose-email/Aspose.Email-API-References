---
title: "Aspose::Email::Mapi::PropertyDescriptor::GetInstance метод"
linktitle: "GetInstance"
articleTitle: "GetInstance"
second_title: "Aspose.Email for C++"
description: "Получает объект PidTagPropertyDescriptor"
type: docs
weight: 70
url: /ru/cpp/aspose.email.mapi/propertydescriptor/getinstance/
---

## GetInstance (1 of 5) {#getinstance_1}

Получает объект PidTagPropertyDescriptor

**Returns:** PidTagPropertyDescriptor object

```cpp
GetInstance(int32_t id, PropertyDataType dataType)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор свойства |
| dataType | Тип данных свойства |

---

## GetInstance (2 of 5) {#getinstance_2}

Получает объект PidLidPropertyDescriptor

**Returns:** PidLidPropertyDescriptor object

```cpp
GetInstance(int64_t lid, PropertyDataType dataType, System::Guid propertySet)
```

| Параметр | Описание |
| --- | --- |
| lid | Длинный идентификатор свойства |
| dataType | Тип данных свойства |
| propertySet | PropertySet свойства |

---

## GetInstance (3 of 5) {#getinstance_3}

Получает объект PidTagPropertyDescriptor

**Returns:** PidTagPropertyDescriptor object

```cpp
GetInstance(int64_t tag)
```

| Параметр | Описание |
| --- | --- |
| тег | Тег свойства |

---

## GetInstance (4 of 5) {#getinstance_4}

Получает объект PropertyDescriptor из свойства MAPI

**Returns:** static System::SharedPtr < PropertyDescriptor > Aspose::Email::Mapi::

```cpp
GetInstance(System::SharedPtr < MapiProperty > property)
```

| Параметр | Описание |
| --- | --- |
| свойство | Объект MapiProperty |

---

## GetInstance (5 of 5) {#getinstance_5}

Получает объект PidNamePropertyDescriptor

**Returns:** PidNamePropertyDescriptor object

```cpp
GetInstance(System::String name, PropertyDataType dataType, System::Guid propertySet)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя свойства |
| dataType | Тип данных свойства |
| propertySet | PropertySet свойства |

