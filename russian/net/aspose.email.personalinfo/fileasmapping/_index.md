---
title: "Перечисление FileAsMapping"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.PersonalInfo.FileAsMapping. Указывает, как генерировать и пересчитывать значение свойства FileAs, когда изменяются другие свойства имени контакта."
type: docs
weight: 18400
url: /ru/net/aspose.email.personalinfo/fileasmapping/
---
## FileAsMapping enumeration

Указывает, как генерировать и пересчитывать значение свойства FileAs при изменении других свойств имени контакта.

```csharp
public enum FileAsMapping : long
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Empty | `0` | Пустое значение. Сопоставление file-as не применяется. |
| DisplayName | `12289` | DisplayName. Использует отображаемое имя контакта в качестве значения file-as. |
| FirstName | `14854` | GivenName. Использует имя в качестве значения file-as. |
| LastName | `14865` | Surname. Использует фамилию в качестве значения file-as. |
| Organization | `14870` | CompanyName. Использует название организации или компании в качестве значения file-as. |
| FirstMiddleLastGen | `14854` | GivenName MiddleName Surname Generation. Файлы формируются по имени, отчеству и фамилии с суффиксом. |
| LastFirstMiddle | `32791` | Surname, GivenName MiddleName. Файлы под фамилией с именем и отчеством. |
| LastFirstMiddle2 | `32816` | SurnameGivenName MiddleName. Файлы под фамилией без запятой, с отчеством. |
| LastFirstMiddle3 | `32817` | Surname GivenName MiddleName. Файлы под фамилией с пробелом, с отчеством. |
| OrgLastFirstMiddle | `32792` | CompanyName\\r\\nSurname, GivenName MiddleName. Файлы под названием компании, затем имя. |
| OrgLastFirstMiddle2 | `32818` | CompanyName\\r\\nSurnameGivenName MiddleName. Файлы под названием компании, затем фамилия без запятой. |
| OrgLastFirstMiddle3 | `32819` | CompanyName\\r\\nSurname GivenName MiddleName. Файлы под названием компании, затем фамилия с пробелом. |
| LastFirstMiddleOrg | `32793` | Surname, GivenName MiddleName\\r\\nCompanyName. Файлы под именем, затем название компании. |
| LastFirstMiddleOrg2 | `32820` | SurnameGivenName MiddleName\\r\\nCompanyName. Файлы под фамилией без запятой, затем компания. |
| LastFirstMiddleOrg3 | `32821` | Surname GivenName PidTagMiddleName\\r\\nCompanyName. Файлы под фамилией с пробелом, затем компания. |
| LastFirstMiddleGen | `32822` | Surname GivenName MiddleName Generation. Файлы под фамилией с полным именем и суффиксом. |
| LastFirstMiddleGen2 | `32824` | SurnameGivenName MiddleName Generation. Файлы под фамилией без запятой, с полным именем и суффиксом. |
| BestMatch | `4294967293` | Указывает, что при отображении контакта приложение должно попытаться использовать текущее значение dispidFileUnder и другие свойства контакта, чтобы найти «наилучшее соответствие» для dispidFileUnderId. |
| AccordingToLocale | `4294967294` | Указывает, что при отображении контакта приложение должно выбрать соответствующие значения по умолчанию (в соответствии с языковой локалью) для dispidFileUnderId и обновить dispidFileUnder, чтобы соответствовать выбору. |
| None | `4294967295` | Указывает, что FileUnder задаётся пользователем и не должен изменяться при изменении другого свойства имени контакта. То есть значение FileUnder не формируется из других свойств. |

## Замечания

Эта перечисление определяет правила сопоставления для генерации значения свойства `FileAs` на основе других свойств имени контакта. Свойство `FileAs` используется приложениями управления контактами для определения способа сортировки и отображения контактов.

Значения соответствуют версии MS-OXPROPS 16.2 от 31.07.2014 и включают различные комбинации имени, фамилии, названия компании и поколенческих суффиксов.

Используйте [`FileAsMapping`](../contact/fileasmapping/), чтобы указать правило автоматической генерации значения FileAs.

## Примеры

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";
contact.CompanyName = "Contoso Ltd";

// Автоматически генерировать FileAs на основе названия компании, затем имени
contact.FileAsMapping = FileAsMapping.OrgLastFirstMiddle;

// FileAs будет: \"Contoso Ltd\\nDoe, John\"
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


