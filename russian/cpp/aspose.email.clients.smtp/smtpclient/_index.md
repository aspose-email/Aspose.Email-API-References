---
title: "Aspose::Email::Clients::Smtp::SmtpClient класс"
linktitle: "SmtpClient"
articleTitle: "SmtpClient"
second_title: "Aspose.Email for C++"
description: "Позволяет приложениям отправлять сообщения, используя протокол Simple Mail Transfer Protocol (SMTP)."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.smtp/smtpclient/
---

## SmtpClient class

**Inherits:** Aspose::Email::Clients::EmailClient, Aspose::Email::Clients::Smtp::IMailTransferAgent

Позволяет приложениям отправлять сообщения, используя протокол Simple Mail Transfer Protocol (SMTP).

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SmtpClient (17 overloads)](./smtpclient/) | Инициализирует новый экземпляр класса SmtpClient. |

## Методы

| Имя | Описание |
| --- | --- |
| [BeginForward (13 overloads)](./beginforward/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [BeginNoop (6 overloads)](./beginnoop/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [BeginSend (26 overloads)](./beginsend/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [BeginSendQueue (3 overloads)](./beginsendqueue/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [BeginValidateCredentials (6 overloads)](./beginvalidatecredentials/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [EndBeginSendQueue](./endbeginsendqueue/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [EndForward](./endforward/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [EndNoop](./endnoop/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [EndSend](./endsend/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [EndValidateCredentials](./endvalidatecredentials/) | Обратите внимание: этот метод используется только для .NET Framework версий ранее 4.5. |
| [Forward (6 overloads)](./forward/) | Пересылает указанное сообщение получателю |
| [get_AllowedAuthentication](./get_allowedauthentication/) | Получает перечисление типов аутентификации, разрешённых пользователем |
| [get_DefaultPort](./get_defaultport/) | Получает порт по умолчанию для клиента |
| [get_DeliveryMethod](./get_deliverymethod/) | Получает метод доставки. |
| [get_HelloMessage](./get_hellomessage/) | Получает строку HELO/EHLO. |
| [get_PickupDirectoryLocation](./get_pickupdirectorylocation/) | Получает каталог, в котором приложения сохраняют почтовые сообщения для обработки локальным SMTP‑сервером. Обратите внимание: допускается только абсолютный путь. |
| [get_Pool](./get_pool/) | Получает пул соединений для клиента |
| [get_SmtpQueueLocation](./get_smtpqueuelocation/) | Получает каталог, в котором приложения сохраняют почтовые сообщения для отправки в очереди SMTP. Обратите внимание: допускается только абсолютный путь. |
| [get_SupportedAuthentication](./get_supportedauthentication/) | Получает перечисление типов аутентификации, поддерживаемых сервером |
| [get_UseDefaultCredentials](./get_usedefaultcredentials/) | Получает логическое значение, определяющее, отправляются ли DefaultCredentials с запросами. |
| [get_UseTnef](./get_usetnef/) | Получает логическое значение, определяющее, отправляются ли сообщения в формате TNEF. Обратите внимание, что теперь сообщение отправляется в формате TNEF, если при загрузке сообщение содержит tnef. |
| [Noop (3 overloads)](./noop/) | Команда «No operation» |
| [Send (10 overloads)](./send/) | Отправить указанное сообщение. |
| [SendToQueue](./sendtoqueue/) | Добавить сообщения в очередь |
| [set_AllowedAuthentication](./set_allowedauthentication/) | Устанавливает перечисление типов аутентификации, разрешённых пользователем |
| [set_DeliveryMethod](./set_deliverymethod/) | Устанавливает метод доставки. |
| [set_HelloMessage](./set_hellomessage/) | Устанавливает строку HELO/EHLO. |
| [set_PickupDirectoryLocation](./set_pickupdirectorylocation/) | Устанавливает каталог, в котором приложения сохраняют почтовые сообщения для обработки локальным SMTP‑сервером. Обратите внимание: допускается только абсолютный путь. |
| [set_SmtpQueueLocation](./set_smtpqueuelocation/) | Устанавливает каталог, в котором приложения сохраняют почтовые сообщения для отправки в очереди SMTP. Обратите внимание: допускается только абсолютный путь. |
| [set_UseDefaultCredentials](./set_usedefaultcredentials/) | Устанавливает логическое значение, определяющее, отправляются ли DefaultCredentials с запросами. |
| [set_UseTnef](./set_usetnef/) | Устанавливает логическое значение, определяющее, отправляются ли сообщения в формате TNEF. Обратите внимание, что теперь сообщение отправляется в формате TNEF, если при загрузке сообщение содержит tnef. |
| [ValidateCredentials (2 overloads)](./validatecredentials/) | Выполняет проверку учётных данных |

