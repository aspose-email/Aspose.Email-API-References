---
title: "MapiContact"
second_title: "Aspose.Email for Java API 参考"
description: "表示一个 MAPI 联系人项。"
type: docs
weight: 434
url: /zh/java/com.aspose.email/mapicontact/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MapiPropertyContainer](../../com.aspose.email/mapipropertycontainer), [com.aspose.email.MapiMessageItemBase](../../com.aspose.email/mapimessageitembase)
```
public final class MapiContact extends MapiMessageItemBase
```

表示一个 MAPI 联系人项。

此类作为 [MapiMessage](../../com.aspose.email/mapimessage) 的包装器，以简化从 MAPI 属性处理联系人信息的过程。它提供了更直观的接口，用于访问和操作 MAPI 消息中的联系人数据。

示例：

```

 // Load the MAPI message from a file
 MapiMessage msg = MapiMessage.load("contact.msg");

 // Check if the loaded message is a supported contact type
 if (msg.getSupportedType() == MapiItemType.Contact) {
     // Convert the MAPI message to a MapiContact object
     MapiContact mapiContact = (MapiContact) msg.toMapiMessageItem();

     // Display some contact info
     System.out.println(mapiContact.getNameInfo().getDisplayName());
     System.out.println(mapiContact.getElectronicAddresses().getEmail1().getEmailAddress());
 }
 
```
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [MapiContact()](#MapiContact--) | 初始化 [MapiContact](../../com.aspose.email/mapicontact) 类的新实例 |
| [MapiContact(String displayName, String electonicAddress)](#MapiContact-java.lang.String-java.lang.String-) | 初始化 [MapiContact](../../com.aspose.email/mapicontact) 类的新实例。 |
| [MapiContact(String displayName, String electonicAddress, String companyName)](#MapiContact-java.lang.String-java.lang.String-java.lang.String-) | 初始化 [MapiContact](../../com.aspose.email/mapicontact) 类的新实例。 |
| [MapiContact(String displayName, String electonicAddress, String companyName, String primaryTelephoneNumber)](#MapiContact-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 初始化 [MapiContact](../../com.aspose.email/mapicontact) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [createMapiNode(String key)](#createMapiNode-java.lang.String-) | 创建 mapi 节点。 |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fromVCard(InputStream stream)](#fromVCard-java.io.InputStream-) | 从包含 vCard 的指定流中读取 [MapiContact](../../com.aspose.email/mapicontact)。 |
| [fromVCard(InputStream stream, VCardLoadOptions options)](#fromVCard-java.io.InputStream-com.aspose.email.VCardLoadOptions-) | 从包含 vCard 的指定流中读取 [MapiContact](../../com.aspose.email/mapicontact)。 |
| [fromVCard(InputStream stream, Charset encoding)](#fromVCard-java.io.InputStream-java.nio.charset.Charset-) | 从包含 vCard 的指定流中读取 [MapiContact](../../com.aspose.email/mapicontact)。 |
| [fromVCard(String filePath)](#fromVCard-java.lang.String-) | 从指定的 vCard 文件中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。 |
| [fromVCard(String filePath, VCardLoadOptions options)](#fromVCard-java.lang.String-com.aspose.email.VCardLoadOptions-) | 从指定的 vCard 文件中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。 |
| [fromVCard(String filePath, Charset encoding)](#fromVCard-java.lang.String-java.nio.charset.Charset-) | 从指定的 vCard 文件中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。 |
| [getAttachments()](#getAttachments--) | 获取消息中的附件。 |
| [getBilling()](#getBilling--) | 包含与项目关联的计费信息。 |
| [getBody()](#getBody--) | 获取消息文本。 |
| [getBodyHtml()](#getBodyHtml--) | 获取消息的 BodyRtf (\\#getBodyRtf.getBodyRtf/\\#setBodyRtf(String).setBodyRtf(String))，如果存在则转换为 HTML，否则返回空字符串。 |
| [getBodyRtf()](#getBodyRtf--) | 获取或设置 RTF 格式的消息文本。 |
| [getBodyType()](#getBodyType--) | 获取正文的类型。 |
| [getCategories()](#getCategories--) | 包含消息对象的关键字或类别。 |
| [getClass()](#getClass--) |  |
| [getCodePage()](#getCodePage--) | 获取代码页。 |
| [getCompanies()](#getCompanies--) | 包含与项目关联的公司的名称。 |
| [getElectronicAddresses()](#getElectronicAddresses--) | 指定最多三个不同电子邮件地址和三个不同传真地址的属性。 |
| [getEvents()](#getEvents--) | 指定与联系人关联的事件 |
| [getItemId()](#getItemId--) | 该项 ID 用于服务器。 |
| [getMessageClass()](#getMessageClass--) | 获取区分大小写的字符串，用于标识发送者定义的邮件类，例如 IPM.Note。 |
| [getMileage()](#getMileage--) | 包含与项关联的里程信息。 |
| [getNameInfo()](#getNameInfo--) | 这些属性用于指定联系人所代表的人的姓名 |
| [getNamedProperties()](#getNamedProperties--) | 获取消息的命名属性。 |
| [getNamedPropertyMapping()](#getNamedPropertyMapping--) | 获取命名属性映射。 |
| [getOtherFields()](#getOtherFields--) | 指定联系人的其他字段。 |
| [getPersonalInfo()](#getPersonalInfo--) | 指定其他附加的联系人信息 |
| [getPhoto()](#getPhoto--) | 包含联系人照片[MapiContactPhoto](../../com.aspose.email/mapicontactphoto)。 |
| [getPhysicalAddresses()](#getPhysicalAddresses--) | 指定三个实体地址：Home Address、Work Address 和 Other Address。 |
| [getProfessionalInfo()](#getProfessionalInfo--) | 这些属性用于存储联系人所代表的人的职业细节 |
| [getProperties()](#getProperties--) | 获取属性集合。 |
| [getProperty(PropertyDescriptor pd)](#getProperty-com.aspose.email.PropertyDescriptor-) | 通过属性描述符获取 MAPI 属性。 |
| [getPropertyBoolean(long tag)](#getPropertyBoolean-long-) | 以 Boolean 类型获取由标签指定的属性值。 |
| [getPropertyBytes(long tag)](#getPropertyBytes-long-) | 获取由标签指定的属性的字符串值。 |
| [getPropertyDateTime(long key)](#getPropertyDateTime-long-) | 以 DateTime 类型获取由标签指定的属性值。 |
| [getPropertyInt32(long tag)](#getPropertyInt32-long-) | 获取由标签指定的属性的 int32 值。 |
| [getPropertyLong(long tag)](#getPropertyLong-long-) | 以 Long（int64）类型获取由标签指定的属性值。 |
| [getPropertyShort(long tag)](#getPropertyShort-long-) | 以 Short 类型获取由标签指定的属性值。 |
| [getPropertyStream()](#getPropertyStream--) | 获取属性流。 |
| [getPropertyString(long tag)](#getPropertyString-long-) | 获取由标签指定的属性的字符串值。 |
| [getPropertyString(long tag, int codepage)](#getPropertyString-long-int-) | 获取由标签指定的属性的字符串值。 |
| [getRecipients()](#getRecipients--) | 获取消息的收件人。 |
| [getSensitivity()](#getSensitivity--) | 获取敏感度。 |
| [getSubStorages()](#getSubStorages--) | 获取子存储。 |
| [getSubject()](#getSubject--) | 获取或设置消息的主题。 |
| [getSubjectPrefix()](#getSubjectPrefix--) | 获取主题前缀，通常指示对消息的某些操作，例如转发的 "FW: "。 |
| [getSupportedType()](#getSupportedType--) | 获取支持的项目类型。 |
| [getTelephones()](#getTelephones--) | 为联系人指定电话号码。 |
| [getUnderlyingMessage()](#getUnderlyingMessage--) | 检索底层的 MapiMessage 对象。 |
| [hashCode()](#hashCode--) |  |
| [isStoreUnicodeOk()](#isStoreUnicodeOk--) | 确定字符串属性是否为 Unicode 编码。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeProperty(long tag)](#removeProperty-long-) | 提供正确地从所有集合中删除属性。 |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | 将此 [MapiContact](../../com.aspose.email/mapicontact) 以 vCard 格式保存到给定的流中。 |
| [save(OutputStream stream, ContactSaveOptions saveOptions)](#save-java.io.OutputStream-com.aspose.email.ContactSaveOptions-) | 使用指定的保存选项将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到给定的流中。 |
| [save(OutputStream stream, int saveFormat)](#save-java.io.OutputStream-int-) | 使用默认选项将此 [MapiContact](../../com.aspose.email/mapicontact) 以某种格式保存到给定的流中。 |
| [save(String filePath)](#save-java.lang.String-) | 使用默认选项将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到 vCard 文件中。 |
| [save(String filePath, ContactSaveOptions saveOptions)](#save-java.lang.String-com.aspose.email.ContactSaveOptions-) | 使用指定的保存选项将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到文件中。 |
| [save(String filePath, int saveFormat)](#save-java.lang.String-int-) | 使用默认选项将此 [MapiContact](../../com.aspose.email/mapicontact) 以某种格式保存到指定的文件中。 |
| [setBilling(String value)](#setBilling-java.lang.String-) | 包含与项目关联的计费信息。 |
| [setBody(String value)](#setBody-java.lang.String-) | 获取消息文本。 |
| [setBodyContent(String content, int contentType)](#setBodyContent-java.lang.String-int-) | 设置正文的内容。 |
| [setBodyContent(String content, int contentType, boolean compression)](#setBodyContent-java.lang.String-int-boolean-) | 设置正文的内容。 |
| [setBodyRtf(String value)](#setBodyRtf-java.lang.String-) | 获取或设置 RTF 格式的消息文本。 |
| [setBodyRtf(String value, boolean compression)](#setBodyRtf-java.lang.String-boolean-) | 获取或设置 RTF 格式的消息文本。 |
| [setCategories(String[] value)](#setCategories-java.lang.String---) | 包含消息对象的关键字或类别。 |
| [setCompanies(String[] value)](#setCompanies-java.lang.String---) | 包含与项目关联的公司的名称。 |
| [setElectronicAddresses(MapiContactElectronicAddressPropertySet value)](#setElectronicAddresses-com.aspose.email.MapiContactElectronicAddressPropertySet-) | 指定最多三个不同电子邮件地址和三个不同传真地址的属性。 |
| [setEvents(MapiContactEventPropertySet value)](#setEvents-com.aspose.email.MapiContactEventPropertySet-) | 指定与联系人关联的事件 |
| [setMessageClass(String value)](#setMessageClass-java.lang.String-) | 获取区分大小写的字符串，用于标识发送者定义的邮件类，例如 IPM.Note。 |
| [setMessageFlags(long flags)](#setMessageFlags-long-) | 设置消息标志。 |
| [setMileage(String value)](#setMileage-java.lang.String-) | 包含与项关联的里程信息。 |
| [setNameInfo(MapiContactNamePropertySet value)](#setNameInfo-com.aspose.email.MapiContactNamePropertySet-) | 这些属性用于指定联系人所代表的人的姓名 |
| [setNamedPropertyMapping(MapiNamedPropertyMappingStorage value)](#setNamedPropertyMapping-com.aspose.email.MapiNamedPropertyMappingStorage-) | 设置已命名属性的映射。 |
| [setOtherFields(MapiContactOtherPropertySet value)](#setOtherFields-com.aspose.email.MapiContactOtherPropertySet-) | 指定联系人的其他字段。 |
| [setPersonalInfo(MapiContactPersonalInfoPropertySet value)](#setPersonalInfo-com.aspose.email.MapiContactPersonalInfoPropertySet-) | 指定其他附加的联系人信息 |
| [setPhoto(MapiContactPhoto value)](#setPhoto-com.aspose.email.MapiContactPhoto-) | 包含联系人照片[MapiContactPhoto](../../com.aspose.email/mapicontactphoto)。 |
| [setPhysicalAddresses(MapiContactPhysicalAddressPropertySet value)](#setPhysicalAddresses-com.aspose.email.MapiContactPhysicalAddressPropertySet-) | 指定三个实体地址：Home Address、Work Address 和 Other Address。 |
| [setProfessionalInfo(MapiContactProfessionalPropertySet value)](#setProfessionalInfo-com.aspose.email.MapiContactProfessionalPropertySet-) | 这些属性用于存储联系人所代表的人的职业细节 |
| [setProperty(MapiProperty value)](#setProperty-com.aspose.email.MapiProperty-) | 设置属性。 |
| [setProperty(PropertyDescriptor pd, Object value)](#setProperty-com.aspose.email.PropertyDescriptor-java.lang.Object-) | 设置 MAPI 属性。 |
| [setRecipients(MapiRecipientCollection value)](#setRecipients-com.aspose.email.MapiRecipientCollection-) | 获取消息的收件人。 |
| [setSensitivity(int value)](#setSensitivity-int-) | 获取敏感度。 |
| [setSubject(String value)](#setSubject-java.lang.String-) | 获取或设置消息的主题。 |
| [setTelephones(MapiContactTelephonePropertySet value)](#setTelephones-com.aspose.email.MapiContactTelephonePropertySet-) | 为联系人指定电话号码。 |
| [toString()](#toString--) |  |
| [tryGetPropertyData(long tag)](#tryGetPropertyData-long-) | 尝试使用指定的标签键获取属性数据。 |
| [tryGetPropertyDateTime(long tag, Date[] value)](#tryGetPropertyDateTime-long-java.util.Date---) | 获取指定属性的值，类型为 DateTime。 |
| [tryGetPropertyInt32(long tag, int[] value)](#tryGetPropertyInt32-long-int---) | 获取指定属性的值，类型为 Int32。 |
| [tryGetPropertyLong(long tag, long[] value)](#tryGetPropertyLong-long-long---) | 获取指定属性的值，类型为 Long。 |
| [tryGetPropertyString(long tag)](#tryGetPropertyString-long-) | 尝试使用指定标签获取属性数据为字符串。 |
| [tryGetPropertyString(long tag, int codepage)](#tryGetPropertyString-long-int-) | 尝试使用指定标签和代码页获取属性数据为字符串。 |
| [tryGetPropertyString(long tag, String[] value)](#tryGetPropertyString-long-java.lang.String---) | 获取指定属性的值，类型为 String。 |
| [tryGetPropertyString(long tag, String[] value, int codepage)](#tryGetPropertyString-long-java.lang.String---int-) | 获取指定属性的值，类型为 String。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MapiContact() {#MapiContact--}
```
public MapiContact()
```


初始化 [MapiContact](../../com.aspose.email/mapicontact) 类的新实例

### MapiContact(String displayName, String electonicAddress) {#MapiContact-java.lang.String-java.lang.String-}
```
public MapiContact(String displayName, String electonicAddress)
```


初始化 [MapiContact](../../com.aspose.email/mapicontact) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| displayName | java.lang.String | 显示名称。 |
| electonicAddress | java.lang.String | 该电子地址。 |

### MapiContact(String displayName, String electonicAddress, String companyName) {#MapiContact-java.lang.String-java.lang.String-java.lang.String-}
```
public MapiContact(String displayName, String electonicAddress, String companyName)
```


初始化 [MapiContact](../../com.aspose.email/mapicontact) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| displayName | java.lang.String | 显示名称。 |
| electonicAddress | java.lang.String | 该电子地址。 |
| companyName | java.lang.String | 公司的名称。 |

### MapiContact(String displayName, String electonicAddress, String companyName, String primaryTelephoneNumber) {#MapiContact-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public MapiContact(String displayName, String electonicAddress, String companyName, String primaryTelephoneNumber)
```


初始化 [MapiContact](../../com.aspose.email/mapicontact) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| displayName | java.lang.String | 显示名称。 |
| electonicAddress | java.lang.String | 该电子地址。 |
| companyName | java.lang.String | 公司的名称。 |
| primaryTelephoneNumber | java.lang.String | 电话号码。 |

### close() {#close--}
```
public void close()
```




### createMapiNode(String key) {#createMapiNode-java.lang.String-}
```
public IMapiNode createMapiNode(String key)
```


创建 mapi 节点。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 键 | java.lang.String | 节点键。 |

**Returns:**
com.aspose.email.IMapiNode - IMapiNode 接口。
### dispose() {#dispose--}
```
public void dispose()
```


执行应用程序定义的任务，以释放、释放或重置非托管资源。

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### fromVCard(InputStream stream) {#fromVCard-java.io.InputStream-}
```
public static MapiContact fromVCard(InputStream stream)
```


从包含 vCard 的指定流中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 用于读取的流 |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - A read [MapiContact](../../com.aspose.email/mapicontact)
### fromVCard(InputStream stream, VCardLoadOptions options) {#fromVCard-java.io.InputStream-com.aspose.email.VCardLoadOptions-}
```
public static MapiContact fromVCard(InputStream stream, VCardLoadOptions options)
```


从包含 vCard 的指定流中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 用于读取的流 |
| options | [VCardLoadOptions](../../com.aspose.email/vcardloadoptions) | 加载 VCardContact 时的其他选项 |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - A read [MapiContact](../../com.aspose.email/mapicontact)
### fromVCard(InputStream stream, Charset encoding) {#fromVCard-java.io.InputStream-java.nio.charset.Charset-}
```
public static MapiContact fromVCard(InputStream stream, Charset encoding)
```


从包含 vCard 的指定流中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 用于读取的流 |
| 编码 | java.nio.charset.Charset | 流数据编码 |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - A read [MapiContact](../../com.aspose.email/mapicontact)
### fromVCard(String filePath) {#fromVCard-java.lang.String-}
```
public static MapiContact fromVCard(String filePath)
```


从指定的 vCard 文件中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | 要读取的文件名 |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - A read [MapiContact](../../com.aspose.email/mapicontact)
### fromVCard(String filePath, VCardLoadOptions options) {#fromVCard-java.lang.String-com.aspose.email.VCardLoadOptions-}
```
public static MapiContact fromVCard(String filePath, VCardLoadOptions options)
```


从指定的 vCard 文件中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | 要读取的文件名 |
| options | [VCardLoadOptions](../../com.aspose.email/vcardloadoptions) | 加载 VCardContact 时的其他选项 |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - A read [MapiContact](../../com.aspose.email/mapicontact)
### fromVCard(String filePath, Charset encoding) {#fromVCard-java.lang.String-java.nio.charset.Charset-}
```
public static MapiContact fromVCard(String filePath, Charset encoding)
```


从指定的 vCard 文件中读取 [MapiContact](../../com.aspose.email/mapicontact)。支持的 vCard 版本为 2.1 和 3.0。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | 要读取的文件名 |
| 编码 | java.nio.charset.Charset | 文件数据编码 |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - A read [MapiContact](../../com.aspose.email/mapicontact)
### getAttachments() {#getAttachments--}
```
public final MapiAttachmentCollection getAttachments()
```


获取消息中的附件。

值：附件集合。

**Returns:**
[MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection)
### getBilling() {#getBilling--}
```
public final String getBilling()
```


包含与项目关联的计费信息。

**Returns:**
java.lang.String
### getBody() {#getBody--}
```
public String getBody()
```


获取消息文本。

值：表示邮件正文的字符串。

**Returns:**
java.lang.String
### getBodyHtml() {#getBodyHtml--}
```
public final String getBodyHtml()
```


获取消息的 BodyRtf (\\#getBodyRtf.getBodyRtf/\\#setBodyRtf(String).setBodyRtf(String))，如果存在则转换为 HTML，否则返回空字符串。

**Returns:**
java.lang.String
### getBodyRtf() {#getBodyRtf--}
```
public final String getBodyRtf()
```


获取或设置 RTF 格式的消息文本。

值：表示邮件正文 RTF 的字符串。

--------------------

设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值会被更新。被设置的字符串值必须为 RTF 格式。因此，如果需要以 HTML 格式设置值，必须先根据 RTF 扩展规范将该值编码为 RTF。要快速以 HTML 或纯文本格式设置邮件正文内容，请使用 SetBodyContent 方法。设置 null 值或空字符串时，BodyRtf 和 Body 属性的值会被设为 null。

**Returns:**
java.lang.String
### getBodyType() {#getBodyType--}
```
public final int getBodyType()
```


获取正文的类型。

值：正文的类型。

**Returns:**
int
### getCategories() {#getCategories--}
```
public final String[] getCategories()
```


包含消息对象的关键字或类别。

**Returns:**
java.lang.String[]
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCodePage() {#getCodePage--}
```
public int getCodePage()
```


获取代码页。

值：代码页。

**Returns:**
int
### getCompanies() {#getCompanies--}
```
public final String[] getCompanies()
```


包含与项目关联的公司的名称。

**Returns:**
java.lang.String[]
### getElectronicAddresses() {#getElectronicAddresses--}
```
public final MapiContactElectronicAddressPropertySet getElectronicAddresses()
```


指定最多三个不同电子邮件地址和三个不同传真地址的属性。

**Returns:**
[MapiContactElectronicAddressPropertySet](../../com.aspose.email/mapicontactelectronicaddresspropertyset)
### getEvents() {#getEvents--}
```
public final MapiContactEventPropertySet getEvents()
```


指定与联系人关联的事件

**Returns:**
[MapiContactEventPropertySet](../../com.aspose.email/mapicontacteventpropertyset)
### getItemId() {#getItemId--}
```
public String getItemId()
```


该项 ID 用于服务器。

**Returns:**
java.lang.String
### getMessageClass() {#getMessageClass--}
```
public final String getMessageClass()
```


获取区分大小写的字符串，用于标识发送者定义的消息类，例如 IPM.Note。消息类指定消息的类型、用途或内容。

值：表示消息类的字符串。

**Returns:**
java.lang.String
### getMileage() {#getMileage--}
```
public final String getMileage()
```


包含与项关联的里程信息。

**Returns:**
java.lang.String
### getNameInfo() {#getNameInfo--}
```
public final MapiContactNamePropertySet getNameInfo()
```


这些属性用于指定联系人所代表的人的姓名

**Returns:**
[MapiContactNamePropertySet](../../com.aspose.email/mapicontactnamepropertyset)
### getNamedProperties() {#getNamedProperties--}
```
public final MapiPropertyCollection getNamedProperties()
```


获取消息的命名属性。

值：已命名属性的集合。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getNamedPropertyMapping() {#getNamedPropertyMapping--}
```
public final MapiNamedPropertyMappingStorage getNamedPropertyMapping()
```


获取命名属性映射。

值：已命名属性映射。

**Returns:**
[MapiNamedPropertyMappingStorage](../../com.aspose.email/mapinamedpropertymappingstorage)
### getOtherFields() {#getOtherFields--}
```
public final MapiContactOtherPropertySet getOtherFields()
```


指定联系人的其他字段。

**Returns:**
[MapiContactOtherPropertySet](../../com.aspose.email/mapicontactotherpropertyset)
### getPersonalInfo() {#getPersonalInfo--}
```
public final MapiContactPersonalInfoPropertySet getPersonalInfo()
```


指定其他附加的联系人信息

**Returns:**
[MapiContactPersonalInfoPropertySet](../../com.aspose.email/mapicontactpersonalinfopropertyset)
### getPhoto() {#getPhoto--}
```
public final MapiContactPhoto getPhoto()
```


包含联系人照片[MapiContactPhoto](../../com.aspose.email/mapicontactphoto)。

**Returns:**
[MapiContactPhoto](../../com.aspose.email/mapicontactphoto)
### getPhysicalAddresses() {#getPhysicalAddresses--}
```
public final MapiContactPhysicalAddressPropertySet getPhysicalAddresses()
```


指定三个实际地址：家庭地址、工作地址和其他地址。可以将其中一个地址标记为邮寄地址。

**Returns:**
[MapiContactPhysicalAddressPropertySet](../../com.aspose.email/mapicontactphysicaladdresspropertyset)
### getProfessionalInfo() {#getProfessionalInfo--}
```
public final MapiContactProfessionalPropertySet getProfessionalInfo()
```


这些属性用于存储联系人所代表的人的职业细节

**Returns:**
[MapiContactProfessionalPropertySet](../../com.aspose.email/mapicontactprofessionalpropertyset)
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


获取属性集合。

值：属性。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getProperty(PropertyDescriptor pd) {#getProperty-com.aspose.email.PropertyDescriptor-}
```
public MapiProperty getProperty(PropertyDescriptor pd)
```


通过属性描述符获取 MAPI 属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pd | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 已查找属性的属性描述符 |

**Returns:**
[MapiProperty](../../com.aspose.email/mapiproperty) - Mapi property if it is found, otherwise null.
### getPropertyBoolean(long tag) {#getPropertyBoolean-long-}
```
public final Boolean getPropertyBoolean(long tag)
```


以 Boolean 类型获取由标签指定的属性值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.Boolean - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyBytes(long tag) {#getPropertyBytes-long-}
```
public final byte[] getPropertyBytes(long tag)
```


获取由标签指定的属性的字符串值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
byte[] - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyDateTime(long key) {#getPropertyDateTime-long-}
```
public final Date getPropertyDateTime(long key)
```


以 DateTime 类型获取由标签指定的属性值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 键 | long | MAPI 属性标签。 |

**Returns:**
java.util.Date - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyInt32(long tag) {#getPropertyInt32-long-}
```
public final Integer getPropertyInt32(long tag)
```


获取由标签指定的属性的 int32 值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.Integer - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyLong(long tag) {#getPropertyLong-long-}
```
public final Long getPropertyLong(long tag)
```


以 Long（int64）类型获取由标签指定的属性值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.Long - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyShort(long tag) {#getPropertyShort-long-}
```
public final Short getPropertyShort(long tag)
```


以 Short 类型获取由标签指定的属性值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.Short - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyStream() {#getPropertyStream--}
```
public final MapiPropertyStream getPropertyStream()
```


获取属性流。

值：属性流。

**Returns:**
[MapiPropertyStream](../../com.aspose.email/mapipropertystream)
### getPropertyString(long tag) {#getPropertyString-long-}
```
public final String getPropertyString(long tag)
```


获取由标签指定的属性的字符串值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.String - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyString(long tag, int codepage) {#getPropertyString-long-int-}
```
public final String getPropertyString(long tag, int codepage)
```


获取由标签指定的属性的字符串值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| 代码页 | int | 用于获取字符串值的指定代码页。 |

**Returns:**
java.lang.String - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getRecipients() {#getRecipients--}
```
public final MapiRecipientCollection getRecipients()
```


获取消息的收件人。

值：收件人集合。

**Returns:**
[MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection)
### getSensitivity() {#getSensitivity--}
```
public final int getSensitivity()
```


获取敏感度。

值：敏感度。

**Returns:**
int
### getSubStorages() {#getSubStorages--}
```
public final MapiPropertyCollection getSubStorages()
```


获取子存储。

值：子存储。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getSubject() {#getSubject--}
```
public final String getSubject()
```


获取或设置消息的主题。

值：表示邮件主题的字符串。

--------------------

设置值时，SubjectPrefix（PR\_SUBJECT\_PREFIX）和 NormalizedSubject（PR\_NORMALIZED\_SUBJECT）属性的值也会被更新。如果 Subject 没有前缀，SubjectPrefix 属性的值将设为 null。设置 null 值或空字符串时，Subject、SubjectPrefix、NormalizedSubject 属性的值都将设为 null。

**Returns:**
java.lang.String
### getSubjectPrefix() {#getSubjectPrefix--}
```
public final String getSubjectPrefix()
```


获取主题前缀，通常指示对消息的某些操作，例如转发的 "FW: "。

值：表示主题前缀的字符串。

**Returns:**
java.lang.String
### getSupportedType() {#getSupportedType--}
```
public final int getSupportedType()
```


获取支持的项目类型。

值： [MapiItemType](../../com.aspose.email/mapiitemtype)。

**Returns:**
int
### getTelephones() {#getTelephones--}
```
public final MapiContactTelephonePropertySet getTelephones()
```


为联系人指定电话号码。

**Returns:**
[MapiContactTelephonePropertySet](../../com.aspose.email/mapicontacttelephonepropertyset)
### getUnderlyingMessage() {#getUnderlyingMessage--}
```
public final MapiMessage getUnderlyingMessage()
```


检索底层的 MapiMessage 对象。

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - The [MapiMessage](../../com.aspose.email/mapimessage) object.

检索来自 MapiContact 对象的底层 MAPI 消息并打印其消息类。

```

 // Retrieve the underlying MAPI message from the MapiContact object
 MapiMessage msg = mapiContact.getUnderlyingMessage();

 // Print out the message class of the MAPI message
 // Will output "IPM.Contact"
 System.out.println(msg.getMessageClass());
 
```
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isStoreUnicodeOk() {#isStoreUnicodeOk--}
```
public final boolean isStoreUnicodeOk()
```


确定字符串属性是否为 Unicode 编码。

**Returns:**
boolean - 如果字符串属性为 Unicode 编码，则为 True。
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### removeProperty(long tag) {#removeProperty-long-}
```
public final void removeProperty(long tag)
```


提供正确地从所有集合中删除属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MapiProperty 的标签。 |

### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public final void save(OutputStream stream)
```


将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到给定的流中，使用 vCard 格式。支持的 vCard 版本为 2.1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.OutputStream | 用于保存的流 |

### save(OutputStream stream, ContactSaveOptions saveOptions) {#save-java.io.OutputStream-com.aspose.email.ContactSaveOptions-}
```
public final void save(OutputStream stream, ContactSaveOptions saveOptions)
```


将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到给定的流中，使用指定的保存选项。支持的保存选项为 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions)。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.OutputStream | 用于保存的流 |
| saveOptions | [ContactSaveOptions](../../com.aspose.email/contactsaveoptions) | 保存选项 |

### save(OutputStream stream, int saveFormat) {#save-java.io.OutputStream-int-}
```
public final void save(OutputStream stream, int saveFormat)
```


将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到给定的流中，使用默认选项的格式。支持的保存格式为 vCard。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.OutputStream | 用于保存的流 |
| saveFormat | int | 保存格式 |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到 vCard 文件中，使用默认选项。支持的 vCard 版本为 2.1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | vCard 文件名 |

### save(String filePath, ContactSaveOptions saveOptions) {#save-java.lang.String-com.aspose.email.ContactSaveOptions-}
```
public final void save(String filePath, ContactSaveOptions saveOptions)
```


将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到文件中，使用指定的保存选项。支持的保存选项为 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions)。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | vCard 文件名 |
| saveOptions | [ContactSaveOptions](../../com.aspose.email/contactsaveoptions) | 保存选项 |

### save(String filePath, int saveFormat) {#save-java.lang.String-int-}
```
public final void save(String filePath, int saveFormat)
```


将此 [MapiContact](../../com.aspose.email/mapicontact) 保存到指定的文件中，使用默认选项的格式。支持的保存格式为 vCard。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | vCard 文件名 |
| saveFormat | int | 保存格式 |

### setBilling(String value) {#setBilling-java.lang.String-}
```
public final void setBilling(String value)
```


包含与项目关联的计费信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setBody(String value) {#setBody-java.lang.String-}
```
public void setBody(String value)
```


获取消息文本。

值：表示邮件正文的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setBodyContent(String content, int contentType) {#setBodyContent-java.lang.String-int-}
```
public void setBodyContent(String content, int contentType)
```


设置正文的内容。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| content | java.lang.String | 内容。 |
|  | contentType | int | 内容的类型。 |

--------------------

它用于在 RTF、HTML 或纯文本格式中设置正文消息的内容。设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值也会被更新。注意，在设置 HTML 格式的值后，BodyRtf 属性返回在 RTF 中编码的值。 |

### setBodyContent(String content, int contentType, boolean compression) {#setBodyContent-java.lang.String-int-boolean-}
```
public void setBodyContent(String content, int contentType, boolean compression)
```


设置正文的内容。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| content | java.lang.String | 内容。 |
| contentType | int | 内容的类型。 |
|  | 压缩 | boolean | 指定内容应被压缩。 |

--------------------

它用于在 RTF、HTML 或纯文本格式中设置正文消息的内容。设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值也会被更新。注意，在设置 HTML 格式的值后，BodyRtf 属性返回在 RTF 中编码的值。 |

### setBodyRtf(String value) {#setBodyRtf-java.lang.String-}
```
public final void setBodyRtf(String value)
```


获取或设置 RTF 格式的消息文本。

值：表示邮件正文 RTF 的字符串。

--------------------

设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值会被更新。被设置的字符串值必须为 RTF 格式。因此，如果需要以 HTML 格式设置值，必须先根据 RTF 扩展规范将该值编码为 RTF。要快速以 HTML 或纯文本格式设置邮件正文内容，请使用 SetBodyContent 方法。设置 null 值或空字符串时，BodyRtf 和 Body 属性的值会被设为 null。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setBodyRtf(String value, boolean compression) {#setBodyRtf-java.lang.String-boolean-}
```
public final void setBodyRtf(String value, boolean compression)
```


获取或设置 RTF 格式的消息文本。

值：表示邮件正文 RTF 的字符串。

--------------------

设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值会被更新。被设置的字符串值必须为 RTF 格式。因此，如果需要以 HTML 格式设置值，必须先根据 RTF 扩展规范将该值编码为 RTF。要快速以 HTML 或纯文本格式设置邮件正文内容，请使用 SetBodyContent 方法。设置 null 值或空字符串时，BodyRtf 和 Body 属性的值会被设为 null。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |
| 压缩 | boolean | 指定内容应被压缩。 |

### setCategories(String[] value) {#setCategories-java.lang.String---}
```
public final void setCategories(String[] value)
```


包含消息对象的关键字或类别。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String[] |  |

### setCompanies(String[] value) {#setCompanies-java.lang.String---}
```
public final void setCompanies(String[] value)
```


包含与项目关联的公司的名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String[] |  |

### setElectronicAddresses(MapiContactElectronicAddressPropertySet value) {#setElectronicAddresses-com.aspose.email.MapiContactElectronicAddressPropertySet-}
```
public final void setElectronicAddresses(MapiContactElectronicAddressPropertySet value)
```


指定最多三个不同电子邮件地址和三个不同传真地址的属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactElectronicAddressPropertySet](../../com.aspose.email/mapicontactelectronicaddresspropertyset) |  |

### setEvents(MapiContactEventPropertySet value) {#setEvents-com.aspose.email.MapiContactEventPropertySet-}
```
public final void setEvents(MapiContactEventPropertySet value)
```


指定与联系人关联的事件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactEventPropertySet](../../com.aspose.email/mapicontacteventpropertyset) |  |

### setMessageClass(String value) {#setMessageClass-java.lang.String-}
```
public final void setMessageClass(String value)
```


获取区分大小写的字符串，用于标识发送者定义的消息类，例如 IPM.Note。消息类指定消息的类型、用途或内容。

值：表示消息类的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setMessageFlags(long flags) {#setMessageFlags-long-}
```
public final void setMessageFlags(long flags)
```


设置消息标志。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 标志 | long | 消息标志。 |

### setMileage(String value) {#setMileage-java.lang.String-}
```
public final void setMileage(String value)
```


包含与项关联的里程信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setNameInfo(MapiContactNamePropertySet value) {#setNameInfo-com.aspose.email.MapiContactNamePropertySet-}
```
public final void setNameInfo(MapiContactNamePropertySet value)
```


这些属性用于指定联系人所代表的人的姓名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactNamePropertySet](../../com.aspose.email/mapicontactnamepropertyset) |  |

### setNamedPropertyMapping(MapiNamedPropertyMappingStorage value) {#setNamedPropertyMapping-com.aspose.email.MapiNamedPropertyMappingStorage-}
```
public final void setNamedPropertyMapping(MapiNamedPropertyMappingStorage value)
```


设置已命名属性的映射。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiNamedPropertyMappingStorage](../../com.aspose.email/mapinamedpropertymappingstorage) | MapiNamedPropertyMappingStorage。 |

### setOtherFields(MapiContactOtherPropertySet value) {#setOtherFields-com.aspose.email.MapiContactOtherPropertySet-}
```
public final void setOtherFields(MapiContactOtherPropertySet value)
```


指定联系人的其他字段。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactOtherPropertySet](../../com.aspose.email/mapicontactotherpropertyset) |  |

### setPersonalInfo(MapiContactPersonalInfoPropertySet value) {#setPersonalInfo-com.aspose.email.MapiContactPersonalInfoPropertySet-}
```
public final void setPersonalInfo(MapiContactPersonalInfoPropertySet value)
```


指定其他附加的联系人信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactPersonalInfoPropertySet](../../com.aspose.email/mapicontactpersonalinfopropertyset) |  |

### setPhoto(MapiContactPhoto value) {#setPhoto-com.aspose.email.MapiContactPhoto-}
```
public final void setPhoto(MapiContactPhoto value)
```


包含联系人照片[MapiContactPhoto](../../com.aspose.email/mapicontactphoto)。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactPhoto](../../com.aspose.email/mapicontactphoto) |  |

### setPhysicalAddresses(MapiContactPhysicalAddressPropertySet value) {#setPhysicalAddresses-com.aspose.email.MapiContactPhysicalAddressPropertySet-}
```
public final void setPhysicalAddresses(MapiContactPhysicalAddressPropertySet value)
```


指定三个实际地址：家庭地址、工作地址和其他地址。可以将其中一个地址标记为邮寄地址。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactPhysicalAddressPropertySet](../../com.aspose.email/mapicontactphysicaladdresspropertyset) |  |

### setProfessionalInfo(MapiContactProfessionalPropertySet value) {#setProfessionalInfo-com.aspose.email.MapiContactProfessionalPropertySet-}
```
public final void setProfessionalInfo(MapiContactProfessionalPropertySet value)
```


这些属性用于存储联系人所代表的人的职业细节

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactProfessionalPropertySet](../../com.aspose.email/mapicontactprofessionalpropertyset) |  |

### setProperty(MapiProperty value) {#setProperty-com.aspose.email.MapiProperty-}
```
public void setProperty(MapiProperty value)
```


设置属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiProperty](../../com.aspose.email/mapiproperty) | 属性。 |

### setProperty(PropertyDescriptor pd, Object value) {#setProperty-com.aspose.email.PropertyDescriptor-java.lang.Object-}
```
public void setProperty(PropertyDescriptor pd, Object value)
```


设置 MAPI 属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pd | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 属性描述符。 |
| value | java.lang.Object | 属性数据。 |

### setRecipients(MapiRecipientCollection value) {#setRecipients-com.aspose.email.MapiRecipientCollection-}
```
public final void setRecipients(MapiRecipientCollection value)
```


获取消息的收件人。

值：收件人集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) |  |

### setSensitivity(int value) {#setSensitivity-int-}
```
public final void setSensitivity(int value)
```


获取敏感度。

值：敏感度。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public final void setSubject(String value)
```


获取或设置消息的主题。

值：表示邮件主题的字符串。

--------------------

设置值时，SubjectPrefix（PR\_SUBJECT\_PREFIX）和 NormalizedSubject（PR\_NORMALIZED\_SUBJECT）属性的值也会被更新。如果 Subject 没有前缀，SubjectPrefix 属性的值将设为 null。设置 null 值或空字符串时，Subject、SubjectPrefix、NormalizedSubject 属性的值都将设为 null。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setTelephones(MapiContactTelephonePropertySet value) {#setTelephones-com.aspose.email.MapiContactTelephonePropertySet-}
```
public final void setTelephones(MapiContactTelephonePropertySet value)
```


为联系人指定电话号码。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiContactTelephonePropertySet](../../com.aspose.email/mapicontacttelephonepropertyset) |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### tryGetPropertyData(long tag) {#tryGetPropertyData-long-}
```
public final byte[] tryGetPropertyData(long tag)
```


尝试使用指定的标签键获取属性数据。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | 标签键。 |

**Returns:**
byte[] - 属性数据。
### tryGetPropertyDateTime(long tag, Date[] value) {#tryGetPropertyDateTime-long-java.util.Date---}
```
public final boolean tryGetPropertyDateTime(long tag, Date[] value)
```


获取指定属性的值，类型为 DateTime。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | java.util.Date[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### tryGetPropertyInt32(long tag, int[] value) {#tryGetPropertyInt32-long-int---}
```
public final boolean tryGetPropertyInt32(long tag, int[] value)
```


获取指定属性的值，类型为 Int32。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | int[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### tryGetPropertyLong(long tag, long[] value) {#tryGetPropertyLong-long-long---}
```
public final boolean tryGetPropertyLong(long tag, long[] value)
```


获取指定属性的值，类型为 Long。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | long[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### tryGetPropertyString(long tag) {#tryGetPropertyString-long-}
```
public final String tryGetPropertyString(long tag)
```


尝试使用指定标签获取属性数据为字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | 属性标签键。 |

**Returns:**
java.lang.String - 包含属性数据内容的字符串。
### tryGetPropertyString(long tag, int codepage) {#tryGetPropertyString-long-int-}
```
public final String tryGetPropertyString(long tag, int codepage)
```


尝试使用指定标签和代码页获取属性数据为字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | 属性标签键。 |
| 代码页 | int | 代码页。 |

**Returns:**
java.lang.String - 包含属性数据内容的字符串。
### tryGetPropertyString(long tag, String[] value) {#tryGetPropertyString-long-java.lang.String---}
```
public final boolean tryGetPropertyString(long tag, String[] value)
```


获取指定属性的值，类型为 String。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | java.lang.String[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### tryGetPropertyString(long tag, String[] value, int codepage) {#tryGetPropertyString-long-java.lang.String---int-}
```
public final boolean tryGetPropertyString(long tag, String[] value, int codepage)
```


获取指定属性的值，类型为 String。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | java.lang.String[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |
| 代码页 | int | 用于获取字符串值的指定代码页。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

