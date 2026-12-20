---
title: "MsgSaveOptions"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 590
url: /ru/python-net/aspose.email/msgsaveoptions/
---

## MsgSaveOptions class

Этот класс позволяет пользователю указать дополнительные настройки при сохранении MailMessage в форматах Msg(ASCII) и Msg(Unicode).

Тип MsgSaveOptions раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MsgSaveOptions(save_type) | Инициализирует новый экземпляр класса MsgSaveOptions |
## Свойства
| Имя | Описание |
| :- | :- |
| mail_message_save_type | Представляет тип сохранения почтового сообщения. Он может быть в формате eml, msg (ASCII или Unicode), mhtml или html.<br/>            Значение по умолчанию — Eml. |
| default_eml | Получает параметры со значениями по умолчанию для сохранения сообщения в формате Eml. |
| default_emlx | Получает параметры со значениями по умолчанию для сохранения сообщения в формате Emlx. |
| default_msg | Получает параметры со значениями по умолчанию для сохранения сообщения в формате Msg (ASCII). |
| default_msg_unicode | Получает параметры со значениями по умолчанию для сохранения сообщения в формате Msg (Unicode). |
| default_oft | Получает параметры со значениями по умолчанию для сохранения сообщения в формате шаблона Outlook (Oft). |
| default_mhtml | Получает параметры со значениями по умолчанию для сохранения сообщения в формате Mhtml. |
| default_html | Получает параметры со значениями по умолчанию для сохранения сообщения в формате Html. |
| preserve_original_dates | Получает или задает значение, указывающее, необходимо ли генерировать <br/>            новые даты сохранения и изменения при сохранении сообщения.<br/>            По умолчанию значение равно true, что означает, что даты создания и изменения не будут установлены в DateTime.Now. |
| preserve_signature | Установите в true, если подпись должна быть сохранена. |
| save_as_template | Установите значение true, если необходимо сохранить как шаблон файла Outlook (формат OFT). |
## Методы
| Имя | Описание |
| :- | :- |
| create_save_options(save_type) |  |

### См. также

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

