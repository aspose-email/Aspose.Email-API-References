---
title: "O365URLTimeOfClickActivity"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 170
url: /ru/python-net/aspose.email.clients.activity/o365urltimeofclickactivity/
---

## O365URLTimeOfClickActivity class

Расширяет схему Common свойствами, специфичными для данных Office 365 Advanced Threat Protection и Threat Intelligence.<br/>            События Office 365 Advanced Threat Protection (ATP) и Threat Intelligence доступны клиентам Office 365, имеющим подписку ATP, Threat Intelligence или E5. <br/>            Каждое событие в ленте ATP и Threat Intelligence соответствует <br/>            URL‑адресам, на которые пользователь в организации кликнул, и которые были обнаружены как вредоносные в момент клика на основе защиты Office 365 ATP Safe Links.

Тип O365URLTimeOfClickActivity раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| O365URLTimeOfClickActivity() | Инициализирует новый экземпляр класса O365URLTimeOfClickActivity |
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
| app_name | Служба Office 365, из которой был щелкнут URL (например, Почта).<br/>            Обязательно: Да |
| blocked | Это истинно, если щелчок по URL заблокирован защитой Office 365 ATP Safe Links.<br/>            Обязательно: Да |
| clicked_through | Это истинно, если блокировка URL была преодолена (отменена) пользователем в соответствии с политиками организации <br/>            для защиты Office 365 ATP Safe Links.<br/>            Обязательно: Да |
| source_id | Идентификатор службы Office 365, из которой был щелкнут URL (например, для Почты это идентификатор сообщения сети Exchange Online).<br/>            Обязательно: Да |
| time_of_click | Дата и время в координированном всемирном времени (UTC), когда пользователь щелкнул URL.<br/>            Обязательно: Да |
| url | URL, щелкнутый пользователем.<br/>            Обязательно: Да |
| user_ip | IP-адрес пользователя, щелкнувшего URL. IP-адрес отображается в формате IPv4 или IPv6.<br/>            Обязательно: Да |

### См. также

* namespace [aspose.email.clients.activity](/email/python-net/aspose.email.clients.activity/)
* assembly [Aspose.Email](/email/python-net/)

