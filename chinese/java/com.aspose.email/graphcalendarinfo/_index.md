---
title: "GraphCalendarInfo"
second_title: "Aspose.Email for Java API 参考"
description: "表示关于日历的信息。"
type: docs
weight: 284
url: /zh/java/com.aspose.email/graphcalendarinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseRestObject](../../com.aspose.email/baserestobject)
```
public class GraphCalendarInfo extends BaseRestObject
```

表示关于日历的信息。
## 方法

| 方法 | 描述 |
| --- | --- |
| [canEdit()](#canEdit--) | 如果用户可以写入日历则为 true，否则为 false。 |
| [canEdit(boolean value)](#canEdit-boolean-) | 如果用户可以写入日历则为 true，否则为 false。 |
| [canShare()](#canShare--) | 如果用户有共享日历的权限则为 true，否则为 false。 |
| [canShare(boolean value)](#canShare-boolean-) | 如果用户有共享日历的权限则为 true，否则为 false。 |
| [canViewPrivateItems()](#canViewPrivateItems--) | 如果用户可以读取标记为私有的日历项则为 true，否则为 false。 |
| [canViewPrivateItems(boolean value)](#canViewPrivateItems-boolean-) | 如果用户可以读取标记为私有的日历项则为 true，否则为 false。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getColor()](#getColor--) | 指定用于在 UI 中区分此日历与其他日历的颜色主题。 |
| [getDefaultOnlineMeetingProvider()](#getDefaultOnlineMeetingProvider--) | 从此日历发送的会议的默认在线会议提供商。 |
| [getItemId()](#getItemId--) | 获取条目 ID 的字符串表示形式。 |
| [getName()](#getName--) | 获取或设置日历的名称。 |
| [getOwner()](#getOwner--) | 如果设置，则表示创建或添加此日历的用户。 |
| [getProperties()](#getProperties--) | 获取 MAPI 属性。 |
| [hashCode()](#hashCode--) |  |
| [isDefaultCalendar()](#isDefaultCalendar--) | 如果这是默认日历（新事件默认在此创建），则为 true，否则为 false。 |
| [isRemovable()](#isRemovable--) | 指示此用户日历是否可以从用户邮箱中删除。 |
| [isTallyingResponses()](#isTallyingResponses--) | 指示此用户日历是否支持会议响应的跟踪。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setColor(int value)](#setColor-int-) | 指定用于在 UI 中区分此日历与其他日历的颜色主题。 |
| [setDefaultCalendar(boolean value)](#setDefaultCalendar-boolean-) | 如果这是默认日历（新事件默认在此创建），则为 true，否则为 false。 |
| [setDefaultOnlineMeetingProvider(int value)](#setDefaultOnlineMeetingProvider-int-) | 从此日历发送的会议的默认在线会议提供商。 |
| [setName(String value)](#setName-java.lang.String-) | 获取或设置日历的名称。 |
| [setOwner(MailAddress value)](#setOwner-com.aspose.email.MailAddress-) | 如果设置，则表示创建或添加此日历的用户。 |
| [setRemovable(boolean value)](#setRemovable-boolean-) | 指示此用户日历是否可以从用户邮箱中删除。 |
| [setTallyingResponses(boolean value)](#setTallyingResponses-boolean-) | 指示此用户日历是否支持会议响应的跟踪。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### canEdit() {#canEdit--}
```
public final boolean canEdit()
```


如果用户可以写入日历则为 true，否则为 false。

**Returns:**
boolean
### canEdit(boolean value) {#canEdit-boolean-}
```
public final void canEdit(boolean value)
```


如果用户可以写入日历则为 true，否则为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### canShare() {#canShare--}
```
public final boolean canShare()
```


如果用户有共享日历的权限则为 true，否则为 false。只有创建日历的用户才能共享它。

**Returns:**
boolean
### canShare(boolean value) {#canShare-boolean-}
```
public final void canShare(boolean value)
```


如果用户有共享日历的权限则为 true，否则为 false。只有创建日历的用户才能共享它。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### canViewPrivateItems() {#canViewPrivateItems--}
```
public final boolean canViewPrivateItems()
```


如果用户可以读取标记为私有的日历项则为 true，否则为 false。

**Returns:**
boolean
### canViewPrivateItems(boolean value) {#canViewPrivateItems-boolean-}
```
public final void canViewPrivateItems(boolean value)
```


如果用户可以读取标记为私有的日历项则为 true，否则为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColor() {#getColor--}
```
public final int getColor()
```


指定用于在 UI 中区分此日历与其他日历的颜色主题。属性值包括：auto、lightBlue、lightGreen、lightOrange、lightGray、lightYellow、lightTeal、lightPink、lightBrown、lightRed、maxColor。

**Returns:**
int
### getDefaultOnlineMeetingProvider() {#getDefaultOnlineMeetingProvider--}
```
public final int getDefaultOnlineMeetingProvider()
```


此日历发送的会议的默认在线会议提供程序。可能的值有：unknown、skypeForBusiness、skypeForConsumer、teamsForBusiness。

**Returns:**
int
### getItemId() {#getItemId--}
```
public String getItemId()
```


获取条目 ID 的字符串表示形式。

值：条目 ID 字符串。

**Returns:**
java.lang.String
### getName() {#getName--}
```
public String getName()
```


获取或设置日历的名称。

**Returns:**
java.lang.String
### getOwner() {#getOwner--}
```
public final MailAddress getOwner()
```


如果设置，则表示创建或添加此日历的用户。对于用户创建或添加的日历，owner 属性设置为该用户；对于与用户共享的日历，owner 属性设置为共享该日历的人员。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


获取 MAPI 属性。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefaultCalendar() {#isDefaultCalendar--}
```
public final boolean isDefaultCalendar()
```


如果这是默认日历（新事件默认在此创建），则为 true，否则为 false。

**Returns:**
boolean
### isRemovable() {#isRemovable--}
```
public final boolean isRemovable()
```


指示此用户日历是否可以从用户邮箱中删除。

**Returns:**
boolean
### isTallyingResponses() {#isTallyingResponses--}
```
public final boolean isTallyingResponses()
```


指示此用户日历是否支持会议响应的跟踪。仅来自用户主日历的会议邀请支持会议响应的跟踪。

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




### setColor(int value) {#setColor-int-}
```
public final void setColor(int value)
```


指定用于在 UI 中区分此日历与其他日历的颜色主题。属性值包括：auto、lightBlue、lightGreen、lightOrange、lightGray、lightYellow、lightTeal、lightPink、lightBrown、lightRed、maxColor。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setDefaultCalendar(boolean value) {#setDefaultCalendar-boolean-}
```
public final void setDefaultCalendar(boolean value)
```


如果这是默认日历（新事件默认在此创建），则为 true，否则为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setDefaultOnlineMeetingProvider(int value) {#setDefaultOnlineMeetingProvider-int-}
```
public final void setDefaultOnlineMeetingProvider(int value)
```


此日历发送的会议的默认在线会议提供程序。可能的值有：unknown、skypeForBusiness、skypeForConsumer、teamsForBusiness。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


获取或设置日历的名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setOwner(MailAddress value) {#setOwner-com.aspose.email.MailAddress-}
```
public final void setOwner(MailAddress value)
```


如果设置，则表示创建或添加此日历的用户。对于用户创建或添加的日历，owner 属性设置为该用户；对于与用户共享的日历，owner 属性设置为共享该日历的人员。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setRemovable(boolean value) {#setRemovable-boolean-}
```
public final void setRemovable(boolean value)
```


指示此用户日历是否可以从用户邮箱中删除。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setTallyingResponses(boolean value) {#setTallyingResponses-boolean-}
```
public final void setTallyingResponses(boolean value)
```


指示此用户日历是否支持会议响应的跟踪。仅来自用户主日历的会议邀请支持会议响应的跟踪。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### toString() {#toString--}
```
public String toString()
```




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

