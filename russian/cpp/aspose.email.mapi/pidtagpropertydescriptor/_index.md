---
title: "Aspose::Email::Mapi::PidTagPropertyDescriptor класс"
linktitle: "PidTagPropertyDescriptor"
articleTitle: "PidTagPropertyDescriptor"
second_title: "Aspose.Email for C++"
description: "Класс содержит информацию описания свойства."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/pidtagpropertydescriptor/
---

## PidTagPropertyDescriptor class

**Inherits:** Aspose::Email::Mapi::PropertyDescriptor

Класс содержит информацию описания свойства.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PidTagPropertyDescriptor (5 overloads)](./pidtagpropertydescriptor/) | Инициализирует новый экземпляр класса PidTagPropertyDescriptor. Свойство, определяемое 16-битным идентификатором свойства и 16-битным типом свойства. Идентификатор свойства для помеченного свойства находится в диапазоне 0x001 … 0x7FFF. Идентификаторы свойств в диапазоне 0x8000 … 0x8FFF зарезервированы для назначения именованным свойствам. |

## Методы

| Имя | Описание |
| --- | --- |
| [Equals (2 overloads)](./equals/) | Указывает, равен ли текущий объект другому объекту того же типа. |
| [get_Id](./get_id/) | Получает беззнаковое 16-битное значение, идентифицирующее помеченное свойство. Идентификаторы свойств не обязательно уникальны. За исключением идентификаторов свойств в диапазоне от 0x6800 до 0x7BFF, комбинация идентификатора свойства и типа данных уникальна. Идентификаторы свойств в диапазоне от 0x6800 до 0x7BFF определяются классом сообщения. |
| [get_Tag](./get_tag/) | Тег свойства — это 32-битное число, содержащее уникальный идентификатор свойства в битах 16‑31 и тип свойства в битах 0‑15. |
| [GetHashCode](./gethashcode/) | Служит хеш-функцией для типа. |
| [to_PidTagPropertyDescriptor](./to_pidtagpropertydescriptor/) | Преобразует значение тега в помеченное свойство |
| [ToString](./tostring/) | Возвращает строку, представляющую описание свойства. |
| [operator!=](./operator/) | Определяет, не равны ли указанные объекты друг другу. |
| [operator==](./operator/) | Определяет, равны ли указанные объекты друг другу. |

