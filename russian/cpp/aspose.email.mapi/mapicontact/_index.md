---
title: "класс Aspose::Email::Mapi::MapiContact"
linktitle: "MapiContact"
articleTitle: "MapiContact"
second_title: "Aspose.Email for C++"
description: "Представляет элемент контакта MAPI."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapicontact/
---

## MapiContact class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

Представляет элемент контакта MAPI.

Этот класс служит обёрткой для MapiMessage, упрощая процесс обработки контактной информации из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа к данным контактов и их изменения внутри сообщения MAPI.

Следующий пример демонстрирует, как получить объект MapiContact из MapiMessage.

```csharp
var msg = MapiMessage.Load("contact.msg");
 
// Проверьте, является ли загруженное сообщение поддерживаемым типом контакта
if (msg.SupportedType == MapiItemType.Contact)
{
 // Преобразуйте сообщение MAPI в объект MapiContact
    var mapiContact = (MapiContact)msg.ToMapiMessageItem();
 
 // Отобразите некоторую информацию о контакте
    Console.WriteLine(mapiContact.NameInfo.DisplayName);
    Console.WriteLine(mapiContact.ElectronicAddresses.Email1.EmailAddress);
}
```

```vb
Dim msg = MapiMessage.Load("contact.msg")
 
' Check if the loaded message is a supported contact type
If msg.SupportedType = MapiItemType.Contact Then
    ' Convert the MAPI message to a MapiContact object
    Dim mapiContact = DirectCast(msg.ToMapiMessageItem(), MapiContact)
 
 ' Display some contact info
    Console.WriteLine(mapiContact.NameInfo.DisplayName)
    Console.WriteLine(mapiContact.ElectronicAddresses.Email1.EmailAddress)
End If
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiContact (6 overloads)](./mapicontact/) | Инициализирует новый экземпляр класса MapiContact |

## Методы

| Имя | Описание |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | Преобразует объект контакта в сообщение MAPI |
| [FromVCard (6 overloads)](./fromvcard/) | Считывает MapiContact из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0 |
| [get_Attachments](./get_attachments/) | Получает вложения контакта. |
| [get_ElectronicAddresses](./get_electronicaddresses/) | Укажите свойства для до трёх разных электронных адресов и трёх разных факсовых адресов |
| [get_Events](./get_events/) | Укажите события, связанные с контактом |
| [get_GoogleId](./get_googleid/) | Используется только для указания URI сервера контакта GmailClient |
| [get_NameInfo](./get_nameinfo/) | Свойства используются для указания имени лица, представленного контактом |
| [get_OtherFields](./get_otherfields/) | Укажите другие поля контакта. |
| [get_PersonalInfo](./get_personalinfo/) | Укажите другую дополнительную информацию о контакте |
| [get_Photo](./get_photo/) | Содержит фотографию контакта MapiContactPhoto. |
| [get_PhysicalAddresses](./get_physicaladdresses/) | Укажите три физических адреса: домашний адрес, рабочий адрес и другой адрес. Один из адресов может быть отмечен как почтовый адрес |
| [get_PidTagUrlName](./get_pidtagurlname/) | Используется только для указания URI сервера контакта WebDav. |
| [get_ProfessionalInfo](./get_professionalinfo/) | Свойства используются для хранения профессиональных данных о лице, представленном контактом |
| [get_Telephones](./get_telephones/) | Укажите телефонные номера контакта. |
| [GetUnderlyingMessage](./getunderlyingmessage/) | Извлекает базовый объект MapiMessage. |
| [Save (6 overloads)](./save/) | Сохраняет этот MapiContact в указанный поток в формате vCard. Поддерживаемая версия vCard — 2.1. |
| [set_ElectronicAddresses](./set_electronicaddresses/) | Укажите свойства для до трёх разных электронных адресов и трёх разных факсовых адресов |
| [set_Events](./set_events/) | Укажите события, связанные с контактом |
| [set_GoogleId](./set_googleid/) | Используется только для указания URI сервера контакта GmailClient |
| [set_NameInfo](./set_nameinfo/) | Свойства используются для указания имени лица, представленного контактом |
| [set_OtherFields](./set_otherfields/) | Укажите другие поля контакта. |
| [set_PersonalInfo](./set_personalinfo/) | Укажите другую дополнительную информацию о контакте |
| [set_Photo](./set_photo/) | Содержит фотографию контакта MapiContactPhoto. |
| [set_PhysicalAddresses](./set_physicaladdresses/) | Укажите три физических адреса: домашний адрес, рабочий адрес и другой адрес. Один из адресов может быть отмечен как почтовый адрес |
| [set_PidTagUrlName](./set_pidtagurlname/) | Используется только для указания URI сервера контакта WebDav. |
| [set_ProfessionalInfo](./set_professionalinfo/) | Свойства используются для хранения профессиональных данных о лице, представленном контактом |
| [set_Telephones](./set_telephones/) | Укажите телефонные номера контакта. |
| [SetBodyContent](./setbodycontent/) | Устанавливает содержимое тела. |
| [ContactClass](./contactclass/) | Представляет класс сообщения. |

