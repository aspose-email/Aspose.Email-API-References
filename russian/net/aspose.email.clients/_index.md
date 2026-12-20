---
title: "Aspose.Email.Clients"
second_title: "Aspose.Email для .NET справка по API"
description: "Типы, общие для всех почтовых клиентов, такие как учетные данные, OAuth‑токены, прокси и параметры подключения."
type: docs
weight: 70
url: /ru/net/aspose.email.clients/
---
Типы, общие для всех почтовых клиентов, такие как учётные данные, токены OAuth, прокси и настройки соединения.

## Классы

| Класс | Описание |
| --- | --- |
| [AsyncCommandResultEventArgs](./asynccommandresulteventargs/) | [`AsyncCommandResultEventArgs`](../aspose.email.clients/asynccommandresulteventargs/) содержит данные события. |
| [BindIPEndPointHandler](./bindipendpointhandler/) | Используйте BindIPEndPointHandler, если вам необходимо использовать конкретную локальную конечную точку. |
| [CommandStatus](./commandstatus/) | Указывает результат операции. |
| [EmailClient](./emailclient/) | Представляет клиент, который создает соединение с сервером, используя учетные данные хоста. |
| [HttpProxy](./httpproxy/) | Клиент HTTP‑прокси. |
| [MessageInfoBase](./messageinfobase/) | MessageInfo представляет информацию о письме, полученную с почтового сервера. |
| [NameValuePair](./namevaluepair/) | Расширенное свойство. |
| [NetworkException](./networkexception/) | Выбрасывается, если происходит сбой сетевого соединения. |
| [OAuthNetworkCredential](./oauthnetworkcredential/) | Представляет NetworkCredential для OAuth‑аутентификации. |
| [OAuthToken](./oauthtoken/) | Содержит данные OAuth‑токена, такие как значение токена, тип токена, дата истечения. |
| [PageInfo](./pageinfo/) | Содержит информацию о полученной странице, когда используются методы постраничного вывода. |
| [PipeliningStatus](./pipeliningstatus/) | Определяет статус конвейеризации для почтового клиента. |
| [Proxy](./proxy/) | Базовый клиент прокси. |
| [SocksProxy](./socksproxy/) | Клиент SOCKS‑прокси. Поддерживаемые версии протокола — SOCKS4 и SOCKS5. |
| [TokenProvider](./tokenprovider/) | Класс TokenProvider позволяет получать токен доступа для почтовых сервисов. |
## Интерфейсы

| Интерфейс | Описание |
| --- | --- |
| [IAsyncResultExt](./iasyncresultext/) | Представляет расширенный статус асинхронной операции. |
| [IAsyncTokenProvider](./iasynctokenprovider/) | Определяет интерфейс, позволяющий асинхронно получать токен доступа. |
| [ICommand](./icommand/) | Определяет команду. |
| [IConnection](./iconnection/) | IConnectionAdapter позволяет управлять соединением с сервером. |
| [IMultipleServicesTokenProvider](./imultipleservicestokenprovider/) | Определяет интерфейс, позволяющий получать токен доступа. |
| [ITokenProvider](./itokenprovider/) | Определяет интерфейс, позволяющий получать токен доступа. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [AsyncCommandResults](./asynccommandresults/) | Результат асинхронной команды. |
| [CompressionType](./compressiontype/) | Типы сжатия, используемые почтовыми протоколами. |
| [ConnectionAsgmtType](./connectionasgmttype/) | Определяет алгоритм распределения соединений в многопоточной среде. |
| [ConnectionState](./connectionstate/) | Описывает текущее состояние соединения. |
| [HttpAuthenticationMethods](./httpauthenticationmethods/) | Методы аутентификации, поддерживаемые HTTP‑прокси. |
| [MultiConnectionMode](./multiconnectionmode/) | Перечислите режимы, указывающие, как клиент должен использовать несколько соединений для операций с высокой нагрузкой. |
| [PipeliningMode](./pipeliningmode/) | Определяет, как почтовый клиент поддерживает конвейеризацию |
| [SecurityOptions](./securityoptions/) | Режим безопасности для почтового клиента |
| [SocksAuthenticationMethods](./socksauthenticationmethods/) | Методы аутентификации, поддерживаемые протоколом SOCKS |
| [SocksVersion](./socksversion/) | Версии протокола SOCKS |
| [TokenType](./tokentype/) | Определяет типы OAuth‑токенов |


