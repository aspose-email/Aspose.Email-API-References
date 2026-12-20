---
title: "MhtSaveOptions"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 530
url: /ru/python-net/aspose.email/mhtsaveoptions/
---

## MhtSaveOptions class

Позволяет указать дополнительные параметры при сохранении MailMessage в формате Mhtml.

Тип MhtSaveOptions раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MhtSaveOptions() | Инициализирует новый экземпляр этого класса, который может использоваться для сохранения MailMessage в формате Mhtml. |
## Свойства
| Имя | Описание |
| :- | :- |
| mail_message_save_type |  |
| default_eml |  |
| default_emlx |  |
| default_msg |  |
| default_msg_unicode |  |
| default_oft |  |
| default_mhtml |  |
| default_html |  |
| rendered_contact_fields | Определяет группы полей Contact, которые будут включены в выходной mhtml.<br/>            Значение по умолчанию — ContactFieldsSet.AllExisting. |
| css_styles | Получает или задает дополнительные CSS‑стили для форматировщика. |
| default_page_header_format | Формат заголовка страницы по умолчанию. |
| default_header_format | Формат строки заголовка по умолчанию. |
| before_headers_format | Формат перед заголовками. |
| after_headers_format | Формат после заголовков. |
| rendering_headers | Получает список заголовков для рендеринга. |
| timeout | Ограничивает время в миллисекундах форматирования сообщения при сохранении в Mht.<br/>            Значение по умолчанию 3 сек. |
| mht_format_options | Определяет дополнительные параметры при сохранении в формате MHTML.<br/>            Значение по умолчанию — MhtFormatOptions.WriteHeader | MhtFormatOptions.WriteOutlineAttachments. |
| preserve_original_boundaries | Определяет, нужно ли сохранять оригинальные границы в сообщении электронной почты при сохранении. |
| check_body_content_encoding | Определяет, необходимо ли проверять кодировку содержимого тела сообщения при сохранении. По умолчанию значение равно false. |
| save_attachments | Получает или задает значение, указывающее, сохранять ли вложения. |
| preserve_original_date | Определяет, нужно ли сохранять оригинальную дату в сообщении электронной почты при сохранении.<br/>            Значение по умолчанию — true. |
| skip_inline_images | Определяет, следует ли пропускать ссылки на изображения при сохранении в mhtml.<br/>            Значение по умолчанию — false. |
| save_all_headers | Определяет, нужно ли сохранять все заголовки в результирующем mhtml.<br/>            Значение по умолчанию — false. |
| saved_headers | Получает список заголовков, которые будут присутствовать в сохранённом содержимом mhtml.<br/>            Значение по умолчанию — пустой список. |
## Методы
| Имя | Описание |
| :- | :- |
| create_save_options(save_type) |  |

### См. также

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

