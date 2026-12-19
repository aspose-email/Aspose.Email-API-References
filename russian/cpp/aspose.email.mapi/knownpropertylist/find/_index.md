---
title: "Метод Aspose::Email::Mapi::KnownPropertyList::Find"
linktitle: "Найти"
articleTitle: "Найти"
second_title: "Aspose.Email for C++"
description: "Находит свойства в списке в соответствии с его PropertySet."
type: docs
weight: 50
url: /ru/cpp/aspose.email.mapi/knownpropertylist/find/
---

## Find (1 of 9) {#find_1}

Находит свойства в списке в соответствии с его PropertySet.

**Returns:** Array of PropertyDescriptor objects with required PropertySet if found in the list; otherwise empty array.

```cpp
Find(const System::ArrayPtr< System::Guid > & propertySets)
```

| Параметр | Описание |
| --- | --- |
| propertySets | PropertySet для поиска |

---

## Find (2 of 9) {#find_2}

Находит свойства PidTagPropertyDescriptor в списке

**Returns:** PidTagPropertyDescriptor Array of objects with defined tag if found in the list; otherwise empty array.

```cpp
Find(int32_t id)
```

| Параметр | Описание |
| --- | --- |
| id | id для поиска |

---

## Find (3 of 9) {#find_3}

Находит свойство PidTagPropertyDescriptor в списке

**Returns:** PidTagPropertyDescriptor object with defined tag if found in the list; otherwise null.

```cpp
Find(int32_t id, PropertyDataType type)
```

| Параметр | Описание |
| --- | --- |
| id | id для поиска |
| type | Тип данных свойства |

---

## Find (4 of 9) {#find_4}

Находит свойство PidLidPropertyDescriptor в списке согласно требуемым параметрам

**Returns:** PidLidPropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(int64_t lid, PropertyDataType type, System::Guid propertySet)
```

| Параметр | Описание |
| --- | --- |
| lid | Длинный идентификатор свойства |
| type | Тип данных свойства |
| propertySet | PropertySet свойства |

---

## Find (5 of 9) {#find_5}

Находит свойство PidLidPropertyDescriptor в списке согласно требуемым параметрам. Это упрощённая операция поиска без сравнения типов данных.

**Returns:** PidLidPropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(int64_t lid, System::Guid propertySet)
```

| Параметр | Описание |
| --- | --- |
| lid | Длинный идентификатор свойства |
| propertySet | PropertySet свойства |

---

## Find (6 of 9) {#find_6}

Находит свойство PidTagPropertyDescriptor в списке

**Returns:** PidTagPropertyDescriptor object with defined tag if found in the list; otherwise null.

```cpp
Find(int64_t tag)
```

| Параметр | Описание |
| --- | --- |
| тег | Tag для поиска |

---

## Find (7 of 9) {#find_7}

Находит свойство в списке с указанным именем

**Returns:** PropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(System::String name)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя, используемое для ссылки на свойство. |

---

## Find (8 of 9) {#find_8}

Находит свойство PidNamePropertyDescriptor в списке согласно требуемым параметрам

**Returns:** PidNamePropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(System::String name, PropertyDataType type, System::Guid propertySet)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя свойства |
| type | Тип данных свойства |
| propertySet | PropertySet свойства |

---

## Find (9 of 9) {#find_9}

Находит свойство PidNamePropertyDescriptor в списке согласно требуемым параметрам. Это упрощённая операция поиска без сравнения типов данных.

**Returns:** PidNamePropertyDescriptor object if found in the list; otherwise null.

```cpp
Find(System::String name, System::Guid propertySet)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя свойства |
| propertySet | PropertySet свойства |

