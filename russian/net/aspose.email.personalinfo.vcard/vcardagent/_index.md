---
title: "Класс VCardAgent"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.VCard.VCardAgent класс. Представляет свойство агента vCard AGENT — другое лицо, действующее от имени контакта, например, помощник или секретарь."
type: docs
weight: 18550
url: /ru/net/aspose.email.personalinfo.vcard/vcardagent/
---
## VCardAgent class

Представляет свойство agent vCard (AGENT): другое лицо, действующее от имени контакта, например помощник или секретарь.

```csharp
public sealed class VCardAgent
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardAgent](vcardagent/)() | Инициализирует новый экземпляр класса `VCardAgent` без установленного агента. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AgentCard](../../aspose.email.personalinfo.vcard/vcardagent/agentcard/) { get; set; } | Получает или задает vCard агента, встроенный в текущий. |
| [Uri](../../aspose.email.personalinfo.vcard/vcardagent/uri/) { get; set; } | Получает или задает адрес, по которому хранится vCard агента. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardagent/valuelocation/) { get; set; } | Получает или задает, описывается ли агент встроенным vCard или ссылкой на него. |

## Замечания

Агент контакта хранится в [`Agent`](../vcardorganization/agent/), который раскрывается через [`Organization`](../vcardcontact/organization/).

Агент описывается либо собственным vCard, встроенным в текущий и доступным через [`AgentCard`](./agentcard/), либо адресом, указывающим на такой vCard, в [`Uri`](./uri/). [`ValueLocation`](./valuelocation/) указывает, какой из вариантов применяется.

## Примеры

[C#]

```csharp
var agent = new VCardAgent();
agent.ValueLocation = VCardValueLocation.URI;
agent.Uri = "https://www.company.com/assistant.vcf";
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


