---
title: "IGmailClient"
second_title: "Aspose.Email for Java API 参考"
description: "表示 Gmail 客户端的接口"
type: docs
weight: 780
url: /zh/java/com.aspose.email/igmailclient/
---

**All Implemented Interfaces:**
[com.aspose.email.IBaseGmailClient](../../com.aspose.email/ibasegmailclient)
```
public interface IGmailClient extends IBaseGmailClient
```

表示 Gmail 客户端的接口
## 方法

| 方法 | 描述 |
| --- | --- |
| [clearCalendar(String calendarId)](#clearCalendar-java.lang.String-) | 清除日历。 |
| [createAccessRule(String calendarId, AccessControlRule role)](#createAccessRule-java.lang.String-com.aspose.email.AccessControlRule-) | 创建访问规则 |
| [createAppointment(String calendarId, Appointment appointment)](#createAppointment-java.lang.String-com.aspose.email.Appointment-) | 创建约会。 |
| [createCalendar(Calendar calendar)](#createCalendar-com.aspose.email.Calendar-) | 创建日历。 |
| [createCalendar(Calendar calendar, boolean useColorRgbFormat)](#createCalendar-com.aspose.email.Calendar-boolean-) | 创建日历。 |
| [createContact(Contact contact)](#createContact-com.aspose.email.Contact-) | 为指定的电子邮件创建联系人 |
| [createContact(Contact contact, String emailAddress)](#createContact-com.aspose.email.Contact-java.lang.String-) | 为指定的电子邮件创建联系人 |
| [createContactPhoto(Contact contact, byte[] imageData)](#createContactPhoto-com.aspose.email.Contact-byte---) | 创建联系人照片 |
| [deleteAccessRule(String calendarId, String roleId)](#deleteAccessRule-java.lang.String-java.lang.String-) | 删除访问规则 |
| [deleteAppointment(String calendarId, String appointmentId)](#deleteAppointment-java.lang.String-java.lang.String-) | 删除约会。 |
| [deleteCalendar(String calendarId)](#deleteCalendar-java.lang.String-) | 删除日历。 |
| [deleteContact(String contactUri)](#deleteContact-java.lang.String-) | 删除指定的联系人 |
| [deleteContactPhoto(ContactPhoto contactPhoto)](#deleteContactPhoto-com.aspose.email.ContactPhoto-) | 删除联系人照片 |
| [fetchAccessRule(String calendarId, String roleId)](#fetchAccessRule-java.lang.String-java.lang.String-) | 获取访问规则 |
| [fetchAppointment(String calendarId, String appointmentId)](#fetchAppointment-java.lang.String-java.lang.String-) | 按标识符获取约会。 |
| [fetchCalendar(String calendarId)](#fetchCalendar-java.lang.String-) | 按标识符获取日历。 |
| [getAllContacts()](#getAllContacts--) | 获取所有联系人。 |
| [getAllGroups()](#getAllGroups--) | 获取所有联系人组。 |
| [getColors()](#getColors--) | 获取颜色信息 |
| [getContact(Contact contact)](#getContact-com.aspose.email.Contact-) |  |
| [getContact(String contactUri)](#getContact-java.lang.String-) | 获取联系人 |
| [getContactsFromGroup(String groupId)](#getContactsFromGroup-java.lang.String-) | 获取属于指定组的联系人。 |
| [getFreebusyInfo(FreebusyQuery query)](#getFreebusyInfo-com.aspose.email.FreebusyQuery-) | 获取空闲/忙碌信息 |
| [getPhoto(ContactPhoto photo)](#getPhoto-com.aspose.email.ContactPhoto-) | 获取联系人照片 |
| [getPhoto(String photoUri)](#getPhoto-java.lang.String-) | 获取联系人照片 |
| [getSetting(String setting)](#getSetting-java.lang.String-) | 按名称获取设置 |
| [getSettings()](#getSettings--) | 获取设置字典 |
| [importAppointment(String calendarId, Appointment appointment)](#importAppointment-java.lang.String-com.aspose.email.Appointment-) | 将约会导入日历 |
| [listAccessRules(String calendarId)](#listAccessRules-java.lang.String-) | 获取访问规则列表 |
| [listAppointmentInstances(String calendarId, String appointmentId)](#listAppointmentInstances-java.lang.String-java.lang.String-) | 获取日历的约会实例列表。 |
| [listAppointments(String calendarId)](#listAppointments-java.lang.String-) | 获取日历的约会列表。 |
| [listCalendars()](#listCalendars--) | 获取日历数组。 |
| [listCalendars(int minAccessRole, boolean showHidden)](#listCalendars-int-boolean-) | 获取日历数组。 |
| [moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId)](#moveAppointment-java.lang.String-java.lang.String-java.lang.String-) | 将约会移动到另一个日历。 |
| [moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId, boolean sendNotifications)](#moveAppointment-java.lang.String-java.lang.String-java.lang.String-boolean-) | 将约会移动到另一个日历。 |
| [updateAccessRule(String calendarId, AccessControlRule role)](#updateAccessRule-java.lang.String-com.aspose.email.AccessControlRule-) | 更新访问规则 |
| [updateAppointment(String calendarId, Appointment appointment)](#updateAppointment-java.lang.String-com.aspose.email.Appointment-) | 更新约会。 |
| [updateCalendar(Calendar calendar)](#updateCalendar-com.aspose.email.Calendar-) | 更新日历 |
| [updateCalendar(Calendar calendar, boolean useColorRgbFormat)](#updateCalendar-com.aspose.email.Calendar-boolean-) | 更新日历 |
| [updateContact(Contact contact)](#updateContact-com.aspose.email.Contact-) | 更新联系人 |
| [updateContactPhoto(ContactPhoto contactPhoto)](#updateContactPhoto-com.aspose.email.ContactPhoto-) | 创建或更新联系人照片 |
### clearCalendar(String calendarId) {#clearCalendar-java.lang.String-}
```
public abstract void clearCalendar(String calendarId)
```


清除日历。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |

### createAccessRule(String calendarId, AccessControlRule role) {#createAccessRule-java.lang.String-com.aspose.email.AccessControlRule-}
```
public abstract AccessControlRule createAccessRule(String calendarId, AccessControlRule role)
```


创建访问规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| role | [AccessControlRule](../../com.aspose.email/accesscontrolrule) | 访问控制规则 |

**Returns:**
[AccessControlRule](../../com.aspose.email/accesscontrolrule) - Returns created access rule
### createAppointment(String calendarId, Appointment appointment) {#createAppointment-java.lang.String-com.aspose.email.Appointment-}
```
public abstract Appointment createAppointment(String calendarId, Appointment appointment)
```


创建约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| appointment | [Appointment](../../com.aspose.email/appointment) | 要创建的约会对象实例。 |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns the created appointment.
### createCalendar(Calendar calendar) {#createCalendar-com.aspose.email.Calendar-}
```
public abstract String createCalendar(Calendar calendar)
```


创建日历。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendar | [Calendar](../../com.aspose.email/calendar) | 要创建的日历对象实例。 |

**Returns:**
java.lang.String - 返回日历标识符
### createCalendar(Calendar calendar, boolean useColorRgbFormat) {#createCalendar-com.aspose.email.Calendar-boolean-}
```
public abstract String createCalendar(Calendar calendar, boolean useColorRgbFormat)
```


创建日历。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendar | [Calendar](../../com.aspose.email/calendar) | 要创建的日历对象实例。 |
| useColorRgbFormat | boolean | 指示是否使用颜色 RGB 格式。 |

**Returns:**
java.lang.String - 返回日历标识符
### createContact(Contact contact) {#createContact-com.aspose.email.Contact-}
```
public abstract String createContact(Contact contact)
```


为指定的电子邮件创建联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 待创建的 Contact。 |

**Returns:**
java.lang.String - 返回 contact uri
### createContact(Contact contact, String emailAddress) {#createContact-com.aspose.email.Contact-java.lang.String-}
```
public abstract String createContact(Contact contact, String emailAddress)
```


为指定的电子邮件创建联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 待创建的 Contact。 |
| emailAddress | java.lang.String | 电子邮件地址 |

**Returns:**
java.lang.String - 返回 contact uri
### createContactPhoto(Contact contact, byte[] imageData) {#createContactPhoto-com.aspose.email.Contact-byte---}
```
public abstract ContactPhoto createContactPhoto(Contact contact, byte[] imageData)
```


创建联系人照片

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 联系人照片 |
| imageData | byte[] | 图像数据 |

**Returns:**
[ContactPhoto](../../com.aspose.email/contactphoto)
### deleteAccessRule(String calendarId, String roleId) {#deleteAccessRule-java.lang.String-java.lang.String-}
```
public abstract void deleteAccessRule(String calendarId, String roleId)
```


删除访问规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| roleId | java.lang.String | 角色标识符。 |

### deleteAppointment(String calendarId, String appointmentId) {#deleteAppointment-java.lang.String-java.lang.String-}
```
public abstract void deleteAppointment(String calendarId, String appointmentId)
```


删除约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| appointmentId | java.lang.String | Appointment 标识符。 |

### deleteCalendar(String calendarId) {#deleteCalendar-java.lang.String-}
```
public abstract void deleteCalendar(String calendarId)
```


删除日历。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |

### deleteContact(String contactUri) {#deleteContact-java.lang.String-}
```
public abstract void deleteContact(String contactUri)
```


删除指定的联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactUri | java.lang.String | Contact uri |

### deleteContactPhoto(ContactPhoto contactPhoto) {#deleteContactPhoto-com.aspose.email.ContactPhoto-}
```
public abstract void deleteContactPhoto(ContactPhoto contactPhoto)
```


删除联系人照片

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactPhoto | [ContactPhoto](../../com.aspose.email/contactphoto) | 联系人照片 |

### fetchAccessRule(String calendarId, String roleId) {#fetchAccessRule-java.lang.String-java.lang.String-}
```
public abstract AccessControlRule fetchAccessRule(String calendarId, String roleId)
```


获取访问规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| roleId | java.lang.String | 角色标识符。 |

**Returns:**
[AccessControlRule](../../com.aspose.email/accesscontrolrule) - Returns fetched access rule
### fetchAppointment(String calendarId, String appointmentId) {#fetchAppointment-java.lang.String-java.lang.String-}
```
public abstract Appointment fetchAppointment(String calendarId, String appointmentId)
```


按标识符获取约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| appointmentId | java.lang.String | Appointment 标识符。 |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns fetched appointment.
### fetchCalendar(String calendarId) {#fetchCalendar-java.lang.String-}
```
public abstract ExtendedCalendar fetchCalendar(String calendarId)
```


按标识符获取日历。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |

**Returns:**
[ExtendedCalendar](../../com.aspose.email/extendedcalendar) - Returns fetched calendar.
### getAllContacts() {#getAllContacts--}
```
public abstract Contact[] getAllContacts()
```


获取所有联系人。

**Returns:**
com.aspose.email.Contact[] - Contacts 数组
### getAllGroups() {#getAllGroups--}
```
public abstract ContactGroupCollection getAllGroups()
```


获取所有联系人组。

**Returns:**
[ContactGroupCollection](../../com.aspose.email/contactgroupcollection) - Contact groups collection
### getColors() {#getColors--}
```
public abstract ColorsInfo getColors()
```


获取颜色信息

**Returns:**
[ColorsInfo](../../com.aspose.email/colorsinfo) - Returns color information
### getContact(Contact contact) {#getContact-com.aspose.email.Contact-}
```
public abstract Contact getContact(Contact contact)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 待刷新的 Contact |

**Returns:**
[Contact](../../com.aspose.email/contact) - [Contact](../../com.aspose.email/contact) object, that represents a contact of gmail
### getContact(String contactUri) {#getContact-java.lang.String-}
```
public abstract Contact getContact(String contactUri)
```


获取联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactUri | java.lang.String | String, 表示 contact 的 uri |

**Returns:**
[Contact](../../com.aspose.email/contact) - [Contact](../../com.aspose.email/contact) object, that represents a contact of gmail
### getContactsFromGroup(String groupId) {#getContactsFromGroup-java.lang.String-}
```
public abstract Contact[] getContactsFromGroup(String groupId)
```


获取属于指定组的联系人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| groupId | java.lang.String | string 表示 contact 的组 ID |

**Returns:**
com.aspose.email.Contact[] - Contacts 数组
### getFreebusyInfo(FreebusyQuery query) {#getFreebusyInfo-com.aspose.email.FreebusyQuery-}
```
public abstract FreebusyResponse getFreebusyInfo(FreebusyQuery query)
```


获取空闲/忙碌信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [FreebusyQuery](../../com.aspose.email/freebusyquery) | Query 获取空闲/忙碌信息 |

**Returns:**
[FreebusyResponse](../../com.aspose.email/freebusyresponse) - Returns free/busy information.
### getPhoto(ContactPhoto photo) {#getPhoto-com.aspose.email.ContactPhoto-}
```
public abstract ContactPhoto getPhoto(ContactPhoto photo)
```


获取联系人照片

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| photo | [ContactPhoto](../../com.aspose.email/contactphoto) | ContactPhoto 对象，带有标识符 |

**Returns:**
[ContactPhoto](../../com.aspose.email/contactphoto) - Returns a contact photo
### getPhoto(String photoUri) {#getPhoto-java.lang.String-}
```
public abstract ContactPhoto getPhoto(String photoUri)
```


获取联系人照片

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| photoUri | java.lang.String | 图像的 Uri。 |

**Returns:**
[ContactPhoto](../../com.aspose.email/contactphoto) - Returns a contact photo
### getSetting(String setting) {#getSetting-java.lang.String-}
```
public abstract String getSetting(String setting)
```


按名称获取设置

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 设置 | java.lang.String | 设置名称 |

**Returns:**
java.lang.String - 返回设置值
### getSettings() {#getSettings--}
```
public abstract System.Collections.Generic.Dictionary<String,String> getSettings()
```


获取设置字典

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,java.lang.String> - 返回设置字典
### importAppointment(String calendarId, Appointment appointment) {#importAppointment-java.lang.String-com.aspose.email.Appointment-}
```
public abstract Appointment importAppointment(String calendarId, Appointment appointment)
```


将约会导入日历

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| appointment | [Appointment](../../com.aspose.email/appointment) | 待导入的 appointment 对象实例 |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns the imported appointment.
### listAccessRules(String calendarId) {#listAccessRules-java.lang.String-}
```
public abstract AccessControlRule[] listAccessRules(String calendarId)
```


获取访问规则列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |

**Returns:**
com.aspose.email.AccessControlRule[] - 返回访问规则列表
### listAppointmentInstances(String calendarId, String appointmentId) {#listAppointmentInstances-java.lang.String-java.lang.String-}
```
public abstract Appointment[] listAppointmentInstances(String calendarId, String appointmentId)
```


获取日历的约会实例列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| appointmentId | java.lang.String | Appointment 标识符。 |

**Returns:**
com.aspose.email.Appointment[] - 返回日历的 appointment 实例列表
### listAppointments(String calendarId) {#listAppointments-java.lang.String-}
```
public abstract Appointment[] listAppointments(String calendarId)
```


获取日历的约会列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |

**Returns:**
com.aspose.email.Appointment[] - 返回日历的 appointment 列表
### listCalendars() {#listCalendars--}
```
public abstract ExtendedCalendar[] listCalendars()
```


获取日历数组。

**Returns:**
com.aspose.email.ExtendedCalendar[] - 返回日历数组。
### listCalendars(int minAccessRole, boolean showHidden) {#listCalendars-int-boolean-}
```
public abstract ExtendedCalendar[] listCalendars(int minAccessRole, boolean showHidden)
```


获取日历数组。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| minAccessRole | int | 已认证用户在日历上拥有的有效访问角色。 |
| showHidden | boolean | 显示隐藏的日历 |

**Returns:**
com.aspose.email.ExtendedCalendar[] - 返回日历数组。
### moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId) {#moveAppointment-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract Appointment moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId)
```


将约会移动到另一个日历。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceCalendarId | java.lang.String | 源日历的标识符。 |
| destinationCalendarId | java.lang.String | 目标日历的标识符。 |
| appointmentId | java.lang.String | Appointment 标识符。 |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns moved appointment.
### moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId, boolean sendNotifications) {#moveAppointment-java.lang.String-java.lang.String-java.lang.String-boolean-}
```
public abstract Appointment moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId, boolean sendNotifications)
```


将约会移动到另一个日历。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceCalendarId | java.lang.String | 源日历的标识符。 |
| destinationCalendarId | java.lang.String | 目标日历的标识符。 |
| appointmentId | java.lang.String | Appointment 标识符。 |
| sendNotifications | boolean | 指定是否应发送通知。 |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns moved appointment.
### updateAccessRule(String calendarId, AccessControlRule role) {#updateAccessRule-java.lang.String-com.aspose.email.AccessControlRule-}
```
public abstract AccessControlRule updateAccessRule(String calendarId, AccessControlRule role)
```


更新访问规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| role | [AccessControlRule](../../com.aspose.email/accesscontrolrule) | 访问控制规则 |

**Returns:**
[AccessControlRule](../../com.aspose.email/accesscontrolrule) - Returns updated access rule
### updateAppointment(String calendarId, Appointment appointment) {#updateAppointment-java.lang.String-com.aspose.email.Appointment-}
```
public abstract Appointment updateAppointment(String calendarId, Appointment appointment)
```


更新约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识符。 |
| appointment | [Appointment](../../com.aspose.email/appointment) | 要更新的约会对象实例。 |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns updated appointment.
### updateCalendar(Calendar calendar) {#updateCalendar-com.aspose.email.Calendar-}
```
public abstract void updateCalendar(Calendar calendar)
```


更新日历

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendar | [Calendar](../../com.aspose.email/calendar) | 要更新的日历对象实例。 |

### updateCalendar(Calendar calendar, boolean useColorRgbFormat) {#updateCalendar-com.aspose.email.Calendar-boolean-}
```
public abstract void updateCalendar(Calendar calendar, boolean useColorRgbFormat)
```


更新日历

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendar | [Calendar](../../com.aspose.email/calendar) | 要更新的日历对象实例。 |
| useColorRgbFormat | boolean | 指示是否使用颜色 RGB 格式。 |

### updateContact(Contact contact) {#updateContact-com.aspose.email.Contact-}
```
public abstract Contact updateContact(Contact contact)
```


更新联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 要更新的联系人。 |

**Returns:**
[Contact](../../com.aspose.email/contact)
### updateContactPhoto(ContactPhoto contactPhoto) {#updateContactPhoto-com.aspose.email.ContactPhoto-}
```
public abstract void updateContactPhoto(ContactPhoto contactPhoto)
```


创建或更新联系人照片

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactPhoto | [ContactPhoto](../../com.aspose.email/contactphoto) | 联系人照片 |

