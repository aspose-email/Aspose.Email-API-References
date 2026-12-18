---
title: "пространство имен Aspose::Email::Clients"
linktitle: "Aspose::Email::Clients"
articleTitle: "Aspose::Email::Clients"
second_title: "Aspose.Email for C++"
description: "Пространство имён Aspose::Email::Clients поставляет базовые абстракции клиентов и утилиты для отправки, получения и управления электронными коммуникациями."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients/
---

## Aspose::Email::Clients namespace

Он определяет интерфейсы, такие как IConnection и ICommand, конкретные клиентские классы, поддержку прокси и типы асинхронных операций, позволяя разработчикам интегрировать функциональность электронной почты через различные протоколы. Используйте эти типы для создания надёжных почтовых клиентских приложений с настраиваемой сетевой инфраструктурой и обработкой ошибок.


## Классы

| Имя | Описание |
| --- | --- |
| [AsyncCommandResultEventArgs](./asynccommandresulteventargs/) | AsyncCommandResultEventArgs содержит данные события. |
| [CommandStatus](./commandstatus/) | Указывает результат операции. |
| [Details_NetworkException](./details_networkexception/) | Выбрасывается, если происходит сбой сетевого соединения. |
| [EmailClient](./emailclient/) | Представляет клиент, который создает соединение с сервером, используя учетные данные хоста |
| [HttpProxy](./httpproxy/) | Клиент HTTP‑прокси. |
| [IAsyncResultExt](./iasyncresultext/) | Представляет расширенный статус асинхронной операции. |
| [ICommand](./icommand/) | Определяет команду. |
| [IConnection](./iconnection/) | IConnectionAdapter позволяет управлять соединением с сервером. |
| [IMultipleServicesTokenProvider](./imultipleservicestokenprovider/) | Определяет интерфейс, позволяющий получать токен доступа. |
| [ITokenProvider](./itokenprovider/) | Определяет интерфейс, позволяющий получать токен доступа. |
| [MessageInfoBase](./messageinfobase/) | MessageInfo представляет информацию о письме электронной почты, полученную с почтового сервера. |
| [NameValuePair](./namevaluepair/) | Расширенное свойство. |
| [OAuthNetworkCredential](./oauthnetworkcredential/) | Представляет NetworkCredential для OAuth‑аутентификации. |
| [OAuthToken](./oauthtoken/) | Содержит данные OAuth‑токена, такие как значение токена, тип токена, дата истечения. |
| [PageInfo](./pageinfo/) | Содержит информацию о полученной странице при использовании методов постраничного вывода. |
| [PipeliningStatus](./pipeliningstatus/) | Определяет статус конвейеризации для почтового клиента. |
| [Proxy](./proxy/) | Базовый клиент прокси. |
| [SecurityOptionsExtensions](./securityoptionsextensions/) |  |
| [SocksProxy](./socksproxy/) | Клиент SOCKS‑прокси. Поддерживаемые версии протокола — SOCKS4 и SOCKS5. |
| [TokenProvider](./tokenprovider/) | Класс TokenProvider позволяет получать токен доступа для почтовых сервисов. |

## Перечисления

| Имя | Описание |
| --- | --- |
| [AsyncCommandResults](./asynccommandresults/) | Результат асинхронной команды. |
| [CompressionType](./compressiontype/) | Типы сжатия, используемые почтовыми протоколами |
| [ConnectionAsgmtType](./connectionasgmttype/) | Определяет алгоритм распределения соединений в многопоточной среде |
| [ConnectionState](./connectionstate/) | Описывает текущее состояние соединения. |
| [HttpAuthenticationMethods](./httpauthenticationmethods/) | Методы аутентификации, поддерживаемые HTTP‑прокси |
| [MultiConnectionMode](./multiconnectionmode/) | Перечисляет режимы, указывающие, как клиент должен использовать несколько соединений для h |
| [PipeliningMode](./pipeliningmode/) | Определяет, как почтовый клиент поддерживает конвейеризацию |
| [SecurityOptions](./securityoptions/) | Режим безопасности для почтового клиента |
| [SocksAuthenticationMethods](./socksauthenticationmethods/) | Методы аутентификации, поддерживаемые протоколом SOCKS |
| [SocksVersion](./socksversion/) | Версии протокола SOCKS |
| [TokenType](./tokentype/) | Определяет типы OAuth‑токенов |

