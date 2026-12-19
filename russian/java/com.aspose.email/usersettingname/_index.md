---
title: "UserSettingName"
second_title: "Aspose.Email for Java API Reference"
description: "Настройки пользователя, которые можно запросить с помощью GetUserSettings."
type: docs
weight: 730
url: /ru/java/com.aspose.email/usersettingname/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class UserSettingName extends System.Enum
```

Настройки пользователя, которые можно запросить с помощью GetUserSettings.

--------------------

Добавьте новые значения в конец и поддерживайте синхронизацию с Microsoft.Exchange.Autodiscover.ConfigurationSettings.UserConfigurationSettingName.
## Поля

| Поле | Описание |
| --- | --- |
| [ActiveDirectoryServer](#ActiveDirectoryServer) | Имя сервера Active Directory. |
| [AlternateMailboxes](#AlternateMailboxes) | Коллекция альтернативных почтовых ящиков. |
| [AutoDiscoverSMTPAddress](#AutoDiscoverSMTPAddress) | Основной SMTP‑адрес AutoDiscover для пользователя. |
| [CasVersion](#CasVersion) | Версия Client Access Server, обслуживающего запрос (например, |
| [CertPrincipalName](#CertPrincipalName) | Имя SSL‑сертификата |
| [CrossOrganizationSharingEnabled](#CrossOrganizationSharingEnabled) | Указывает, что совместное использование между организациями включено. |
| [DocumentSharingLocations](#DocumentSharingLocations) | Места совместного использования документов и их настройки. |
| [EcpConnectUrlFragment](#EcpConnectUrlFragment) | Фрагмент URL панели управления Exchange для People Connect. |
| [EcpDeliveryReportUrlFragment](#EcpDeliveryReportUrlFragment) | Фрагмент URL панели управления Exchange для отчетов о доставке. |
| [EcpEmailSubscriptionsUrlFragment](#EcpEmailSubscriptionsUrlFragment) | Фрагмент URL панели управления Exchange для подписок на электронную почту. |
| [EcpExtensionInstallationUrlFragment](#EcpExtensionInstallationUrlFragment) | Фрагмент URL панели управления Exchange для установки расширения. |
| [EcpPhotoUrlFragment](#EcpPhotoUrlFragment) | Фрагмент URL панели управления Exchange для фотографий. |
| [EcpPublishingUrlFragment](#EcpPublishingUrlFragment) | Фрагмент URL панели управления Exchange для публикаций. |
| [EcpRetentionPolicyTagsUrlFragment](#EcpRetentionPolicyTagsUrlFragment) | Фрагмент URL панели управления Exchange для тегов RetentionPolicy. |
| [EcpTeamMailboxCreatingUrlFragment](#EcpTeamMailboxCreatingUrlFragment) | Фрагмент URL панели управления Exchange для создания командного почтового ящика. |
| [EcpTeamMailboxEditingUrlFragment](#EcpTeamMailboxEditingUrlFragment) | Фрагмент URL панели управления Exchange для редактирования командного почтового ящика. |
| [EcpTeamMailboxUrlFragment](#EcpTeamMailboxUrlFragment) | Фрагмент URL панели управления Exchange для командного почтового ящика. |
| [EcpTextMessagingUrlFragment](#EcpTextMessagingUrlFragment) | Фрагмент URL панели управления Exchange для текстовых сообщений. |
| [EcpVoicemailUrlFragment](#EcpVoicemailUrlFragment) | Фрагмент URL панели управления Exchange для настройки голосовой почты. |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [EwsPartnerUrl](#EwsPartnerUrl) | URL Exchange Web Services для партнеров Office365. |
| [EwsSupportedSchemas](#EwsSupportedSchemas) | Список версий схем, поддерживаемых Exchange Web Services, разделённый запятыми. |
| [ExchangeRpcUrl](#ExchangeRpcUrl) | Если установлено, клиенты могут вызывать сервер через XTC |
| [ExternalEcpConnectUrl](#ExternalEcpConnectUrl) | Внешний URL панели управления Exchange для подписок People Connect. |
| [ExternalEcpDeliveryReportUrl](#ExternalEcpDeliveryReportUrl) | Внешний URL панели управления Exchange для отчетов о доставке. |
| [ExternalEcpEmailSubscriptionsUrl](#ExternalEcpEmailSubscriptionsUrl) | Внешний URL панели управления Exchange для подписок на электронную почту. |
| [ExternalEcpExtensionInstallationUrl](#ExternalEcpExtensionInstallationUrl) | Внешний URL панели управления Exchange для установки расширения. |
| [ExternalEcpPhotoUrl](#ExternalEcpPhotoUrl) | Внешний URL панели управления Exchange для фотографий. |
| [ExternalEcpPublishingUrl](#ExternalEcpPublishingUrl) | Внешний URL панели управления Exchange для публикаций. |
| [ExternalEcpRetentionPolicyTagsUrl](#ExternalEcpRetentionPolicyTagsUrl) | Внешний URL панели управления Exchange для тегов политики удержания. |
| [ExternalEcpTeamMailboxCreatingUrl](#ExternalEcpTeamMailboxCreatingUrl) | Внешний URL панели управления Exchange для создания командного почтового ящика. |
| [ExternalEcpTeamMailboxEditingUrl](#ExternalEcpTeamMailboxEditingUrl) | Внешний URL панели управления Exchange для редактирования командного почтового ящика. |
| [ExternalEcpTeamMailboxHidingUrl](#ExternalEcpTeamMailboxHidingUrl) | Внешний URL панели управления Exchange для скрытия командного почтового ящика. |
| [ExternalEcpTeamMailboxUrl](#ExternalEcpTeamMailboxUrl) | Внешний URL панели управления Exchange для командного почтового ящика. |
| [ExternalEcpTextMessagingUrl](#ExternalEcpTextMessagingUrl) | Внешний URL панели управления Exchange для текстовых сообщений. |
| [ExternalEcpUrl](#ExternalEcpUrl) | Внешний URL панели управления Exchange. |
| [ExternalEcpVoicemailUrl](#ExternalEcpVoicemailUrl) | Внешний URL панели управления Exchange для настройки голосовой почты. |
| [ExternalEmwsUrl](#ExternalEmwsUrl) | Внешний URL веб-служб управления Exchange. |
| [ExternalEwsUrl](#ExternalEwsUrl) | Внешний URL веб-служб Exchange. |
| [ExternalEwsVersion](#ExternalEwsVersion) | Версия сервера веб-служб Exchange, на которую указывает ExternalEwsUrl. |
| [ExternalImap4Connections](#ExternalImap4Connections) | Список внешних настроек подключения для протокола imap4 |
| [ExternalMailboxServer](#ExternalMailboxServer) | Имя сервера RPC over HTTP. |
| [ExternalMailboxServerAuthenticationMethods](#ExternalMailboxServerAuthenticationMethods) | Методы аутентификации, поддерживаемые сервером RPC over HTTP. |
| [ExternalMailboxServerRequiresSSL](#ExternalMailboxServerRequiresSSL) | Указывает, требует ли сервер RPC over HTTP SSL. |
| [ExternalOABUrl](#ExternalOABUrl) | Внешний URL автономной адресной книги. |
| [ExternalOutlookServiceUrl](#ExternalOutlookServiceUrl) | Внешний URL OutlookService. |
| [ExternalPhotosUrl](#ExternalPhotosUrl) | Внешний URL сервиса фотографий. |
| [ExternalPop3Connections](#ExternalPop3Connections) | Список внешних настроек подключения для протокола pop |
| [ExternalServerExclusiveConnect](#ExternalServerExclusiveConnect) | Если установлено "On", клиенты должны подключаться только через этот протокол. |
| [ExternalSmtpConnections](#ExternalSmtpConnections) | Список внешних параметров подключения для протокола smtp |
| [ExternalUMUrl](#ExternalUMUrl) | Внешний URL служб Unified Messaging. |
| [ExternalWebClientUrls](#ExternalWebClientUrls) | Внешние URL веб‑клиента Exchange. |
| [GroupingInformation](#GroupingInformation) | Подсказка группировки для некоторых клиентов. |
| [InternalEcpConnectUrl](#InternalEcpConnectUrl) | Внутренний URL панели управления Exchange для подписок People Connect. |
| [InternalEcpDeliveryReportUrl](#InternalEcpDeliveryReportUrl) | Внутренний URL панели управления Exchange для отчетов о доставке. |
| [InternalEcpEmailSubscriptionsUrl](#InternalEcpEmailSubscriptionsUrl) | Внутренний URL панели управления Exchange для подписок на электронную почту. |
| [InternalEcpExtensionInstallationUrl](#InternalEcpExtensionInstallationUrl) | Внутренний URL панели управления Exchange для установки расширения. |
| [InternalEcpPhotoUrl](#InternalEcpPhotoUrl) | Внутренний URL панели управления Exchange для фотографий. |
| [InternalEcpPublishingUrl](#InternalEcpPublishingUrl) | Внутренний URL панели управления Exchange для публикаций. |
| [InternalEcpRetentionPolicyTagsUrl](#InternalEcpRetentionPolicyTagsUrl) | Внутренний URL панели управления Exchange для тегов RetentionPolicy. |
| [InternalEcpTeamMailboxCreatingUrl](#InternalEcpTeamMailboxCreatingUrl) | Внутренний URL панели управления Exchange для создания командного почтового ящика. |
| [InternalEcpTeamMailboxEditingUrl](#InternalEcpTeamMailboxEditingUrl) | Внутренний URL панели управления Exchange для редактирования командного почтового ящика. |
| [InternalEcpTeamMailboxHidingUrl](#InternalEcpTeamMailboxHidingUrl) | Внутренний URL панели управления Exchange для скрытия командного почтового ящика. |
| [InternalEcpTeamMailboxUrl](#InternalEcpTeamMailboxUrl) | Внутренний URL панели управления Exchange для командного почтового ящика. |
| [InternalEcpTextMessagingUrl](#InternalEcpTextMessagingUrl) | Внутренний URL панели управления Exchange для текстовых сообщений. |
| [InternalEcpUrl](#InternalEcpUrl) | Внутренний URL панели управления Exchange. |
| [InternalEcpVoicemailUrl](#InternalEcpVoicemailUrl) | Внутренний URL панели управления Exchange для настройки голосовой почты. |
| [InternalEmwsUrl](#InternalEmwsUrl) | Внутренний URL веб‑служб управления Exchange. |
| [InternalEwsUrl](#InternalEwsUrl) | Внутренний URL веб‑служб Exchange. |
| [InternalImap4Connections](#InternalImap4Connections) | Список внутренних параметров подключения для протокола imap4 |
| [InternalMailboxServer](#InternalMailboxServer) | Полное доменное имя сервера почтовых ящиков. |
| [InternalMailboxServerAuthenticationMethods](#InternalMailboxServerAuthenticationMethods) | Методы аутентификации, поддерживаемые сервером RPC‑клиента. |
| [InternalMailboxServerDN](#InternalMailboxServerDN) | Устаревшее отличительное имя сервера почтовых ящиков. |
| [InternalOABUrl](#InternalOABUrl) | Внутренний URL автономной адресной книги. |
| [InternalOutlookServiceUrl](#InternalOutlookServiceUrl) | Внутренний URL OutlookService |
| [InternalPhotosUrl](#InternalPhotosUrl) | Внутренний URL сервиса Photos. |
| [InternalPop3Connections](#InternalPop3Connections) | Список внутренних настроек подключения для протокола pop |
| [InternalRpcClientServer](#InternalRpcClientServer) | Полностью квалифицированное доменное имя RPC‑клиентского сервера. |
| [InternalRpcHttpAuthenticationMethod](#InternalRpcHttpAuthenticationMethod) | Метод аутентификации, используемый для внутреннего соединения RPC/HTTP. |
| [InternalRpcHttpConnectivityRequiresSsl](#InternalRpcHttpConnectivityRequiresSsl) | Указывает, требуется ли SSL для внутреннего соединения RPC/HTTP. |
| [InternalRpcHttpServer](#InternalRpcHttpServer) | FQDN сервера, используемого для внутреннего соединения RPC/HTTP. |
| [InternalServerExclusiveConnect](#InternalServerExclusiveConnect) | Если установлено "Off", клиенты не должны подключаться через этот протокол. |
| [InternalSmtpConnections](#InternalSmtpConnections) | Список внутренних настроек подключения для протокола SMTP |
| [InternalUMUrl](#InternalUMUrl) | Внутренний URL сервисов Unified Messaging. |
| [InternalWebClientUrls](#InternalWebClientUrls) | Внутренние URL веб‑клиента Exchange. |
| [InteropExternalEwsUrl](#InteropExternalEwsUrl) | Внешний URL 'interop' сервиса Exchange Web Services. |
| [InteropExternalEwsVersion](#InteropExternalEwsVersion) | Версия сервера, на который указывает InteropExternalEwsUrl. |
| [MailboxDN](#MailboxDN) | Уникальное имя базы данных почтового ящика пользователя. |
| [MailboxVersion](#MailboxVersion) | Версия сервера, размещающего почтовый ящик пользователя. |
| [MobileMailboxPolicy](#MobileMailboxPolicy) | Настройки политики мобильного почтового ящика. |
| [PublicFolderInformation](#PublicFolderInformation) | Информация о публичных папках (иерархия) |
| [PublicFolderServer](#PublicFolderServer) | Имя сервера публичных папок. |
| [RedirectUrl](#RedirectUrl) | URL версии AutoDiscover сервиса, который должен ответить на этот запрос. |
| [SPMySiteHostURL](#SPMySiteHostURL) | URL хоста Sharepoint MySite. |
| [ShowGalAsDefaultView](#ShowGalAsDefaultView) | Если установлено false, клиенты по умолчанию не должны показывать GAL, а показывать список контактов. |
| [SiteMailboxCreationURL](#SiteMailboxCreationURL) | URL создания почтового ящика сайта в SharePoint. |
| [UserDN](#UserDN) | Устаревшее distinguished name пользователя. |
| [UserDeploymentId](#UserDeploymentId) | Идентификатор развертывания (Deployment Id) пользователя. |
| [UserDisplayName](#UserDisplayName) | Отображаемое имя пользователя. |
| [UserMSOnline](#UserMSOnline) | Является ли учетная запись пользователя учетной записью MSOnline. |
## Методы

| Метод | Описание |
| --- | --- |
| [Clone()](#Clone--) |  |
| [CloneTo(T arg0)](#CloneTo-T-) |  |
| [CloneTo(System.Enum arg0)](#CloneTo-com.aspose.ms.System.Enum-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [format(System.Type arg0, Object arg1, String arg2)](#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-) |  |
| [format(Class<?> arg0, long arg1, String arg2)](#format-java.lang.Class----long-java.lang.String-) |  |
| [getClass()](#getClass--) |  |
| [getName(System.Type arg0, Object arg1)](#getName-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [getName(Class<?> arg0, long arg1)](#getName-java.lang.Class----long-) |  |
| [getNames(System.Type arg0)](#getNames-com.aspose.ms.System.Type-) |  |
| [getNames(Class<?> arg0)](#getNames-java.lang.Class----) |  |
| [getUnderlyingType(System.Type arg0)](#getUnderlyingType-com.aspose.ms.System.Type-) |  |
| [getUnderlyingType(Class<?> arg0)](#getUnderlyingType-java.lang.Class----) |  |
| [getValue(Class<?> arg0, String arg1)](#getValue-java.lang.Class----java.lang.String-) |  |
| [getValues(System.Type arg0)](#getValues-com.aspose.ms.System.Type-) |  |
| [get_Caption()](#get-Caption--) |  |
| [get_Value()](#get-Value--) |  |
| [hashCode()](#hashCode--) |  |
| [isDefined(System.Type arg0, Object arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [isDefined(System.Type arg0, String arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.String-) |  |
| [isDefined(System.Type arg0, long arg1)](#isDefined-com.aspose.ms.System.Type-long-) |  |
| [isDefined(Class<?> arg0, long arg1)](#isDefined-java.lang.Class----long-) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [parse(System.Type arg0, String arg1)](#parse-com.aspose.ms.System.Type-java.lang.String-) |  |
| [parse(System.Type arg0, String arg1, Boolean arg2)](#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-) |  |
| [parse(Class<?> arg0, String arg1)](#parse-java.lang.Class----java.lang.String-) |  |
| [parse(Class<?> arg0, String arg1, Boolean arg2)](#parse-java.lang.Class----java.lang.String-java.lang.Boolean-) |  |
| [register(System.Enum.AbstractEnum arg0)](#register-com.aspose.ms.System.Enum.AbstractEnum-) |  |
| [toObject(System.Type arg0, Object arg1)](#toObject-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [toString()](#toString--) |  |
| [toString(Class<?> arg0, long arg1)](#toString-java.lang.Class----long-) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ActiveDirectoryServer {#ActiveDirectoryServer}
```
public static final int ActiveDirectoryServer
```


Имя сервера Active Directory.

### AlternateMailboxes {#AlternateMailboxes}
```
public static final int AlternateMailboxes
```


Коллекция альтернативных почтовых ящиков.

### AutoDiscoverSMTPAddress {#AutoDiscoverSMTPAddress}
```
public static final int AutoDiscoverSMTPAddress
```


Основной SMTP‑адрес AutoDiscover для пользователя.

### CasVersion {#CasVersion}
```
public static final int CasVersion
```


Версия сервера клиентского доступа, обслуживающего запрос (например, 14.XX.YYY.ZZZ)

### CertPrincipalName {#CertPrincipalName}
```
public static final int CertPrincipalName
```


Имя SSL‑сертификата

### CrossOrganizationSharingEnabled {#CrossOrganizationSharingEnabled}
```
public static final int CrossOrganizationSharingEnabled
```


Указывает, что совместное использование между организациями включено.

### DocumentSharingLocations {#DocumentSharingLocations}
```
public static final int DocumentSharingLocations
```


Места совместного использования документов и их настройки.

### EcpConnectUrlFragment {#EcpConnectUrlFragment}
```
public static final int EcpConnectUrlFragment
```


Фрагмент URL панели управления Exchange для People Connect.

### EcpDeliveryReportUrlFragment {#EcpDeliveryReportUrlFragment}
```
public static final int EcpDeliveryReportUrlFragment
```


Фрагмент URL панели управления Exchange для отчетов о доставке.

### EcpEmailSubscriptionsUrlFragment {#EcpEmailSubscriptionsUrlFragment}
```
public static final int EcpEmailSubscriptionsUrlFragment
```


Фрагмент URL панели управления Exchange для подписок на электронную почту.

### EcpExtensionInstallationUrlFragment {#EcpExtensionInstallationUrlFragment}
```
public static final int EcpExtensionInstallationUrlFragment
```


Фрагмент URL панели управления Exchange для установки расширения.

### EcpPhotoUrlFragment {#EcpPhotoUrlFragment}
```
public static final int EcpPhotoUrlFragment
```


Фрагмент URL панели управления Exchange для фотографий.

### EcpPublishingUrlFragment {#EcpPublishingUrlFragment}
```
public static final int EcpPublishingUrlFragment
```


Фрагмент URL панели управления Exchange для публикаций.

### EcpRetentionPolicyTagsUrlFragment {#EcpRetentionPolicyTagsUrlFragment}
```
public static final int EcpRetentionPolicyTagsUrlFragment
```


Фрагмент URL панели управления Exchange для тегов RetentionPolicy.

### EcpTeamMailboxCreatingUrlFragment {#EcpTeamMailboxCreatingUrlFragment}
```
public static final int EcpTeamMailboxCreatingUrlFragment
```


Фрагмент URL панели управления Exchange для создания командного почтового ящика.

### EcpTeamMailboxEditingUrlFragment {#EcpTeamMailboxEditingUrlFragment}
```
public static final int EcpTeamMailboxEditingUrlFragment
```


Фрагмент URL панели управления Exchange для редактирования командного почтового ящика.

### EcpTeamMailboxUrlFragment {#EcpTeamMailboxUrlFragment}
```
public static final int EcpTeamMailboxUrlFragment
```


Фрагмент URL панели управления Exchange для командного почтового ящика.

### EcpTextMessagingUrlFragment {#EcpTextMessagingUrlFragment}
```
public static final int EcpTextMessagingUrlFragment
```


Фрагмент URL панели управления Exchange для текстовых сообщений.

### EcpVoicemailUrlFragment {#EcpVoicemailUrlFragment}
```
public static final int EcpVoicemailUrlFragment
```


Фрагмент URL панели управления Exchange для настройки голосовой почты.

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### EwsPartnerUrl {#EwsPartnerUrl}
```
public static final int EwsPartnerUrl
```


URL Exchange Web Services для партнеров Office365.

### EwsSupportedSchemas {#EwsSupportedSchemas}
```
public static final int EwsSupportedSchemas
```


Список версий схем, разделенных запятыми, поддерживаемых Exchange Web Services. Значения версий схем будут совпадать со значениями перечисления ExchangeServerVersion.

### ExchangeRpcUrl {#ExchangeRpcUrl}
```
public static final int ExchangeRpcUrl
```


Если установлено, клиенты могут вызывать сервер через XTC

### ExternalEcpConnectUrl {#ExternalEcpConnectUrl}
```
public static final int ExternalEcpConnectUrl
```


Внешний URL панели управления Exchange для подписок People Connect.

### ExternalEcpDeliveryReportUrl {#ExternalEcpDeliveryReportUrl}
```
public static final int ExternalEcpDeliveryReportUrl
```


Внешний URL панели управления Exchange для отчетов о доставке.

### ExternalEcpEmailSubscriptionsUrl {#ExternalEcpEmailSubscriptionsUrl}
```
public static final int ExternalEcpEmailSubscriptionsUrl
```


Внешний URL панели управления Exchange для подписок на электронную почту.

### ExternalEcpExtensionInstallationUrl {#ExternalEcpExtensionInstallationUrl}
```
public static final int ExternalEcpExtensionInstallationUrl
```


Внешний URL панели управления Exchange для установки расширения.

### ExternalEcpPhotoUrl {#ExternalEcpPhotoUrl}
```
public static final int ExternalEcpPhotoUrl
```


Внешний URL панели управления Exchange для фотографий.

### ExternalEcpPublishingUrl {#ExternalEcpPublishingUrl}
```
public static final int ExternalEcpPublishingUrl
```


Внешний URL панели управления Exchange для публикаций.

### ExternalEcpRetentionPolicyTagsUrl {#ExternalEcpRetentionPolicyTagsUrl}
```
public static final int ExternalEcpRetentionPolicyTagsUrl
```


Внешний URL панели управления Exchange для тегов политики удержания.

### ExternalEcpTeamMailboxCreatingUrl {#ExternalEcpTeamMailboxCreatingUrl}
```
public static final int ExternalEcpTeamMailboxCreatingUrl
```


Внешний URL панели управления Exchange для создания командного почтового ящика.

### ExternalEcpTeamMailboxEditingUrl {#ExternalEcpTeamMailboxEditingUrl}
```
public static final int ExternalEcpTeamMailboxEditingUrl
```


Внешний URL панели управления Exchange для редактирования командного почтового ящика.

### ExternalEcpTeamMailboxHidingUrl {#ExternalEcpTeamMailboxHidingUrl}
```
public static final int ExternalEcpTeamMailboxHidingUrl
```


Внешний URL панели управления Exchange для скрытия командного почтового ящика.

### ExternalEcpTeamMailboxUrl {#ExternalEcpTeamMailboxUrl}
```
public static final int ExternalEcpTeamMailboxUrl
```


Внешний URL панели управления Exchange для командного почтового ящика.

### ExternalEcpTextMessagingUrl {#ExternalEcpTextMessagingUrl}
```
public static final int ExternalEcpTextMessagingUrl
```


Внешний URL панели управления Exchange для текстовых сообщений.

### ExternalEcpUrl {#ExternalEcpUrl}
```
public static final int ExternalEcpUrl
```


Внешний URL панели управления Exchange.

### ExternalEcpVoicemailUrl {#ExternalEcpVoicemailUrl}
```
public static final int ExternalEcpVoicemailUrl
```


Внешний URL панели управления Exchange для настройки голосовой почты.

### ExternalEmwsUrl {#ExternalEmwsUrl}
```
public static final int ExternalEmwsUrl
```


Внешний URL веб-служб управления Exchange.

### ExternalEwsUrl {#ExternalEwsUrl}
```
public static final int ExternalEwsUrl
```


Внешний URL веб-служб Exchange.

### ExternalEwsVersion {#ExternalEwsVersion}
```
public static final int ExternalEwsVersion
```


Версия сервера веб-служб Exchange, на которую указывает ExternalEwsUrl.

### ExternalImap4Connections {#ExternalImap4Connections}
```
public static final int ExternalImap4Connections
```


Список внешних настроек подключения для протокола imap4

### ExternalMailboxServer {#ExternalMailboxServer}
```
public static final int ExternalMailboxServer
```


Имя сервера RPC over HTTP.

### ExternalMailboxServerAuthenticationMethods {#ExternalMailboxServerAuthenticationMethods}
```
public static final int ExternalMailboxServerAuthenticationMethods
```


Методы аутентификации, поддерживаемые сервером RPC over HTTP.

### ExternalMailboxServerRequiresSSL {#ExternalMailboxServerRequiresSSL}
```
public static final int ExternalMailboxServerRequiresSSL
```


Указывает, требует ли сервер RPC over HTTP SSL.

### ExternalOABUrl {#ExternalOABUrl}
```
public static final int ExternalOABUrl
```


Внешний URL автономной адресной книги.

### ExternalOutlookServiceUrl {#ExternalOutlookServiceUrl}
```
public static final int ExternalOutlookServiceUrl
```


Внешний URL OutlookService.

### ExternalPhotosUrl {#ExternalPhotosUrl}
```
public static final int ExternalPhotosUrl
```


Внешний URL сервиса фотографий.

### ExternalPop3Connections {#ExternalPop3Connections}
```
public static final int ExternalPop3Connections
```


Список внешних настроек подключения для протокола pop

### ExternalServerExclusiveConnect {#ExternalServerExclusiveConnect}
```
public static final int ExternalServerExclusiveConnect
```


Если установлено "On", клиенты должны подключаться только через этот протокол.

### ExternalSmtpConnections {#ExternalSmtpConnections}
```
public static final int ExternalSmtpConnections
```


Список внешних параметров подключения для протокола smtp

### ExternalUMUrl {#ExternalUMUrl}
```
public static final int ExternalUMUrl
```


Внешний URL служб Unified Messaging.

### ExternalWebClientUrls {#ExternalWebClientUrls}
```
public static final int ExternalWebClientUrls
```


Внешние URL веб‑клиента Exchange.

### GroupingInformation {#GroupingInformation}
```
public static final int GroupingInformation
```


Подсказка группировки для некоторых клиентов.

### InternalEcpConnectUrl {#InternalEcpConnectUrl}
```
public static final int InternalEcpConnectUrl
```


Внутренний URL панели управления Exchange для подписок People Connect.

### InternalEcpDeliveryReportUrl {#InternalEcpDeliveryReportUrl}
```
public static final int InternalEcpDeliveryReportUrl
```


Внутренний URL панели управления Exchange для отчетов о доставке.

### InternalEcpEmailSubscriptionsUrl {#InternalEcpEmailSubscriptionsUrl}
```
public static final int InternalEcpEmailSubscriptionsUrl
```


Внутренний URL панели управления Exchange для подписок на электронную почту.

### InternalEcpExtensionInstallationUrl {#InternalEcpExtensionInstallationUrl}
```
public static final int InternalEcpExtensionInstallationUrl
```


Внутренний URL панели управления Exchange для установки расширения.

### InternalEcpPhotoUrl {#InternalEcpPhotoUrl}
```
public static final int InternalEcpPhotoUrl
```


Внутренний URL панели управления Exchange для фотографий.

### InternalEcpPublishingUrl {#InternalEcpPublishingUrl}
```
public static final int InternalEcpPublishingUrl
```


Внутренний URL панели управления Exchange для публикаций.

### InternalEcpRetentionPolicyTagsUrl {#InternalEcpRetentionPolicyTagsUrl}
```
public static final int InternalEcpRetentionPolicyTagsUrl
```


Внутренний URL панели управления Exchange для тегов RetentionPolicy.

### InternalEcpTeamMailboxCreatingUrl {#InternalEcpTeamMailboxCreatingUrl}
```
public static final int InternalEcpTeamMailboxCreatingUrl
```


Внутренний URL панели управления Exchange для создания командного почтового ящика.

### InternalEcpTeamMailboxEditingUrl {#InternalEcpTeamMailboxEditingUrl}
```
public static final int InternalEcpTeamMailboxEditingUrl
```


Внутренний URL панели управления Exchange для редактирования командного почтового ящика.

### InternalEcpTeamMailboxHidingUrl {#InternalEcpTeamMailboxHidingUrl}
```
public static final int InternalEcpTeamMailboxHidingUrl
```


Внутренний URL панели управления Exchange для скрытия командного почтового ящика.

### InternalEcpTeamMailboxUrl {#InternalEcpTeamMailboxUrl}
```
public static final int InternalEcpTeamMailboxUrl
```


Внутренний URL панели управления Exchange для командного почтового ящика.

### InternalEcpTextMessagingUrl {#InternalEcpTextMessagingUrl}
```
public static final int InternalEcpTextMessagingUrl
```


Внутренний URL панели управления Exchange для текстовых сообщений.

### InternalEcpUrl {#InternalEcpUrl}
```
public static final int InternalEcpUrl
```


Внутренний URL панели управления Exchange.

### InternalEcpVoicemailUrl {#InternalEcpVoicemailUrl}
```
public static final int InternalEcpVoicemailUrl
```


Внутренний URL панели управления Exchange для настройки голосовой почты.

### InternalEmwsUrl {#InternalEmwsUrl}
```
public static final int InternalEmwsUrl
```


Внутренний URL веб‑служб управления Exchange.

### InternalEwsUrl {#InternalEwsUrl}
```
public static final int InternalEwsUrl
```


Внутренний URL веб‑служб Exchange.

### InternalImap4Connections {#InternalImap4Connections}
```
public static final int InternalImap4Connections
```


Список внутренних параметров подключения для протокола imap4

### InternalMailboxServer {#InternalMailboxServer}
```
public static final int InternalMailboxServer
```


Полное доменное имя сервера почтовых ящиков.

### InternalMailboxServerAuthenticationMethods {#InternalMailboxServerAuthenticationMethods}
```
public static final int InternalMailboxServerAuthenticationMethods
```


Методы аутентификации, поддерживаемые сервером RPC‑клиента.

### InternalMailboxServerDN {#InternalMailboxServerDN}
```
public static final int InternalMailboxServerDN
```


Устаревшее отличительное имя сервера почтовых ящиков.

### InternalOABUrl {#InternalOABUrl}
```
public static final int InternalOABUrl
```


Внутренний URL автономной адресной книги.

### InternalOutlookServiceUrl {#InternalOutlookServiceUrl}
```
public static final int InternalOutlookServiceUrl
```


Внутренний URL OutlookService

### InternalPhotosUrl {#InternalPhotosUrl}
```
public static final int InternalPhotosUrl
```


Внутренний URL сервиса Photos.

### InternalPop3Connections {#InternalPop3Connections}
```
public static final int InternalPop3Connections
```


Список внутренних настроек подключения для протокола pop

### InternalRpcClientServer {#InternalRpcClientServer}
```
public static final int InternalRpcClientServer
```


Полностью квалифицированное доменное имя RPC‑клиентского сервера.

### InternalRpcHttpAuthenticationMethod {#InternalRpcHttpAuthenticationMethod}
```
public static final int InternalRpcHttpAuthenticationMethod
```


Метод аутентификации, используемый для внутреннего соединения RPC/HTTP.

### InternalRpcHttpConnectivityRequiresSsl {#InternalRpcHttpConnectivityRequiresSsl}
```
public static final int InternalRpcHttpConnectivityRequiresSsl
```


Указывает, требуется ли SSL для внутреннего соединения RPC/HTTP.

### InternalRpcHttpServer {#InternalRpcHttpServer}
```
public static final int InternalRpcHttpServer
```


FQDN сервера, используемого для внутреннего соединения RPC/HTTP.

### InternalServerExclusiveConnect {#InternalServerExclusiveConnect}
```
public static final int InternalServerExclusiveConnect
```


Если установлено значение "Off", клиенты не должны подключаться через этот протокол. Содержимое протокола предназначено только для информационных целей.

### InternalSmtpConnections {#InternalSmtpConnections}
```
public static final int InternalSmtpConnections
```


Список внутренних настроек подключения для протокола SMTP

### InternalUMUrl {#InternalUMUrl}
```
public static final int InternalUMUrl
```


Внутренний URL сервисов Unified Messaging.

### InternalWebClientUrls {#InternalWebClientUrls}
```
public static final int InternalWebClientUrls
```


Внутренние URL веб‑клиента Exchange.

### InteropExternalEwsUrl {#InteropExternalEwsUrl}
```
public static final int InteropExternalEwsUrl
```


Внешний URL 'interop' службы Exchange Web Services. Под interop подразумевается URL к серверу E14 (или более новому), который может обслуживать почтовые ящики, размещённые на сервере более старой версии (E2K3 и ранее).

### InteropExternalEwsVersion {#InteropExternalEwsVersion}
```
public static final int InteropExternalEwsVersion
```


Версия сервера, на который указывает InteropExternalEwsUrl.

### MailboxDN {#MailboxDN}
```
public static final int MailboxDN
```


Уникальное имя базы данных почтового ящика пользователя.

### MailboxVersion {#MailboxVersion}
```
public static final int MailboxVersion
```


Версия сервера, размещающего почтовый ящик пользователя.

### MobileMailboxPolicy {#MobileMailboxPolicy}
```
public static final int MobileMailboxPolicy
```


Настройки политики мобильного почтового ящика.

### PublicFolderInformation {#PublicFolderInformation}
```
public static final int PublicFolderInformation
```


Информация о публичных папках (иерархия)

### PublicFolderServer {#PublicFolderServer}
```
public static final int PublicFolderServer
```


Имя сервера публичных папок.

### RedirectUrl {#RedirectUrl}
```
public static final int RedirectUrl
```


URL версии AutoDiscover сервиса, который должен ответить на этот запрос.

### SPMySiteHostURL {#SPMySiteHostURL}
```
public static final int SPMySiteHostURL
```


URL хоста Sharepoint MySite.

### ShowGalAsDefaultView {#ShowGalAsDefaultView}
```
public static final int ShowGalAsDefaultView
```


Если установлено false, клиенты по умолчанию не должны показывать GAL, а показывать список контактов.

### SiteMailboxCreationURL {#SiteMailboxCreationURL}
```
public static final int SiteMailboxCreationURL
```


URL создания почтового ящика сайта в SharePoint. Он используется Outlook для непосредственного создания почтового ящика сайта из SharePoint.

### UserDN {#UserDN}
```
public static final int UserDN
```


Устаревшее distinguished name пользователя.

### UserDeploymentId {#UserDeploymentId}
```
public static final int UserDeploymentId
```


Идентификатор развертывания (Deployment Id) пользователя.

### UserDisplayName {#UserDisplayName}
```
public static final int UserDisplayName
```


Отображаемое имя пользователя.

### UserMSOnline {#UserMSOnline}
```
public static final int UserMSOnline
```


Является ли учетная запись пользователя учетной записью MSOnline.

### Clone() {#Clone--}
```
public System.Enum Clone()
```




**Returns:**
com.aspose.ms.System.Enum
### CloneTo(T arg0) {#CloneTo-T-}
```
public abstract void CloneTo(T arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | T |  |

### CloneTo(System.Enum arg0) {#CloneTo-com.aspose.ms.System.Enum-}
```
public void CloneTo(System.Enum arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum |  |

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
### format(System.Type arg0, Object arg1, String arg2) {#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-}
```
public static String format(System.Type arg0, Object arg1, String arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### format(Class<?> arg0, long arg1, String arg2) {#format-java.lang.Class----long-java.lang.String-}
```
public static String format(Class<?> arg0, long arg1, String arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getName(System.Type arg0, Object arg1) {#getName-com.aspose.ms.System.Type-java.lang.Object-}
```
public static String getName(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.String
### getName(Class<?> arg0, long arg1) {#getName-java.lang.Class----long-}
```
public static String getName(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
java.lang.String
### getNames(System.Type arg0) {#getNames-com.aspose.ms.System.Type-}
```
public static String[] getNames(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
java.lang.String[]
### getNames(Class<?> arg0) {#getNames-java.lang.Class----}
```
public static Collection<String> getNames(Class<?> arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.util.Collection<java.lang.String>
### getUnderlyingType(System.Type arg0) {#getUnderlyingType-com.aspose.ms.System.Type-}
```
public static System.Type getUnderlyingType(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Type
### getUnderlyingType(Class<?> arg0) {#getUnderlyingType-java.lang.Class----}
```
public static Class<? extends Number> getUnderlyingType(Class<?> arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.lang.Class<? extends java.lang.Number>
### getValue(Class<?> arg0, String arg1) {#getValue-java.lang.Class----java.lang.String-}
```
public static long getValue(Class<?> arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### getValues(System.Type arg0) {#getValues-com.aspose.ms.System.Type-}
```
public static System.Array getValues(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Array
### get_Caption() {#get-Caption--}
```
public String get_Caption()
```




**Returns:**
java.lang.String
### get_Value() {#get-Value--}
```
public long get_Value()
```




**Returns:**
long
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefined(System.Type arg0, Object arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.Object-}
```
public static boolean isDefined(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
boolean
### isDefined(System.Type arg0, String arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.String-}
```
public static boolean isDefined(System.Type arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
boolean
### isDefined(System.Type arg0, long arg1) {#isDefined-com.aspose.ms.System.Type-long-}
```
public static boolean isDefined(System.Type arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | long |  |

**Returns:**
boolean
### isDefined(Class<?> arg0, long arg1) {#isDefined-java.lang.Class----long-}
```
public static boolean isDefined(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### parse(System.Type arg0, String arg1) {#parse-com.aspose.ms.System.Type-java.lang.String-}
```
public static long parse(System.Type arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(System.Type arg0, String arg1, Boolean arg2) {#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-}
```
public static long parse(System.Type arg0, String arg1, Boolean arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1) {#parse-java.lang.Class----java.lang.String-}
```
public static long parse(Class<?> arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1, Boolean arg2) {#parse-java.lang.Class----java.lang.String-java.lang.Boolean-}
```
public static long parse(Class<?> arg0, String arg1, Boolean arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### register(System.Enum.AbstractEnum arg0) {#register-com.aspose.ms.System.Enum.AbstractEnum-}
```
public static void register(System.Enum.AbstractEnum arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum.AbstractEnum |  |

### toObject(System.Type arg0, Object arg1) {#toObject-com.aspose.ms.System.Type-java.lang.Object-}
```
public static Object toObject(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.Object
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(Class<?> arg0, long arg1) {#toString-java.lang.Class----long-}
```
public static String toString(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
java.lang.String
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

