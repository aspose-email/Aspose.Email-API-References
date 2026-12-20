---
title: "ExchangeMailboxAuditGroupActivity"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 100
url: /ru/python-net/aspose.email.clients.activity/exchangemailboxauditgroupactivity/
---

## ExchangeMailboxAuditGroupActivity class



Тип ExchangeMailboxAuditGroupActivity раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| ExchangeMailboxAuditGroupActivity() | Инициализирует новый экземпляр класса ExchangeMailboxAuditGroupActivity |
## Свойства
| Имя | Описание |
| :- | :- |
| id | Уникальный идентификатор записи аудита.<br/>            Обязательно: Да |
| record_type | Тип операции, указанный в записи. <br/>            Обязательно: Да |
| creation_time | Дата и время в координированном всемирном времени (UTC), когда пользователь выполнил действие.<br/>            Обязательно: Да |
| operation | Имя действия пользователя или администратора. <br/>            Для описания наиболее распространённых операций/действий см. Поиск в журнале аудита в Office 365 Protection Center. <br/>            Для административных действий Exchange это свойство указывает имя выполненной команды (cmdlet). <br/>            Для событий Dlp это может быть \"DlpRuleMatch\", \"DlpRuleUndo\" или \"DlpInfo\", которые описаны в разделе \"DLP schema\" ниже.<br/>            Обязательно: Да |
| organization_id | GUID вашего арендатора Office 365 организации. <br/>            Это значение всегда будет одинаковым для вашей организации, независимо от сервиса Office 365, в котором оно используется.<br/>            Обязательно: Да |
| user_type | Тип пользователя, выполнившего операцию. <br/>            Обязательно: Да |
| user_key | Альтернативный идентификатор пользователя, указанный в свойстве UserId. <br/>            Например, это свойство заполняется уникальным идентификатором паспорта (PUID) для событий, выполненных пользователями в SharePoint, OneDrive for Business и Exchange. <br/>            Это свойство также может содержать то же значение, что и свойство UserID, для событий в других сервисах и событий, выполненных системными учетными записями.<br/>            Обязательно: Да |
| workload | Сервис Office 365, в котором произошло действие, указывается в строке Workload. Возможные значения этого свойства:<br/>                Exchange<br/>                SharePoint<br/>                OneDrive<br/>                AzureActiveDirectory<br/>                SecurityComplianceCenter<br/>                Sway<br/>                ThreatIntelligence<br/>            Обязательно: Нет |
| result_status | Указывает, было ли действие (указанное в свойстве Operation) успешным или нет. <br/>            Возможные значения: Succeeded, PartiallySucceded или Failed. <br/>            Для административных действий Exchange значение может быть True или False.<br/>            Обязательно: Нет |
| object_id | Для активности SharePoint и OneDrive for Business — полное имя пути к файлу или папке, к которым обратился пользователь. <br/>            Для аудита административных действий Exchange — имя объекта, изменённого командой (cmdlet).<br/>            Обязательно: Нет |
| user_id | UPN (User Principal Name) пользователя, выполнившего действие (указанное в свойстве Operation), которое привело к записи в журнале; <br/>            например, my_name@my_domain_name. <br/>            Обратите внимание, что записи о действиях, выполненных системными учетными записями (например, SHAREPOINT\\system или NT AUTHORITY\\SYSTEM), также включаются.<br/>            Обязательно: Да |
| client_ip | IP-адрес устройства, использованного при регистрации действия. <br/>            IP-адрес отображается в формате IPv4 или IPv6.<br/>            Обязательно: Да |
| scope | Было ли это событие создано обслуживаемым сервисом O365 или локальным сервером? <br/>            Возможные значения: online и onprem. Обратите внимание, что SharePoint — единственная нагрузка, в настоящее время отправляющая события с локальных серверов в O365.<br/>            Обязательно: Нет |
| папка | Папка, в которой находится группа элементов. |
| cross_mailbox_operations | Указывает, включала ли операция более одной почтовой ящика. |
| dest_mailbox_id | Устанавливается только если параметр CrossMailboxOperations равен True. Указывает GUID целевого почтового ящика. |
| dest_mailbox_owner_upn | Устанавливается только если параметр CrossMailboxOperations равен True. Указывает UPN владельца целевого почтового ящика. |
| dest_mailbox_owner_sid | Устанавливается только если параметр CrossMailboxOperations равен True. Указывает SID целевого почтового ящика. |
| dest_mailbox_owner_master_account_sid | Устанавливается только если параметр CrossMailboxOperations равен True. Указывает SID основной учетной записи владельца целевого почтового ящика. |
| dest_folder | Папка назначения, для операций, таких как перемещение. |
| folders | Информация о исходных папках, участвующих в операции; например, если папки выбраны и затем удалены. |
| affected_items | Информация о каждом элементе в группе. |

### См. также

* namespace [aspose.email.clients.activity](/email/python-net/aspose.email.clients.activity/)
* assembly [Aspose.Email](/email/python-net/)

