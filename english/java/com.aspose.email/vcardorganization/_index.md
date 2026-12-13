---
title: VCardOrganization
second_title: Aspose.Email for Java API Reference
description: Represents the organization properties of a vCard where the contact works what they do there and who acts on their behalf.
type: docs
weight: 757
url: /java/com.aspose.email/vcardorganization/
---

**Inheritance:**
java.lang.Object
```
public final class VCardOrganization
```

Represents the organization properties of a vCard: where the contact works, what they do there, and who acts on their behalf.

This group is reached through [VCardContact.getOrganization()](../../com.aspose.email/vcardcontact\#getOrganization--). It gathers the vCard properties ORG, TITLE, ROLE, LOGO and AGENT.

```

 VCardContact contact = VCardContact.load("john-doe.vcf");

 System.out.println(contact.getOrganization().getOrganization());
 System.out.println(contact.getOrganization().getTitle());
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardOrganization()](#VCardOrganization--) | Initializes a new instance of the [VCardOrganization](../../com.aspose.email/vcardorganization) class with no organization set. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAgent()](#getAgent--) | Gets the person who acts on behalf of the contact. |
| [getClass()](#getClass--) |  |
| [getDepartments()](#getDepartments--) | Gets the units within the organization the contact belongs to. |
| [getLogo()](#getLogo--) | Gets the logo of the organization. |
| [getOrganization()](#getOrganization--) | Gets the name of the organization the contact works for. |
| [getRole()](#getRole--) | Gets the role the contact plays in the organization. |
| [getTitle()](#getTitle--) | Gets the job title of the contact. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAgent(VCardAgent value)](#setAgent-com.aspose.email.VCardAgent-) | Sets the person who acts on behalf of the contact. |
| [setDepartments(System.Collections.Specialized.StringCollection value)](#setDepartments-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Sets the units within the organization the contact belongs to. |
| [setLogo(VCardPhoto value)](#setLogo-com.aspose.email.VCardPhoto-) | Sets the logo of the organization. |
| [setOrganization(String value)](#setOrganization-java.lang.String-) | Sets the name of the organization the contact works for. |
| [setRole(String value)](#setRole-java.lang.String-) | Sets the role the contact plays in the organization. |
| [setTitle(String value)](#setTitle-java.lang.String-) | Sets the job title of the contact. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardOrganization() {#VCardOrganization--}
```
public VCardOrganization()
```


Initializes a new instance of the [VCardOrganization](../../com.aspose.email/vcardorganization) class with no organization set.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAgent() {#getAgent--}
```
public final VCardAgent getAgent()
```


Gets the person who acts on behalf of the contact.

**Returns:**
[VCardAgent](../../com.aspose.email/vcardagent) - A [VCardAgent](../../com.aspose.email/vcardagent), or  null  when the contact has no agent.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDepartments() {#getDepartments--}
```
public final System.Collections.Specialized.StringCollection getDepartments()
```


Gets the units within the organization the contact belongs to.

The vCard ORG property holds the organization and its units in one value, so these names are written after \#getOrganization().getOrganization().

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection - A collection of unit names, from the widest to the narrowest, which is empty when none is set.
### getLogo() {#getLogo--}
```
public final VCardPhoto getLogo()
```


Gets the logo of the organization.

**Returns:**
[VCardPhoto](../../com.aspose.email/vcardphoto) - A [VCardPhoto](../../com.aspose.email/vcardphoto) with the image of the logo, or  null  when the vCard carries none.
### getOrganization() {#getOrganization--}
```
public final String getOrganization()
```


Gets the name of the organization the contact works for.

**Returns:**
java.lang.String - The name of the organization, for example "Contoso Ltd".
### getRole() {#getRole--}
```
public final String getRole()
```


Gets the role the contact plays in the organization.

The role describes what the contact does, while \#getTitle().getTitle() names the position they hold.

**Returns:**
java.lang.String - The function of the contact within the organization, for example "Project leader".
### getTitle() {#getTitle--}
```
public final String getTitle()
```


Gets the job title of the contact.

**Returns:**
java.lang.String - The title of the position the contact holds, for example "Software Developer".
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAgent(VCardAgent value) {#setAgent-com.aspose.email.VCardAgent-}
```
public final void setAgent(VCardAgent value)
```


Sets the person who acts on behalf of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardAgent](../../com.aspose.email/vcardagent) | A [VCardAgent](../../com.aspose.email/vcardagent), or  null  when the contact has no agent. |

### setDepartments(System.Collections.Specialized.StringCollection value) {#setDepartments-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setDepartments(System.Collections.Specialized.StringCollection value)
```


Sets the units within the organization the contact belongs to.

The vCard ORG property holds the organization and its units in one value, so these names are written after \#getOrganization().getOrganization().

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection | A collection of unit names, from the widest to the narrowest, which is empty when none is set. |

### setLogo(VCardPhoto value) {#setLogo-com.aspose.email.VCardPhoto-}
```
public final void setLogo(VCardPhoto value)
```


Sets the logo of the organization.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardPhoto](../../com.aspose.email/vcardphoto) | A [VCardPhoto](../../com.aspose.email/vcardphoto) with the image of the logo, or  null  when the vCard carries none. |

### setOrganization(String value) {#setOrganization-java.lang.String-}
```
public final void setOrganization(String value)
```


Sets the name of the organization the contact works for.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the organization, for example "Contoso Ltd". |

### setRole(String value) {#setRole-java.lang.String-}
```
public final void setRole(String value)
```


Sets the role the contact plays in the organization.

The role describes what the contact does, while \#getTitle().getTitle() names the position they hold.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The function of the contact within the organization, for example "Project leader". |

### setTitle(String value) {#setTitle-java.lang.String-}
```
public final void setTitle(String value)
```


Sets the job title of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The title of the position the contact holds, for example "Software Developer". |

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
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

