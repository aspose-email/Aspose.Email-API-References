---
title: "SmtpClient"
second_title: "Aspose.Email for Java API Reference"
description: "Позволяет приложениям отправлять сообщения, используя протокол простой передачи почты SMTP."
type: docs
weight: 674
url: /ru/java/com.aspose.email/smtpclient/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.EmailClient](../../com.aspose.email/emailclient)

**All Implemented Interfaces:**
[com.aspose.email.IMailTransferAgent](../../com.aspose.email/imailtransferagent)
```
public final class SmtpClient extends EmailClient implements IMailTransferAgent
```

Позволяет приложениям отправлять сообщения, используя протокол Simple Mail Transfer Protocol (SMTP).
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [SmtpClient()](#SmtpClient--) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host)](#SmtpClient-java.lang.String-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, short securityOptions)](#SmtpClient-java.lang.String-short-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, int port)](#SmtpClient-java.lang.String-int-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, int port, int securityOptions)](#SmtpClient-java.lang.String-int-int-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, String username, String password)](#SmtpClient-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, String username, String password, int securityOptions)](#SmtpClient-java.lang.String-java.lang.String-java.lang.String-int-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, int port, String username, String password)](#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, int port, String username, String password, int securityOptions)](#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-int-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, String username, String authInfo, boolean useOAuth)](#SmtpClient-java.lang.String-java.lang.String-java.lang.String-boolean-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, String username, String authInfo, boolean useOAuth, int securityOptions)](#SmtpClient-java.lang.String-java.lang.String-java.lang.String-boolean-int-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth)](#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-boolean-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions)](#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-boolean-int-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, String username, ITokenProvider tokenProvider)](#SmtpClient-java.lang.String-java.lang.String-com.aspose.email.ITokenProvider-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, String username, ITokenProvider tokenProvider, int securityOptions)](#SmtpClient-java.lang.String-java.lang.String-com.aspose.email.ITokenProvider-int-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, int port, String username, ITokenProvider tokenProvider)](#SmtpClient-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
| [SmtpClient(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions)](#SmtpClient-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-int-) | Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient). |
## Методы

| Метод | Описание |
| --- | --- |
| [beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message)](#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback)](#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state)](#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(IConnection connection, String sender, String recipient, MailMessage message)](#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback)](#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state)](#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(String sender, MailAddressCollection recipients, MailMessage message)](#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback)](#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state)](#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(String sender, String recipient, MailMessage message)](#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback)](#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | Начинает пересылку электронной почты асинхронно. |
| [beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state)](#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает пересылку электронной почты асинхронно. |
| [beginNoop()](#beginNoop--) | Начинает выполнять команду 'No operation' |
| [beginNoop(IConnection connection)](#beginNoop-com.aspose.email.IConnection-) | Начинает выполнять команду 'No operation' |
| [beginNoop(IConnection connection, System.AsyncCallback callback)](#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает выполнять команду 'No operation' |
| [beginNoop(IConnection connection, System.AsyncCallback callback, Object state)](#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает выполнять команду 'No operation' |
| [beginNoop(System.AsyncCallback callback)](#beginNoop-com.aspose.ms.System.AsyncCallback-) | Начинает выполнять команду 'No operation' |
| [beginNoop(System.AsyncCallback callback, Object state)](#beginNoop-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает выполнять команду 'No operation' |
| [beginSend(IConnection connection, MailMessage message)](#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback)](#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, MailMessage[] messages)](#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage...-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, Iterable<MailMessage> messages)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, String from, String recipients, String subject, String body)](#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback)](#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(MailMessage message)](#beginSend-com.aspose.email.MailMessage-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(MailMessage message, System.AsyncCallback callback)](#beginSend-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(MailMessage message, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(MailMessage[] messages)](#beginSend-com.aspose.email.MailMessage...-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(Iterable<MailMessage> messages)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--) | Начинает отправку электронной почты асинхронно. |
| [beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback, Object state)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--) | Начинает отправку электронной почты асинхронно. |
| [beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(String from, String recipients, String subject, String body)](#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback)](#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает отправку электронной почты асинхронно. |
| [beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state)](#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает отправку электронной почты асинхронно. |
| [beginSendQueue()](#beginSendQueue--) | Начинает выполнять команду 'No operation' |
| [beginSendQueue(System.AsyncCallback callback)](#beginSendQueue-com.aspose.ms.System.AsyncCallback-) | Начинает выполнять команду 'No operation' |
| [beginSendQueue(System.AsyncCallback callback, Object state)](#beginSendQueue-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает выполнять команду 'No operation' |
| [beginValidateCredentials()](#beginValidateCredentials--) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(IConnection connection)](#beginValidateCredentials-com.aspose.email.IConnection-) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(IConnection connection, System.AsyncCallback callback)](#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state)](#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(System.AsyncCallback callback)](#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(System.AsyncCallback callback, Object state)](#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает выполнять проверку учетных данных |
| [bindIPEndPoint(BindIPEndPointHandler handler)](#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | Связывает сокет с локальной конечной точкой. |
| [cancelAsyncOperation(System.IAsyncResult asyncResult)](#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-) | Отменяет асинхронную операцию. |
| [close()](#close--) |  |
| [connectIPEndPoint(BindIPEndPointHandler handler)](#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | Связывает сокет с удалённой конечной точкой. |
| [createConnection()](#createConnection--) | Создаёт новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). |
| [createConnection(boolean createAsDefaultConnection)](#createConnection-boolean-) | Создаёт новое (по умолчанию или независимое) соединение для операций. |
| [dispose()](#dispose--) | Завершает все операции с сервером. |
| [endBeginSendQueue(System.IAsyncResult asyncResult)](#endBeginSendQueue-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения ожидающей асинхронной операции. |
| [endForward(System.IAsyncResult asyncResult)](#endForward-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endNoop(System.IAsyncResult asyncResult)](#endNoop-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения ожидающей асинхронной операции. |
| [endSend(System.IAsyncResult asyncResult)](#endSend-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endValidateCredentials(System.IAsyncResult asyncResult)](#endValidateCredentials-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения ожидающей асинхронной операции. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [forward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message)](#forward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-) | Пересылает указанное сообщение получателю |
| [forward(IConnection connection, String sender, MailAddressCollection recipients, InputStream messageStream)](#forward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-java.io.InputStream-) | Пересылает указанное сообщение получателю |
| [forward(IConnection connection, String sender, String recipient, MailMessage message)](#forward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-) | Пересылает указанное сообщение получателю |
| [forward(String sender, MailAddressCollection recipients, MailMessage message)](#forward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-) | Пересылает указанное сообщение получателю |
| [forward(String sender, MailAddressCollection recipients, InputStream messageStream)](#forward-java.lang.String-com.aspose.email.MailAddressCollection-java.io.InputStream-) | Пересылает указанное сообщение получателю |
| [forward(String sender, String recipient, MailMessage message)](#forward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-) | Пересылает указанное сообщение получателю |
| [getAccessToken()](#getAccessToken--) | Получает или задает токен доступа. |
| [getAllowedAuthentication()](#getAllowedAuthentication--) | Получает или задает перечисление разрешённых пользователем типов аутентификации |
| [getCapabilities()](#getCapabilities--) | Получает возможности. |
| [getClass()](#getClass--) |  |
| [getClientCertificates()](#getClientCertificates--) | Содержит коллекцию клиентских сертификатов |
| [getConnectionAsgmtMode()](#getConnectionAsgmtMode--) | Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. |
| [getConnectionCheckupPeriod()](#getConnectionCheckupPeriod--) | Период проверки соединения в миллисекундах. |
| [getConnectionState()](#getConnectionState--) | Получает текущее состояние соединения. |
| [getConnectionsQuantity()](#getConnectionsQuantity--) | Получает или задает количество соединений в режиме множественного соединения |
| [getCurrentConnection()](#getCurrentConnection--) | Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode |
| [getDefaultPort()](#getDefaultPort--) | Получает порт по умолчанию для клиента |
| [getDeliveryMethod()](#getDeliveryMethod--) | Получает или задает метод доставки. |
| [getEnableLogger()](#getEnableLogger--) | Получает или задает значение, позволяющее включать/выключать журналирование |
| [getGreetingTimeout()](#getGreetingTimeout--) | Получает или задает тайм‑аут приветствия, используемый при установлении соединения. |
| [getHelloMessage()](#getHelloMessage--) | Получает или задает строку HELO/EHLO. |
| [getHost()](#getHost--) | Получает или задает имя хоста. |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getPassword()](#getPassword--) | Получает или задает пароль. |
| [getPickupDirectoryLocation()](#getPickupDirectoryLocation--) | Получает или задает каталог, в котором приложения сохраняют сообщения электронной почты для обработки локальным SMTP‑сервером. |
| [getPort()](#getPort--) | Получает или задает порт. |
| [getProxy()](#getProxy--) | Получает или задает прокси для клиента |
| [getSecurityOptions()](#getSecurityOptions--) | Режим безопасности для почтового клиента |
| [getSmtpQueueLocation()](#getSmtpQueueLocation--) | Получает или задает каталог, в котором приложения сохраняют сообщения электронной почты для обработки при отправке в очереди SMTP. |
| [getSupportedAuthentication()](#getSupportedAuthentication--) | Получает перечисление поддерживаемых сервером типов аутентификации |
| [getSupportedEncryption()](#getSupportedEncryption--) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [getTimeout()](#getTimeout--) | Получает или задает тайм‑аут для почтовых операций |
| [getTokenProvider()](#getTokenProvider--) | Получает или задает TokenProvider, позволяющий получать токен доступа. |
| [getUseAuthentication()](#getUseAuthentication--) | Указывает, используется ли аутентификация. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | Получает или задает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами. |
| [getUseMultiConnection()](#getUseMultiConnection--) | Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. |
| [getUsePipelining()](#getUsePipelining--) | Получает или задает объект, указывающий, включен ли режим конвейеризации. |
| [getUseTnef()](#getUseTnef--) | Получает или задает логическое значение, определяющее, отправляются ли сообщения в формате TNEF. |
| [getUsername()](#getUsername--) | Получает или задает имя пользователя. |
| [hashCode()](#hashCode--) |  |
| [noop()](#noop--) | Команда 'No operation' |
| [noop(IConnection connection)](#noop-com.aspose.email.IConnection-) | Команда 'No operation' |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | Сбрасывает настройки журналирования к значениям по умолчанию. |
| [send(IConnection connection, MailMessage message)](#send-com.aspose.email.IConnection-com.aspose.email.MailMessage-) | Отправить указанное сообщение. |
| [send(IConnection connection, MailMessage[] messages)](#send-com.aspose.email.IConnection-com.aspose.email.MailMessage...-) | Отправить указанное сообщение. |
| [send(IConnection connection, MailMessageCollection messages)](#send-com.aspose.email.IConnection-com.aspose.email.MailMessageCollection-) | Отправить указанную коллекцию сообщений. |
| [send(IConnection connection, Iterable<MailMessage> messages)](#send-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--) | Отправить указанные сообщения. |
| [send(IConnection connection, String from, String recipients, String subject, String body)](#send-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Создаёт и отправляет указанное сообщение. |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | Отправить указанное сообщение. |
| [send(MailMessage[] messages)](#send-com.aspose.email.MailMessage...-) | Отправить указанное сообщение. |
| [send(MailMessageCollection messages)](#send-com.aspose.email.MailMessageCollection-) | Отправить указанную коллекцию сообщений. |
| [send(Iterable<MailMessage> messages)](#send-java.lang.Iterable-com.aspose.email.MailMessage--) | Отправить указанные сообщения. |
| [send(String from, String recipients, String subject, String body)](#send-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Создаёт и отправляет указанное сообщение. |
| [sendToQueue(Iterable<MailMessage> messages)](#sendToQueue-java.lang.Iterable-com.aspose.email.MailMessage--) | Добавить сообщения в очередь |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | Получает или задает токен доступа. |
| [setAllowedAuthentication(long value)](#setAllowedAuthentication-long-) | Получает или задает перечисление разрешённых пользователем типов аутентификации |
| [setConnectionAsgmtMode(int value)](#setConnectionAsgmtMode-int-) | Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. |
| [setConnectionCheckupPeriod(int value)](#setConnectionCheckupPeriod-int-) | Период проверки соединения в миллисекундах. |
| [setConnectionsQuantity(int value)](#setConnectionsQuantity-int-) | Получает или задает количество соединений в режиме множественного соединения |
| [setDeliveryMethod(int value)](#setDeliveryMethod-int-) | Получает или задает метод доставки. |
| [setEnableLogger(boolean value)](#setEnableLogger-boolean-) | Получает или задает значение, позволяющее включать/выключать журналирование |
| [setFailedSending(System.EventHandler<FailedMailMessageEventArgs> handler)](#setFailedSending-com.aspose.ms.System.EventHandler-com.aspose.email.FailedMailMessageEventArgs--) | Добавляет или удаляет подписчика для уведомлений о неудачных операциях отправки в очереди SMTP |
| [setGreetingTimeout(int value)](#setGreetingTimeout-int-) | Получает или задает тайм‑аут приветствия, используемый при установлении соединения. |
| [setHelloMessage(String value)](#setHelloMessage-java.lang.String-) | Получает или задает строку HELO/EHLO. |
| [setHost(String value)](#setHost-java.lang.String-) | Получает или задает имя хоста. |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setLogFileName(String value, boolean showDebugLog)](#setLogFileName-java.lang.String-boolean-) | Получает или задает имя файла журнала. |
| [setPassword(String value)](#setPassword-java.lang.String-) | Получает или задает пароль. |
| [setPickupDirectoryLocation(String value)](#setPickupDirectoryLocation-java.lang.String-) | Получает или задает каталог, в котором приложения сохраняют сообщения электронной почты для обработки локальным SMTP‑сервером. |
| [setPort(int value)](#setPort-int-) | Получает или задает порт. |
| [setProxy(Proxy value)](#setProxy-com.aspose.email.Proxy-) | Получает или задает прокси для клиента |
| [setSecurityOptions(int value)](#setSecurityOptions-int-) | Режим безопасности для почтового клиента |
| [setShowCredentialsInLog(boolean value)](#setShowCredentialsInLog-boolean-) | Устанавливает значение, указывающее, должны ли учётные данные отображаться в журнале. |
| [setSmtpQueueLocation(String value)](#setSmtpQueueLocation-java.lang.String-) | Получает или задает каталог, в котором приложения сохраняют сообщения электронной почты для обработки при отправке в очереди SMTP. |
| [setSocketsLayerVersion2(boolean value)](#setSocketsLayerVersion2-boolean-) | Устанавливает значение, указывающее, используется ли версия 2 протокола Sockets Layer. |
| [setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)](#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-) | Отключить проверку SSL‑сертификата для версии 2 протокола Sockets Layer |
| [setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)](#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-) | Установить SSL Socket Factory для версии 2 протокола Sockets Layer |
| [setSucceededSending(System.EventHandler<MailMessageEventArgs> handler)](#setSucceededSending-com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--) | Добавляет или удаляет подписчика для уведомлений об успешной отправке сообщений электронной почты. |
| [setSupportedEncryption(int value)](#setSupportedEncryption-int-) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [setSupportedEncryptionUnsafe(int value)](#setSupportedEncryptionUnsafe-int-) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает тайм‑аут для почтовых операций |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | Получает или задает TokenProvider, позволяющий получать токен доступа. |
| [setUseAuthentication(boolean value)](#setUseAuthentication-boolean-) | Указывает, используется ли аутентификация. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | Получает или задает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами. |
| [setUseMultiConnection(int value)](#setUseMultiConnection-int-) | Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. |
| [setUsePipelining(PipeliningStatus value)](#setUsePipelining-com.aspose.email.PipeliningStatus-) | Получает или задает объект, указывающий, включен ли режим конвейеризации. |
| [setUseTnef(boolean value)](#setUseTnef-boolean-) | Получает или задает логическое значение, определяющее, отправляются ли сообщения в формате TNEF. |
| [setUsername(String value)](#setUsername-java.lang.String-) | Получает или задает имя пользователя. |
| [toString()](#toString--) |  |
| [usePasswordQuotes(boolean value)](#usePasswordQuotes-boolean-) | Устанавливает значение, указывающее, следует ли использовать кавычки в синтаксисе пароля при входе с особыми символами. |
| [validateCredentials()](#validateCredentials--) | Выполняет проверку учётных данных |
| [validateCredentials(IConnection connection)](#validateCredentials-com.aspose.email.IConnection-) | Выполняет проверку учётных данных |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SmtpClient() {#SmtpClient--}
```
public SmtpClient()
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

### SmtpClient(String host) {#SmtpClient-java.lang.String-}
```
public SmtpClient(String host)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |

### SmtpClient(String host, short securityOptions) {#SmtpClient-java.lang.String-short-}
```
public SmtpClient(String host, short securityOptions)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| securityOptions | short | Режим безопасности для почтового клиента |

### SmtpClient(String host, int port) {#SmtpClient-java.lang.String-int-}
```
public SmtpClient(String host, int port)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| порт | int | Порт, используемый для SMTP. |

### SmtpClient(String host, int port, int securityOptions) {#SmtpClient-java.lang.String-int-int-}
```
public SmtpClient(String host, int port, int securityOptions)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| порт | int | Порт, используемый для SMTP. |
| securityOptions | int | Режим безопасности для почтового клиента |

### SmtpClient(String host, String username, String password) {#SmtpClient-java.lang.String-java.lang.String-java.lang.String-}
```
public SmtpClient(String host, String username, String password)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| username | java.lang.String | Имя пользователя. |
| пароль | java.lang.String | Пароль. |

### SmtpClient(String host, String username, String password, int securityOptions) {#SmtpClient-java.lang.String-java.lang.String-java.lang.String-int-}
```
public SmtpClient(String host, String username, String password, int securityOptions)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| username | java.lang.String | Имя пользователя. |
| пароль | java.lang.String | Пароль. |
| securityOptions | int | Режим безопасности для почтового клиента |

### SmtpClient(String host, int port, String username, String password) {#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-}
```
public SmtpClient(String host, int port, String username, String password)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| порт | int | Порт, используемый для SMTP. |
| username | java.lang.String | Имя пользователя. |
| пароль | java.lang.String | Пароль. |

### SmtpClient(String host, int port, String username, String password, int securityOptions) {#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-int-}
```
public SmtpClient(String host, int port, String username, String password, int securityOptions)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| порт | int | Порт, используемый для SMTP. |
| username | java.lang.String | Имя пользователя. |
| пароль | java.lang.String | Пароль. |
| securityOptions | int | Режим безопасности для почтового клиента |

### SmtpClient(String host, String username, String authInfo, boolean useOAuth) {#SmtpClient-java.lang.String-java.lang.String-java.lang.String-boolean-}
```
public SmtpClient(String host, String username, String authInfo, boolean useOAuth)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| username | java.lang.String | Имя пользователя. |
| authInfo | java.lang.String | Пароль пользователя или токен доступа XOAUTH2 |
| useOAuth | boolean | Определяет, используется ли механизм SASL XOAUTH2 для входа на сервер |

### SmtpClient(String host, String username, String authInfo, boolean useOAuth, int securityOptions) {#SmtpClient-java.lang.String-java.lang.String-java.lang.String-boolean-int-}
```
public SmtpClient(String host, String username, String authInfo, boolean useOAuth, int securityOptions)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| username | java.lang.String | Имя пользователя. |
| authInfo | java.lang.String | Пароль пользователя или токен доступа XOAUTH2 |
| useOAuth | boolean | Определяет, используется ли механизм SASL XOAUTH2 для входа на сервер |
| securityOptions | int | Режим безопасности для почтового клиента |

### SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth) {#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-boolean-}
```
public SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| порт | int | Порт, используемый для SMTP. |
| username | java.lang.String | Имя пользователя. |
| authInfo | java.lang.String | Пароль пользователя или токен доступа XOAUTH2 |
| useOAuth | boolean | Определяет, используется ли механизм SASL XOAUTH2 для входа на сервер |

### SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions) {#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-boolean-int-}
```
public SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| порт | int | Порт, используемый для SMTP. |
| username | java.lang.String | Имя пользователя. |
| authInfo | java.lang.String | Пароль пользователя или токен доступа XOAUTH2 |
| useOAuth | boolean | Определяет, используется ли механизм SASL XOAUTH2 для входа на сервер |
| securityOptions | int | Режим безопасности для почтового клиента |

### SmtpClient(String host, String username, ITokenProvider tokenProvider) {#SmtpClient-java.lang.String-java.lang.String-com.aspose.email.ITokenProvider-}
```
public SmtpClient(String host, String username, ITokenProvider tokenProvider)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| username | java.lang.String | Имя пользователя. |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider, позволяющий получать токен доступа. |

### SmtpClient(String host, String username, ITokenProvider tokenProvider, int securityOptions) {#SmtpClient-java.lang.String-java.lang.String-com.aspose.email.ITokenProvider-int-}
```
public SmtpClient(String host, String username, ITokenProvider tokenProvider, int securityOptions)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| username | java.lang.String | Имя пользователя. |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider, позволяющий получать токен доступа. |
| securityOptions | int | Режим безопасности для почтового клиента |

### SmtpClient(String host, int port, String username, ITokenProvider tokenProvider) {#SmtpClient-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-}
```
public SmtpClient(String host, int port, String username, ITokenProvider tokenProvider)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| порт | int | Порт, используемый для SMTP. |
| username | java.lang.String | Имя пользователя. |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider, позволяющий получать токен доступа. |

### SmtpClient(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions) {#SmtpClient-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-int-}
```
public SmtpClient(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions)
```


Инициализирует новый экземпляр класса [SmtpClient](../../com.aspose.email/smtpclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста, используемого для SMTP. |
| порт | int | Порт, используемый для SMTP. |
| username | java.lang.String | Имя пользователя. |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider, позволяющий получать токен доступа. |
| securityOptions | int | Режим безопасности для почтового клиента |

### beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message) {#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback) {#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state) {#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(IConnection connection, String sender, String recipient, MailMessage message) {#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, String recipient, MailMessage message)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipient | java.lang.String | Получатель пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback) {#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipient | java.lang.String | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state) {#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipient | java.lang.String | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(String sender, MailAddressCollection recipients, MailMessage message) {#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginForward(String sender, MailAddressCollection recipients, MailMessage message)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback) {#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state) {#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(String sender, String recipient, MailMessage message) {#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginForward(String sender, String recipient, MailMessage message)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipient | java.lang.String | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback) {#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipient | java.lang.String | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state) {#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state)
```


Начинает пересылку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipient | java.lang.String | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop() {#beginNoop--}
```
public final System.IAsyncResult beginNoop()
```


Начинает выполнять команду 'No operation'

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(IConnection connection) {#beginNoop-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginNoop(IConnection connection)
```


Начинает выполнять команду 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(IConnection connection, System.AsyncCallback callback) {#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginNoop(IConnection connection, System.AsyncCallback callback)
```


Начинает выполнять команду 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(IConnection connection, System.AsyncCallback callback, Object state) {#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginNoop(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает выполнять команду 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(System.AsyncCallback callback) {#beginNoop-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginNoop(System.AsyncCallback callback)
```


Начинает выполнять команду 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(System.AsyncCallback callback, Object state) {#beginNoop-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginNoop(System.AsyncCallback callback, Object state)
```


Начинает выполнять команду 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, MailMessage message) {#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginSend(IConnection connection, MailMessage message)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Представляет сообщение электронной почты |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback) {#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Представляет сообщение электронной почты |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback, Object state)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Представляет сообщение электронной почты |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, MailMessage[] messages) {#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage...-}
```
public final System.IAsyncResult beginSend(IConnection connection, MailMessage[] messages)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, Iterable<MailMessage> messages) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback, Object state)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | Ссылается на метод, который будет вызван, когда сообщение будет отправлено. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | Ссылается на метод, который будет вызван, когда сообщение будет отправлено. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | Ссылается на метод, который будет вызван, когда сообщение будет отправлено. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, String from, String recipients, String subject, String body) {#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public final System.IAsyncResult beginSend(IConnection connection, String from, String recipients, String subject, String body)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| from | java.lang.String | Строка, содержащая адрес отправителя сообщения. |
| recipients | java.lang.String | Строка, содержащая адрес получателей. |
| тема | java.lang.String | Тема сообщения. |
| тело | java.lang.String | Тело сообщения. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback) {#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| from | java.lang.String | Строка, содержащая адрес отправителя сообщения. |
| recipients | java.lang.String | Строка, содержащая адрес получателей. |
| тема | java.lang.String | Тема сообщения. |
| тело | java.lang.String | Тело сообщения. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| from | java.lang.String | Строка, содержащая адрес отправителя сообщения. |
| recipients | java.lang.String | Строка, содержащая адрес получателей. |
| тема | java.lang.String | Тема сообщения. |
| тело | java.lang.String | Тело сообщения. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(MailMessage message) {#beginSend-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginSend(MailMessage message)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Представляет сообщение электронной почты |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(MailMessage message, System.AsyncCallback callback) {#beginSend-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(MailMessage message, System.AsyncCallback callback)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Представляет сообщение электронной почты |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(MailMessage message, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(MailMessage message, System.AsyncCallback callback, Object state)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Представляет сообщение электронной почты |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(MailMessage[] messages) {#beginSend-com.aspose.email.MailMessage...-}
```
public final System.IAsyncResult beginSend(MailMessage[] messages)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(Iterable<MailMessage> messages) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback, Object state) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback, Object state)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | Ссылается на метод, который будет вызван, когда сообщение будет отправлено. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | Ссылается на метод, который будет вызван, когда сообщение будет отправлено. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Массив MailMessage, представляющий сообщения электронной почты для отправки. |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | Ссылается на метод, который будет вызван, когда сообщение будет отправлено. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(String from, String recipients, String subject, String body) {#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public final System.IAsyncResult beginSend(String from, String recipients, String subject, String body)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | java.lang.String | Строка, содержащая адрес отправителя сообщения. |
| recipients | java.lang.String | Строка, содержащая адрес получателей. |
| тема | java.lang.String | Тема сообщения. |
| тело | java.lang.String | Тело сообщения. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback) {#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | java.lang.String | Строка, содержащая адрес отправителя сообщения. |
| recipients | java.lang.String | Строка, содержащая адрес получателей. |
| тема | java.lang.String | Тема сообщения. |
| тело | java.lang.String | Тело сообщения. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state) {#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state)
```


Начинает отправку электронной почты асинхронно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | java.lang.String | Строка, содержащая адрес отправителя сообщения. |
| recipients | java.lang.String | Строка, содержащая адрес получателей. |
| тема | java.lang.String | Тема сообщения. |
| тело | java.lang.String | Тело сообщения. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSendQueue() {#beginSendQueue--}
```
public final System.IAsyncResult beginSendQueue()
```


Начинает выполнять команду 'No operation'

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSendQueue(System.AsyncCallback callback) {#beginSendQueue-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSendQueue(System.AsyncCallback callback)
```


Начинает выполнять команду 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSendQueue(System.AsyncCallback callback, Object state) {#beginSendQueue-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSendQueue(System.AsyncCallback callback, Object state)
```


Начинает выполнять команду 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials() {#beginValidateCredentials--}
```
public final System.IAsyncResult beginValidateCredentials()
```


Начинает выполнять проверку учетных данных

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(IConnection connection) {#beginValidateCredentials-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(IConnection connection, System.AsyncCallback callback) {#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection, System.AsyncCallback callback)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state) {#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(System.AsyncCallback callback) {#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginValidateCredentials(System.AsyncCallback callback)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(System.AsyncCallback callback, Object state) {#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginValidateCredentials(System.AsyncCallback callback, Object state)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### bindIPEndPoint(BindIPEndPointHandler handler) {#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void bindIPEndPoint(BindIPEndPointHandler handler)
```


Связывает сокет с локальной конечной точкой.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### cancelAsyncOperation(System.IAsyncResult asyncResult) {#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-}
```
public final void cancelAsyncOperation(System.IAsyncResult asyncResult)
```


Отменяет асинхронную операцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Определяет асинхронную операцию для отмены. |

### close() {#close--}
```
public void close()
```




### connectIPEndPoint(BindIPEndPointHandler handler) {#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void connectIPEndPoint(BindIPEndPointHandler handler)
```


Связывает сокет с удалённой конечной точкой.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### createConnection() {#createConnection--}
```
public IConnection createConnection()
```


Создаёт новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). Вызов этого метода аналогичен вызову CreateConnection(createAsDefaultConnection = false). Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### createConnection(boolean createAsDefaultConnection) {#createConnection-boolean-}
```
public IConnection createConnection(boolean createAsDefaultConnection)
```


Создаёт новое (по умолчанию или независимое) соединение для операций. Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| createAsDefaultConnection | boolean | Указывает, должно ли соединение быть создано как соединение по умолчанию для текущего потока. |

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### dispose() {#dispose--}
```
public void dispose()
```


Завершает все операции с сервером.

### endBeginSendQueue(System.IAsyncResult asyncResult) {#endBeginSendQueue-com.aspose.ms.System.IAsyncResult-}
```
public final void endBeginSendQueue(System.IAsyncResult asyncResult)
```


Ожидает завершения ожидающей асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endForward(System.IAsyncResult asyncResult) {#endForward-com.aspose.ms.System.IAsyncResult-}
```
public final void endForward(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endNoop(System.IAsyncResult asyncResult) {#endNoop-com.aspose.ms.System.IAsyncResult-}
```
public final void endNoop(System.IAsyncResult asyncResult)
```


Ожидает завершения ожидающей асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endSend(System.IAsyncResult asyncResult) {#endSend-com.aspose.ms.System.IAsyncResult-}
```
public final void endSend(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endValidateCredentials(System.IAsyncResult asyncResult) {#endValidateCredentials-com.aspose.ms.System.IAsyncResult-}
```
public final boolean endValidateCredentials(System.IAsyncResult asyncResult)
```


Ожидает завершения ожидающей асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
boolean - True, если аутентификация прошла успешно, иначе false.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### forward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message) {#forward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-}
```
public final void forward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message)
```


Пересылает указанное сообщение получателю

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |

### forward(IConnection connection, String sender, MailAddressCollection recipients, InputStream messageStream) {#forward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-java.io.InputStream-}
```
public final void forward(IConnection connection, String sender, MailAddressCollection recipients, InputStream messageStream)
```


Пересылает указанное сообщение получателю

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| messageStream | java.io.InputStream | Поток, представляющий сообщение в формате eml. |

### forward(IConnection connection, String sender, String recipient, MailMessage message) {#forward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-}
```
public final void forward(IConnection connection, String sender, String recipient, MailMessage message)
```


Пересылает указанное сообщение получателю

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipient | java.lang.String | Получатель пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |

### forward(String sender, MailAddressCollection recipients, MailMessage message) {#forward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-}
```
public final void forward(String sender, MailAddressCollection recipients, MailMessage message)
```


Пересылает указанное сообщение получателю

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |

### forward(String sender, MailAddressCollection recipients, InputStream messageStream) {#forward-java.lang.String-com.aspose.email.MailAddressCollection-java.io.InputStream-}
```
public final void forward(String sender, MailAddressCollection recipients, InputStream messageStream)
```


Пересылает указанное сообщение получателю

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Получатели пересылаемого сообщения. |
| messageStream | java.io.InputStream | Поток, представляющий сообщение в формате eml. |

### forward(String sender, String recipient, MailMessage message) {#forward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-}
```
public final void forward(String sender, String recipient, MailMessage message)
```


Пересылает указанное сообщение получателю

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | java.lang.String | Отправитель пересылаемого сообщения. |
| recipient | java.lang.String | Получатель пересылаемого сообщения. |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для пересылки. |

### getAccessToken() {#getAccessToken--}
```
public String getAccessToken()
```


Получает или задает токен доступа.

Значение: Строка, представляющая токен доступа.

**Returns:**
java.lang.String
### getAllowedAuthentication() {#getAllowedAuthentication--}
```
public final long getAllowedAuthentication()
```


Получает или задает перечисление разрешённых пользователем типов аутентификации

**Returns:**
long
### getCapabilities() {#getCapabilities--}
```
public String[] getCapabilities()
```


Получает возможности.

**Returns:**
java.lang.String[]
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClientCertificates() {#getClientCertificates--}
```
public System.Security.Cryptography.X509Certificates.X509CertificateCollection getClientCertificates()
```


Содержит коллекцию клиентских сертификатов

**Returns:**
com.aspose.ms.System.Security.Cryptography.X509Certificates.X509CertificateCollection
### getConnectionAsgmtMode() {#getConnectionAsgmtMode--}
```
public int getConnectionAsgmtMode()
```


Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. - Соединение по умолчанию — это соединение, являющееся соединением по умолчанию для некоторого потока. Если соединение по умолчанию существует и ConnectionAsgmtMode позволяет, все методы почтового клиента, выполняемые в этом потоке, будут неявно использовать это соединение. На один поток может существовать только одно соединение по умолчанию. Оно может быть создано вручную или автоматически. Это зависит от свойства EmailClient.ConnectionAsgmtMode. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection(createAsDefaultConnection = true). Если соединение по умолчанию не используется (зависит от режима распределения соединений), вместо него неявно используется основное соединение. - Независимые соединения — это соединения, не связанные с потоками. Они могут быть созданы вручную и должны использоваться явно в качестве параметра метода. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection() или EmailClient.CreateConnection(createAsDefaultConnection = false). Существуют следующие типы распределения соединений: - ConnectionAsgmtType.UseMainOrDefault Этот режим используется по умолчанию в почтовых клиентах. Почтовый клиент использует основное соединение для всех операций из нескольких потоков, если соединение по умолчанию не было создано или соединение не было передано явно в качестве параметра метода. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь может создавать соединения по умолчанию для потоков с помощью метода CreateConnection. Если соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Если соединение по умолчанию для потока не создано, основное соединение используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию (если он его использует) в конце кода, который выполняется в потоке. - ConnectionAsgmtType.UseMain Почтовый клиент использует основное соединение для всех операций из нескольких потоков. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь не может создавать соединения по умолчанию. Пользователь может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. - ConnectionAsgmtType.UseDefault Почтовый клиент неявно использует только соединения по умолчанию для всех операций из нескольких потоков. Основное соединение в этом режиме не используется. Если соединение по умолчанию не было создано для некоторого потока (при первом вызове метода почтового клиента), почтовый клиент создаёт соединение по умолчанию неявно для потока перед выполнением первой операции. Пользователь не может создавать соединения по умолчанию для потоков с помощью метода CreateConnection, так как они создаются автоматически. Когда соединение по умолчанию для потока создаётся, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию в конце кода, который выполняется в потоке.

**Returns:**
int
### getConnectionCheckupPeriod() {#getConnectionCheckupPeriod--}
```
public int getConnectionCheckupPeriod()
```


Период проверки соединения в миллисекундах. Значение по умолчанию — 5 мин.

**Returns:**
int
### getConnectionState() {#getConnectionState--}
```
public final int getConnectionState()
```


Получает текущее состояние соединения.

**Returns:**
int
### getConnectionsQuantity() {#getConnectionsQuantity--}
```
public int getConnectionsQuantity()
```


Получает или задает количество соединений в режиме множественного соединения

**Returns:**
int
### getCurrentConnection() {#getCurrentConnection--}
```
public IConnection getCurrentConnection()
```


Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode

**Returns:**
[IConnection](../../com.aspose.email/iconnection)
### getDefaultPort() {#getDefaultPort--}
```
public int getDefaultPort()
```


Получает порт по умолчанию для клиента

**Returns:**
int
### getDeliveryMethod() {#getDeliveryMethod--}
```
public final int getDeliveryMethod()
```


Получает или задает метод доставки.

Значение: SmtpDeliveryMethod, указывающий, как доставляются сообщения.

**Returns:**
int
### getEnableLogger() {#getEnableLogger--}
```
public final boolean getEnableLogger()
```


Получает или задает значение, позволяющее включать/выключать журналирование

**Returns:**
boolean
### getGreetingTimeout() {#getGreetingTimeout--}
```
public final int getGreetingTimeout()
```


Получает или задает тайм‑аут приветствия, используемый при установке соединения. Обратите внимание, тайм‑аут приветствия не может быть бесконечным. Почтовые клиенты могут выполнять достаточно длительные операции. Чтобы ограничить время операций, пользователи должны использовать свойство EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)). Значения этого свойства должны иметь длительные интервалы, чтобы не препятствовать длительным операциям. Однако в некоторых случаях, если EmailClient будет использовать только свойство Timeout, установка соединения может занять много времени. Например, почтовый клиент может использовать автоматический режим установления соединения. В этом режиме клиент последовательно перебирает все возможные параметры соединения, пока соединение не будет установлено. Серверы SMTP, IMAP и POP3 при корректном установлении соединения отправляют клиенту строку приветствия. Серверы могут использовать неявную или явную (START TLS) инициацию SSL/TLS соединения. Если режим соединения не совпадает (например, сервер ожидает неявное SSL‑соединение, а клиент пытается установить незащищённое или явное SSL‑соединение), сервер не отправит строку приветствия. В этом случае пользователь будет ждать долго, пока тайм‑аут не достигнет строки приветствия, и клиент перейдёт к следующему варианту соединения. Чтобы избежать этой проблемы, было введено свойство GreetingTimeout. Это свойство позволяет задать тайм‑аут для строки приветствия и сократить время автоматического установления соединения.

Значение: тайм‑аут приветствия в миллисекундах

**Returns:**
int
### getHelloMessage() {#getHelloMessage--}
```
public final String getHelloMessage()
```


Получает или задает строку HELO/EHLO.

**Returns:**
java.lang.String
### getHost() {#getHost--}
```
public String getHost()
```


Получает или задает имя хоста.

Значение: имя хоста.

**Returns:**
java.lang.String
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


Получает или задает имя файла журнала.

**Returns:**
java.lang.String
### getPassword() {#getPassword--}
```
public String getPassword()
```


Получает или задает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент.

Значение: строка, представляющая пароль.

**Returns:**
java.lang.String
### getPickupDirectoryLocation() {#getPickupDirectoryLocation--}
```
public final String getPickupDirectoryLocation()
```


Получает или задает каталог, в котором приложения сохраняют почтовые сообщения для обработки локальным SMTP‑сервером. Обратите внимание: допускается только абсолютный путь.

Значение: Строка, представляющая каталог для сбора.

**Returns:**
java.lang.String
### getPort() {#getPort--}
```
public int getPort()
```


Получает или задает порт.

Значение: номер порта.

**Returns:**
int
### getProxy() {#getProxy--}
```
public Proxy getProxy()
```


Получает или задает прокси для клиента

**Returns:**
[Proxy](../../com.aspose.email/proxy)
### getSecurityOptions() {#getSecurityOptions--}
```
public int getSecurityOptions()
```


Режим безопасности для почтового клиента

**Returns:**
int
### getSmtpQueueLocation() {#getSmtpQueueLocation--}
```
public final String getSmtpQueueLocation()
```


Получает или задает каталог, в котором приложения сохраняют почтовые сообщения для обработки при отправке в очереди SMTP. Обратите внимание: допускается только абсолютный путь.

Значение: Строка, представляющая каталог для сбора.

**Returns:**
java.lang.String
### getSupportedAuthentication() {#getSupportedAuthentication--}
```
public final long getSupportedAuthentication()
```


Получает перечисление поддерживаемых сервером типов аутентификации

**Returns:**
long
### getSupportedEncryption() {#getSupportedEncryption--}
```
public int getSupportedEncryption()
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .NET Framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ ФРЕЙМВОРКА, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) для получения более подробной информации. Используйте метод \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int), если хотите задать протоколы шифрования без каких‑либо проверок совместимости. Значение по умолчанию: Tls | Tls11 | Tls12 | Tls13 (если ваша текущая версия .NET Framework поддерживает эти версии TLS).

**Returns:**
int
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


Получает или задает тайм‑аут для почтовых операций

Значение: тайм‑аут в миллисекундах

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public final ITokenProvider getTokenProvider()
```


Получает или задает TokenProvider, позволяющий получать токен доступа.

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### getUseAuthentication() {#getUseAuthentication--}
```
public boolean getUseAuthentication()
```


Указывает, используется ли аутентификация.

**Returns:**
boolean
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Returns:**
boolean
### getUseDefaultCredentials() {#getUseDefaultCredentials--}
```
public boolean getUseDefaultCredentials()
```


Получает или задает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами.

**Returns:**
boolean
### getUseMultiConnection() {#getUseMultiConnection--}
```
public int getUseMultiConnection()
```


Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности.

**Returns:**
int
### getUsePipelining() {#getUsePipelining--}
```
public PipeliningStatus getUsePipelining()
```


Получает или задает объект, указывающий, включен ли режим конвейеризации.

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus)
### getUseTnef() {#getUseTnef--}
```
public final boolean getUseTnef()
```


Получает или задает логическое значение, которое контролирует, отправляются ли сообщения в формате TNEF. Обратите внимание, что теперь сообщение отправляется в формате TNEF, если при загрузке сообщение содержит tnef.

**Returns:**
boolean
### getUsername() {#getUsername--}
```
public String getUsername()
```


Получает или задает имя пользователя.

Значение: строка имени пользователя.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### noop() {#noop--}
```
public void noop()
```


Команда 'No operation'

### noop(IConnection connection) {#noop-com.aspose.email.IConnection-}
```
public void noop(IConnection connection)
```


Команда 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### resetLogSettings() {#resetLogSettings--}
```
public final void resetLogSettings()
```


Сбрасывает настройки журналирования к значениям по умолчанию.

### send(IConnection connection, MailMessage message) {#send-com.aspose.email.IConnection-com.aspose.email.MailMessage-}
```
public final void send(IConnection connection, MailMessage message)
```


Отправить указанное сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage, представляющий электронное сообщение. |

### send(IConnection connection, MailMessage[] messages) {#send-com.aspose.email.IConnection-com.aspose.email.MailMessage...-}
```
public final void send(IConnection connection, MailMessage[] messages)
```


Отправить указанное сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

### send(IConnection connection, MailMessageCollection messages) {#send-com.aspose.email.IConnection-com.aspose.email.MailMessageCollection-}
```
public final void send(IConnection connection, MailMessageCollection messages)
```


Отправить указанную коллекцию сообщений.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | [MailMessageCollection](../../com.aspose.email/mailmessagecollection) | Коллекция сообщений. |

### send(IConnection connection, Iterable<MailMessage> messages) {#send-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final void send(IConnection connection, Iterable<MailMessage> messages)
```


Отправить указанные сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | IEnumerator, поддерживающий итерацию по сообщениям. |

### send(IConnection connection, String from, String recipients, String subject, String body) {#send-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public final void send(IConnection connection, String from, String recipients, String subject, String body)
```


Создаёт и отправляет указанное сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| from | java.lang.String | Строка, содержащая адрес отправителя сообщения. |
| recipients | java.lang.String | Строка, содержащая адрес получателей. |
| тема | java.lang.String | Тема сообщения. |
| тело | java.lang.String | Тело сообщения. |

### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public final void send(MailMessage message)
```


Отправить указанное сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage, представляющий электронное сообщение. |

### send(MailMessage[] messages) {#send-com.aspose.email.MailMessage...-}
```
public final void send(MailMessage[] messages)
```


Отправить указанное сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | Массив MailMessage, представляющий сообщения электронной почты для отправки. |

### send(MailMessageCollection messages) {#send-com.aspose.email.MailMessageCollection-}
```
public final void send(MailMessageCollection messages)
```


Отправить указанную коллекцию сообщений.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | [MailMessageCollection](../../com.aspose.email/mailmessagecollection) | Коллекция сообщений. |

### send(Iterable<MailMessage> messages) {#send-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final void send(Iterable<MailMessage> messages)
```


Отправить указанные сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | IEnumerator, поддерживающий итерацию по сообщениям. |

### send(String from, String recipients, String subject, String body) {#send-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public final void send(String from, String recipients, String subject, String body)
```


Создаёт и отправляет указанное сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | java.lang.String | Строка, содержащая адрес отправителя сообщения. |
| recipients | java.lang.String | Строка, содержащая адрес получателей. |
| тема | java.lang.String | Тема сообщения. |
| тело | java.lang.String | Тело сообщения. |

### sendToQueue(Iterable<MailMessage> messages) {#sendToQueue-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final void sendToQueue(Iterable<MailMessage> messages)
```


Добавить сообщения в очередь

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | MailMessages для отправки |

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public void setAccessToken(String value)
```


Получает или задает токен доступа.

Значение: Строка, представляющая токен доступа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setAllowedAuthentication(long value) {#setAllowedAuthentication-long-}
```
public final void setAllowedAuthentication(long value)
```


Получает или задает перечисление разрешённых пользователем типов аутентификации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | long |  |

### setConnectionAsgmtMode(int value) {#setConnectionAsgmtMode-int-}
```
public void setConnectionAsgmtMode(int value)
```


Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. - Соединение по умолчанию — это соединение, являющееся соединением по умолчанию для некоторого потока. Если соединение по умолчанию существует и ConnectionAsgmtMode позволяет, все методы почтового клиента, выполняемые в этом потоке, будут неявно использовать это соединение. На один поток может существовать только одно соединение по умолчанию. Оно может быть создано вручную или автоматически. Это зависит от свойства EmailClient.ConnectionAsgmtMode. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection(createAsDefaultConnection = true). Если соединение по умолчанию не используется (зависит от режима распределения соединений), вместо него неявно используется основное соединение. - Независимые соединения — это соединения, не связанные с потоками. Они могут быть созданы вручную и должны использоваться явно в качестве параметра метода. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection() или EmailClient.CreateConnection(createAsDefaultConnection = false). Существуют следующие типы распределения соединений: - ConnectionAsgmtType.UseMainOrDefault Этот режим используется по умолчанию в почтовых клиентах. Почтовый клиент использует основное соединение для всех операций из нескольких потоков, если соединение по умолчанию не было создано или соединение не было передано явно в качестве параметра метода. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь может создавать соединения по умолчанию для потоков с помощью метода CreateConnection. Если соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Если соединение по умолчанию для потока не создано, основное соединение используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию (если он его использует) в конце кода, который выполняется в потоке. - ConnectionAsgmtType.UseMain Почтовый клиент использует основное соединение для всех операций из нескольких потоков. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь не может создавать соединения по умолчанию. Пользователь может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. - ConnectionAsgmtType.UseDefault Почтовый клиент неявно использует только соединения по умолчанию для всех операций из нескольких потоков. Основное соединение в этом режиме не используется. Если соединение по умолчанию не было создано для некоторого потока (при первом вызове метода почтового клиента), почтовый клиент создаёт соединение по умолчанию неявно для потока перед выполнением первой операции. Пользователь не может создавать соединения по умолчанию для потоков с помощью метода CreateConnection, так как они создаются автоматически. Когда соединение по умолчанию для потока создаётся, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию в конце кода, который выполняется в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setConnectionCheckupPeriod(int value) {#setConnectionCheckupPeriod-int-}
```
public void setConnectionCheckupPeriod(int value)
```


Период проверки соединения в миллисекундах. Значение по умолчанию — 5 мин.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setConnectionsQuantity(int value) {#setConnectionsQuantity-int-}
```
public void setConnectionsQuantity(int value)
```


Получает или задает количество соединений в режиме множественного соединения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setDeliveryMethod(int value) {#setDeliveryMethod-int-}
```
public final void setDeliveryMethod(int value)
```


Получает или задает метод доставки.

Значение: SmtpDeliveryMethod, указывающий, как доставляются сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setEnableLogger(boolean value) {#setEnableLogger-boolean-}
```
public final void setEnableLogger(boolean value)
```


Получает или задает значение, позволяющее включать/выключать журналирование

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setFailedSending(System.EventHandler<FailedMailMessageEventArgs> handler) {#setFailedSending-com.aspose.ms.System.EventHandler-com.aspose.email.FailedMailMessageEventArgs--}
```
public void setFailedSending(System.EventHandler<FailedMailMessageEventArgs> handler)
```


Добавляет или удаляет подписчика для уведомлений о неудачных операциях отправки в очереди SMTP

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| handler | com.aspose.ms.System.EventHandler<com.aspose.email.FailedMailMessageEventArgs> |  |

### setGreetingTimeout(int value) {#setGreetingTimeout-int-}
```
public final void setGreetingTimeout(int value)
```


Получает или задает тайм‑аут приветствия, используемый при установке соединения. Обратите внимание, тайм‑аут приветствия не может быть бесконечным. Почтовые клиенты могут выполнять достаточно длительные операции. Чтобы ограничить время операций, пользователи должны использовать свойство EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)). Значения этого свойства должны иметь длительные интервалы, чтобы не препятствовать длительным операциям. Однако в некоторых случаях, если EmailClient будет использовать только свойство Timeout, установка соединения может занять много времени. Например, почтовый клиент может использовать автоматический режим установления соединения. В этом режиме клиент последовательно перебирает все возможные параметры соединения, пока соединение не будет установлено. Серверы SMTP, IMAP и POP3 при корректном установлении соединения отправляют клиенту строку приветствия. Серверы могут использовать неявную или явную (START TLS) инициацию SSL/TLS соединения. Если режим соединения не совпадает (например, сервер ожидает неявное SSL‑соединение, а клиент пытается установить незащищённое или явное SSL‑соединение), сервер не отправит строку приветствия. В этом случае пользователь будет ждать долго, пока тайм‑аут не достигнет строки приветствия, и клиент перейдёт к следующему варианту соединения. Чтобы избежать этой проблемы, было введено свойство GreetingTimeout. Это свойство позволяет задать тайм‑аут для строки приветствия и сократить время автоматического установления соединения.

Значение: тайм‑аут приветствия в миллисекундах

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setHelloMessage(String value) {#setHelloMessage-java.lang.String-}
```
public final void setHelloMessage(String value)
```


Получает или задает строку HELO/EHLO.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setHost(String value) {#setHost-java.lang.String-}
```
public void setHost(String value)
```


Получает или задает имя хоста.

Значение: имя хоста.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала |

### setLogFileName(String value, boolean showDebugLog) {#setLogFileName-java.lang.String-boolean-}
```
public final void setLogFileName(String value, boolean showDebugLog)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала |
| showDebugLog | boolean | Указывает, следует ли показывать журнал отладки |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```


Получает или задает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент.

Значение: строка, представляющая пароль.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPickupDirectoryLocation(String value) {#setPickupDirectoryLocation-java.lang.String-}
```
public final void setPickupDirectoryLocation(String value)
```


Получает или задает каталог, в котором приложения сохраняют почтовые сообщения для обработки локальным SMTP‑сервером. Обратите внимание: допускается только абсолютный путь.

Значение: Строка, представляющая каталог для сбора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPort(int value) {#setPort-int-}
```
public void setPort(int value)
```


Получает или задает порт.

Значение: номер порта.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setProxy(Proxy value) {#setProxy-com.aspose.email.Proxy-}
```
public void setProxy(Proxy value)
```


Получает или задает прокси для клиента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Proxy](../../com.aspose.email/proxy) |  |

### setSecurityOptions(int value) {#setSecurityOptions-int-}
```
public void setSecurityOptions(int value)
```


Режим безопасности для почтового клиента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setShowCredentialsInLog(boolean value) {#setShowCredentialsInLog-boolean-}
```
public static void setShowCredentialsInLog(boolean value)
```


Задаёт значение, указывающее, должны ли учётные данные отображаться в журнале. По умолчанию — False.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | True, если учётные данные должны отображаться в журнале. |

### setSmtpQueueLocation(String value) {#setSmtpQueueLocation-java.lang.String-}
```
public final void setSmtpQueueLocation(String value)
```


Получает или задает каталог, в котором приложения сохраняют почтовые сообщения для обработки при отправке в очереди SMTP. Обратите внимание: допускается только абсолютный путь.

Значение: Строка, представляющая каталог для сбора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setSocketsLayerVersion2(boolean value) {#setSocketsLayerVersion2-boolean-}
```
public static void setSocketsLayerVersion2(boolean value)
```


Задаёт значение, указывающее, используется ли версия 2 протокола Sockets Layer. По умолчанию используется версия 2 Sockets Layer.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Ложно, если следует использовать Sockets Layer версии 1. |

### setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value) {#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-}
```
public static void setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)
```


Отключить проверку SSL‑сертификата для версии 2 протокола Sockets Layer

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value) {#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-}
```
public static void setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)
```


Установить SSL Socket Factory для версии 2 протокола Sockets Layer

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | javax.net.ssl.SSLSocketFactory |  |

### setSucceededSending(System.EventHandler<MailMessageEventArgs> handler) {#setSucceededSending-com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--}
```
public void setSucceededSending(System.EventHandler<MailMessageEventArgs> handler)
```


Добавляет или удаляет подписчика на уведомления об успешной отправке почтовых сообщений. Обратите внимание, что уведомления будут вызываться из других потоков, поэтому вам следует реализовать потокобезопасный обработчик событий. Также обратите внимание, что это событие общепринято для экземпляра почтового клиента; если клиент работает в режиме многоподключения, сообщения со всех подключений будут обрабатываться через это событие. Поэтому клиенту необходимо в своем коде анализировать сообщения из событий, чтобы понять, какому сообщению соответствует какая операция.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| handler | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> |  |

### setSupportedEncryption(int value) {#setSupportedEncryption-int-}
```
public void setSupportedEncryption(int value)
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .NET Framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ ФРЕЙМВОРКА, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) для получения более подробной информации. Используйте метод \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int), если хотите задать протоколы шифрования без каких‑либо проверок совместимости. Значение по умолчанию: Tls | Tls11 | Tls12 | Tls13 (если ваша текущая версия .NET Framework поддерживает эти версии TLS).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSupportedEncryptionUnsafe(int value) {#setSupportedEncryptionUnsafe-int-}
```
public final void setSupportedEncryptionUnsafe(int value)
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. Этот метод небезопасен и устанавливает протоколы шифрования без каких-либо проверок совместимости. Используйте свойство SupportedEncryption (\#getSupportedEncryption.getSupportedEncryption/\#setSupportedEncryption(int).setSupportedEncryption(int)) для безопасного задания только тех протоколов, которые точно поддерживаются фреймворком. Обратите внимание, что если ваш текущий фреймворк не поддерживает этот уровень безопасности, при попытке установить соединение с сервером будет выброшено исключение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


Получает или задает тайм‑аут для почтовых операций

Значение: тайм‑аут в миллисекундах

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public final void setTokenProvider(ITokenProvider value)
```


Получает или задает TokenProvider, позволяющий получать токен доступа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

### setUseAuthentication(boolean value) {#setUseAuthentication-boolean-}
```
public void setUseAuthentication(boolean value)
```


Указывает, используется ли аутентификация.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseDefaultCredentials(boolean value) {#setUseDefaultCredentials-boolean-}
```
public void setUseDefaultCredentials(boolean value)
```


Получает или задает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseMultiConnection(int value) {#setUseMultiConnection-int-}
```
public void setUseMultiConnection(int value)
```


Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setUsePipelining(PipeliningStatus value) {#setUsePipelining-com.aspose.email.PipeliningStatus-}
```
public void setUsePipelining(PipeliningStatus value)
```


Получает или задает объект, указывающий, включен ли режим конвейеризации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) |  |

### setUseTnef(boolean value) {#setUseTnef-boolean-}
```
public final void setUseTnef(boolean value)
```


Получает или задает логическое значение, которое контролирует, отправляются ли сообщения в формате TNEF. Обратите внимание, что теперь сообщение отправляется в формате TNEF, если при загрузке сообщение содержит tnef.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUsername(String value) {#setUsername-java.lang.String-}
```
public void setUsername(String value)
```


Получает или задает имя пользователя.

Значение: строка имени пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### usePasswordQuotes(boolean value) {#usePasswordQuotes-boolean-}
```
public static void usePasswordQuotes(boolean value)
```


Устанавливает значение, указывающее, следует ли использовать кавычки в синтаксисе пароля при входе с особыми символами. По умолчанию — True.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Ложно, если кавычки не должны использоваться в синтаксисе пароля при входе. |

### validateCredentials() {#validateCredentials--}
```
public boolean validateCredentials()
```


Выполняет проверку учётных данных

**Returns:**
boolean - True, если аутентификация прошла успешно, иначе false.
### validateCredentials(IConnection connection) {#validateCredentials-com.aspose.email.IConnection-}
```
public final boolean validateCredentials(IConnection connection)
```


Выполняет проверку учётных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
boolean - True, если аутентификация прошла успешно, иначе false.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

