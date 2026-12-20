---
title: "MapiConversionOptions"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 490
url: /ru/python-net/aspose.email.mapi/mapiconversionoptions/
---

## MapiConversionOptions class

Этот класс позволяет пользователю указать дополнительные параметры при преобразовании из MailMessage в MapiMessage.

Тип MapiConversionOptions раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MapiConversionOptions() | Инициализирует новый экземпляр класса [MapiConversionOptions](/email/python-net/aspose.email.mapi/mapiconversionoptions/). |
| MapiConversionOptions(format) | Инициализирует новый экземпляр класса MapiConversionOptions |
## Свойства
| Имя | Описание |
| :- | :- |
| format | Представляет формат сообщения Outlook. |
| preserve_signature | Установите в true, если подпись должна быть сохранена. |
| remove_signature | Получает или задает значение, указывающее, будет ли подпись удалена при конвертации. |
| use_body_compression | Установите в true, если требуется сжатие тела RTF. |
| preserve_original_dates | Получает или задает значение, указывающее, необходимо ли генерировать <br/>            новые даты сохранения и изменения при конвертации сообщения. |
| preserve_empty_dates | Получает или задает значение, указывающее, необходимо ли генерировать <br/>            новые даты сохранения и изменения при конвертации сообщения. |
| preserve_original_addresses | Получает или задает значение, указывающее, необходимо ли сохранять <br/>            оригинальное значение почтовых адресов (без проверки). |
| preserve_embedded_message_format | Получает или задает значение, указывающее, необходимо ли сохранять формат EML <br/>            вложенного сообщения при конвертации в MapiMessage. По умолчанию значение равно false. |
| ascii_format | Возвращает MapiConversionOptions с OutlookMessageFormat равен ASCII(PreserveSignature is False, UseBodyCompression is False). |
| unicode_format | Возвращает MapiConversionOptions с OutlookMessageFormat равен Unicode(PreserveSignature is False, UseBodyCompression is False). |
| forced_rtf_body_for_appointment | Получает или задает значение, указывающее, необходимо ли использовать принудительное тело RTF для встречи.<br/>            Значение по умолчанию — true. |

### См. также

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

