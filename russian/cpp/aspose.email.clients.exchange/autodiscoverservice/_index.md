---
title: "класс Aspose::Email::Clients::Exchange::AutodiscoverService"
linktitle: "AutodiscoverService"
articleTitle: "AutodiscoverService"
second_title: "Aspose.Email for C++"
description: "Представляет привязку к службе Exchange Autodiscover."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.exchange/autodiscoverservice/
---

## AutodiscoverService class

**Inherits:** Aspose::Email::Clients::Exchange::AutodiscoverServiceBase

Представляет привязку к службе Exchange Autodiscover.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AutodiscoverService (8 overloads)](./autodiscoverservice/) | Инициализирует новый экземпляр класса AutodiscoverService. |

## Методы

| Имя | Описание |
| --- | --- |
| [Func](./func/) |  |
| [FuncC](./funcc/) |  |
| [Assert](./assert/) |  |
| [CreateExceptionResponse](./createexceptionresponse/) |  |
| [get_DnsServerAddress](./get_dnsserveraddress/) | Получает адрес DNS‑сервера. |
| [get_Domain](./get_domain/) | Получает домен, к которому привязана эта служба. Когда это свойство установлено, имя домена используется для автоматического определения URL службы Autodiscover. |
| [get_EnableScpLookup](./get_enablescplookup/) | Получает значение, указывающее, должна ли AutodiscoverService выполнять поиск записей SCP (ServiceConnectionPoint) при определении URL службы Autodiscover. |
| [get_GetScpUrlsForDomainCallback](./get_getscpurlsfordomaincallback/) | Получает делегат, используемый для разрешения URL‑ов Autodiscover SCP для указанного домена. |
| [get_IsExternal](./get_isexternal/) | Получает значение, указывающее, является ли служба Autodiscover, на которую указывает URL, внутренней (внутри корпоративной сети) или внешней (вне корпоративной сети). |
| [get_RedirectionUrlValidationCallback](./get_redirectionurlvalidationcallback/) | Получает обратный вызов проверки URL перенаправления. |
| [get_Url](./get_url/) | Получает URL, к которому привязана эта служба. |
| [GetAutodiscoverServiceHosts](./getautodiscoverservicehosts/) | Получает список хостов службы autodiscover. |
| [GetAutodiscoverServiceUrls](./getautodiscoverserviceurls/) | Получает список URL‑ов службы autodiscover. |
| [GetDomainSettings (3 overloads)](./getdomainsettings/) | Извлекает указанные параметры для набора доменов. |
| [GetLegacyUserSettings](./getlegacyusersettings/) | Вызывает устаревшую службу Autodiscover для получения параметров конфигурации. |
| [GetRedirectionUrlFromDnsSrvRecord](./getredirectionurlfromdnssrvrecord/) | Получает запись SRV autodiscover в DNS и формирует URL autodiscover. |
| [GetUserSettings (2 overloads)](./getusersettings/) | Получает пользовательские настройки с помощью службы Autodiscover SOAP. |
| [GetUsersSettings](./getuserssettings/) | Извлекает указанные параметры для набора пользователей. |
| [InternalGetLegacyUserSettings](./internalgetlegacyusersettings/) | Получает пользовательские настройки из устаревшей конечной точки Autodiscover. |
| [InternalGetSoapUserSettings](./internalgetsoapusersettings/) | Вызывает службу SOAP Autodiscover для получения пользовательских настроек по одному адресу SMTP. |
| [PrepareHttpWebRequestForUrl](./preparehttpwebrequestforurl/) | Создаёт экземпляр HttpWebRequest и инициализирует его соответствующими параметрами на основе конфигурации этого сервисного объекта. |
| [ProcessHttpErrorResponse](./processhttperrorresponse/) | Обрабатывает ответ об ошибке HTTP. |
| [set_DnsServerAddress](./set_dnsserveraddress/) | Устанавливает адрес DNS‑сервера. |
| [set_Domain](./set_domain/) | Устанавливает домен, к которому привязана эта служба. Когда это свойство установлено, имя домена используется для автоматического определения URL службы Autodiscover. |
| [set_EnableScpLookup](./set_enablescplookup/) | Устанавливает значение, указывающее, должна ли AutodiscoverService выполнять поиск записей SCP (ServiceConnectionPoint) при определении URL службы Autodiscover. |
| [set_GetScpUrlsForDomainCallback](./set_getscpurlsfordomaincallback/) | Устанавливает делегат, используемый для разрешения URL‑ов Autodiscover SCP для указанного домена. |
| [set_IsExternal](./set_isexternal/) | Получает значение, указывающее, является ли служба Autodiscover, на которую указывает URL, внутренней (внутри корпоративной сети) или внешней (вне корпоративной сети). |
| [set_RedirectionUrlValidationCallback](./set_redirectionurlvalidationcallback/) | Устанавливает обратный вызов проверки URL перенаправления. |
| [set_Url](./set_url/) | Устанавливает URL, к которому привязан этот сервис. |
| [TraceResponse](./traceresponse/) | Отслеживает ответ. |
| [ValidateParam](./validateparam/) |  |
| [AutodiscoverMaxRedirections](./autodiscovermaxredirections/) | Максимальное количество URL (или адресных) перенаправлений, которые будут выполнены при вызове Autodiscover |

