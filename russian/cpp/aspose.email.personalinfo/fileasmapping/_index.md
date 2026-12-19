---
title: "Перечисление FileAsMapping"
linktitle: "FileAsMapping"
articleTitle: "FileAsMapping"
second_title: "Aspose.Email for C++"
description: "Указывает, как генерировать и пересчитывать значение свойства dispidFileAs при изменении других свойств имени контакта."
type: docs
weight: 10
url: /ru/cpp/aspose.email.personalinfo/fileasmapping/
---

## FileAsMapping enumeration (20 values)

Указывает, как генерировать и пересчитывать значение свойства dispidFileAs при изменении других свойств имени контакта. Совпадает с редакцией MS-OXPROPS 16.2 от 31.07.2014

| Значение | Описание |
| --- | --- |
| Пусто | Пустое значение. |
| DisplayName | DisplayName |
| FirstName | GivenName |
| LastName | Surname |
| Organization | CompanyName |
| FirstMiddleLastGen | Генерация GivenName MiddleName Surname |
| LastFirstMiddle | Фамилия, Имя Отчество |
| ФамилияИмяОтчество2 | ФамилияИмя Отчество |
| ФамилияИмяОтчество3 | Фамилия Имя Отчество |
| ОргФамилияИмяОтчество | CompanyName\r\nФамилия, Имя Отчество |
| ОргФамилияИмяОтчество2 | CompanyName\r\nФамилияИмя Отчество |
| ОргФамилияИмяОтчество3 | CompanyName\r\nФамилия Имя Отчество |
| ФамилияИмяОтчествоОрг | Фамилия, Имя Отчество\r\nCompanyName |
| ФамилияИмяОтчествоОрг2 | ФамилияИмя Отчество\r\nCompanyName |
| ФамилияИмяОтчествоОрг3 | Фамилия Имя PidTagMiddleName\r\nCompanyName |
| ФамилияИмяОтчествоGen | Фамилия Имя Отчество Generation |
| ФамилияИмяОтчествоGen2 | ФамилияИмя Отчество Generation |
| ЛучшееСоответствие | Указывает, что при отображении контакта приложение должно попытаться использовать текущее значение dispidFileUnder и другие свойства контакта, чтобы найти "best match" для dispidFileUnderId среди предыдущих значений в этой таблице. |
| СогласноЛокали | Указывает, что при отображении контакта приложение должно выбрать соответствующие значения по умолчанию (в соответствии с языковой локалью) для dispidFileUnderId и обновить dispidFileUnder в соответствии с выбранным значением. |
| Нет | Указывает, что FileUnder предоставлен пользователем и не должен изменяться, когда меняется другое свойство имени контакта. Т.е. значение FileUnder не формируется из других свойств. |

