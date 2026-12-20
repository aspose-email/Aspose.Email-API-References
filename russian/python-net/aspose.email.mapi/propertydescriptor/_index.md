---
title: "PropertyDescriptor"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 800
url: /ru/python-net/aspose.email.mapi/propertydescriptor/
---

## PropertyDescriptor class

Класс содержит информацию описания свойства.

Тип PropertyDescriptor раскрывает следующие члены:
## Свойства
| Имя | Описание |
| :- | :- |
| use_8_bit_string_as_unicode | Указывает, следует ли интерпретировать PropertyDataType.String8 как PropertyDataType.String |
| data_type | Тип значения свойства, как описано в [MS-OXCDATA], который определяет тип допустимых значений для свойства. |
| multiple_values_data_type | Указывает, содержит ли тип данных несколько значений |
| canonical_name | Имя, используемое для ссылки на свойство в документации.<br/>            Префикс канонического имени определяет базовые характеристики свойства для реализующего. <br/>            Структура канонического именования использует три категории, обозначаемые следующими префиксами канонического имени свойства: <br/>            * Префикс PidLid: Свойства, идентифицируемые беззнаковым 32‑битным значением вместе с набором свойств. <br/>            * Префикс PidName: Свойства, идентифицируемые строковым именем вместе с набором свойств.<br/>            * Префикс PidTag: Свойства, идентифицируемые беззнаковым 16‑битным значением. |
| name | Получает строку, идентифицирующую свойство. |
## Методы
| Имя | Описание |
| :- | :- |
| get_instance(id, data_type) |  |
| get_instance(tag) |  |
| get_instance(lid, data_type, property_set) |  |
| get_instance(name, data_type, property_set) |  |
| get_instance(property) |  |
| parse(data) |  |
| equals(other) |  |

### См. также

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

