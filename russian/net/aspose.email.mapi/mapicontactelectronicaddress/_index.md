---
title: "Класс MapiContactElectronicAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiContactElectronicAddress. Электронный адрес или номер факса контакта"
type: docs
weight: 17140
url: /ru/net/aspose.email.mapi/mapicontactelectronicaddress/
---
## MapiContactElectronicAddress class

Электронный адрес или номер факса контакта.

```csharp
public sealed class MapiContactElectronicAddress : MapiContactAddress
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiContactElectronicAddress](mapicontactelectronicaddress/#constructor)() | Инициализирует новый экземпляр класса `MapiContactElectronicAddress`. |
| [MapiContactElectronicAddress](mapicontactelectronicaddress/#constructor_1)(string) | Инициализирует новый экземпляр класса `MapiContactElectronicAddress` с адресом электронной почты. |
| [MapiContactElectronicAddress](mapicontactelectronicaddress/#constructor_2)(string, string) | Инициализирует новый экземпляр класса `MapiContactElectronicAddress` с номером факса и адресом электронной почты. |
| [MapiContactElectronicAddress](mapicontactelectronicaddress/#constructor_3)(string, string, string) | Инициализирует новый экземпляр класса `MapiContactElectronicAddress`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AddressType](../../aspose.email.mapi/mapicontactelectronicaddress/addresstype/) { get; set; } | Получает или задает тип адреса, например `SMTP` или `EX` (Exchange). |
| [DisplayName](../../aspose.email.mapi/mapicontactelectronicaddress/displayname/) { get; set; } | Получает или задает отображаемое имя адреса. |
| [EmailAddress](../../aspose.email.mapi/mapicontactelectronicaddress/emailaddress/) { get; set; } | Получает или задает адрес электронной почты. |
| [FaxNumber](../../aspose.email.mapi/mapicontactelectronicaddress/faxnumber/) { get; set; } | Получает или задает номер факса. |
| [IsEmpty](../../aspose.email.mapi/mapicontactelectronicaddress/isempty/) { get; } | Возвращает значение, указывающее, не установлено ли ни одно поле адреса. |
| [OriginalDisplayName](../../aspose.email.mapi/mapicontactelectronicaddress/originaldisplayname/) { get; set; } | Получает или задает форму SMTP адреса, используемую, когда сам адрес имеет другой тип. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Equals](../../aspose.email.mapi/mapicontactelectronicaddress/equals/)(object) | Определяет, равен ли указанный объект текущему объекту. |
| override [GetHashCode](../../aspose.email.mapi/mapicontactelectronicaddress/gethashcode/)() | Возвращает хеш-код адреса. |
| override [ToString](../../aspose.email.mapi/mapicontactelectronicaddress/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [implicit operator](../../aspose.email.mapi/mapicontactelectronicaddress/op_implicit/) | Выполняет неявное преобразование из String в `MapiContactElectronicAddress`. |

## Замечания

Строка неявно преобразуется к этому классу, поэтому адрес электронной почты можно назначить напрямую: `contact.ElectronicAddresses.Email1 = \"alice@example.com\";`.

### См. также

* class [MapiContactAddress](../mapicontactaddress/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


