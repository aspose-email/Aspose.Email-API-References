---
title: "Класс MailPrinter"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Printing.MailPrinter. Представляет принтер для почтовых сообщений"
type: docs
weight: 20130
url: /ru/net/aspose.email.printing/mailprinter/
---
## MailPrinter class

Представляет принтер для почтовых сообщений.

```csharp
public sealed class MailPrinter : IPrintSettingsProvider
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MailPrinter](mailprinter/#constructor)() | Инициализирует новый экземпляр класса `MailPrinter` с настройкой бумаги A4 для размера страницы и полями 0.5in со всех сторон. |
| [MailPrinter](mailprinter/#constructor_1)(IPrintSettingsProvider) | Инициализирует новый экземпляр класса `MailPrinter`, используя предоставленный поставщик настроек. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CultureName](../../aspose.email.printing/mailprinter/culturename/) { get; set; } | Получает или задает имя культуры в формате languagecode2-country/regioncode2. |
| [DpiX](../../aspose.email.printing/mailprinter/dpix/) { get; set; } | Получает или задает горизонтальное DPI. |
| [DpiY](../../aspose.email.printing/mailprinter/dpiy/) { get; set; } | Получает или задает вертикальное DPI. |
| [FormattingFlags](../../aspose.email.printing/mailprinter/formattingflags/) { get; set; } | Получает или задает параметры принтера. |
| [MarginBottom](../../aspose.email.printing/mailprinter/marginbottom/) { get; set; } | Получает или задает нижний отступ. |
| [MarginLeft](../../aspose.email.printing/mailprinter/marginleft/) { get; set; } | Получает или задает левый отступ. |
| [MarginRight](../../aspose.email.printing/mailprinter/marginright/) { get; set; } | Получает или задает правый отступ. |
| [MarginTop](../../aspose.email.printing/mailprinter/margintop/) { get; set; } | Получает или задает верхний отступ. |
| [PageHeight](../../aspose.email.printing/mailprinter/pageheight/) { get; set; } | Получает или задает высоту страницы. |
| [PageUnit](../../aspose.email.printing/mailprinter/pageunit/) { get; set; } | Получает или задает единицу измерения страницы. |
| [PageWidth](../../aspose.email.printing/mailprinter/pagewidth/) { get; set; } | Получает или задает ширину страницы. |

## Методы

| Имя | Описание |
| --- | --- |
| [Print](../../aspose.email.printing/mailprinter/print/#print)(MailMessage, Stream, PrintFormat) | Печатает указанный объект сообщения, используя требуемый формат. |
| [Print](../../aspose.email.printing/mailprinter/print/#print_1)(MailMessage, string, PrintFormat) | Печатает указанный объект сообщения, используя требуемый формат. |
| [Print](../../aspose.email.printing/mailprinter/print/#print_2)(MapiMessage, Stream, PrintFormat) | Печатает указанный объект MSG, используя требуемый формат. |
| [Print](../../aspose.email.printing/mailprinter/print/#print_3)(MapiMessage, string, PrintFormat) | Печатает указанный объект MSG, используя требуемый формат. |

### См. также

* interface [IPrintSettingsProvider](../iprintsettingsprovider/)
* namespace [Aspose.Email.Printing](../../aspose.email.printing/)
* assembly [Aspose.Email](../../)


