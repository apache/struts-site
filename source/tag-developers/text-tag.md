---
layout: default
title: text tag
parent:
  title: Tag Reference
  url: tag-reference.html
---

# text

Please make sure you have read the [Tag Syntax](tag-syntax) document and understand how tag attribute syntax works.

## Description

Render a I18n text message.

The message must be in a resource bundle with the same name as the action that it is associated with. In practice this 
means that you should create a properties file in the same package as your Java class with the same name as your class, 
but with `.properties` extension.

If the named message is not found in a property file, then the body of the tag will be used as default message. If no body 
is used, then the stack can be searched, and if a value is returned, it will written to the output.
If no value is found on the stack, the key of the message will be written out.

For more details on using resource bundles with Struts 2 read the [localization guide](../core-developers/localization).

{% remote_file_content https://raw.githubusercontent.com/apache/struts/main/core/src/site/resources/tags/text-description.html %}

## Attributes

{% remote_file_content https://raw.githubusercontent.com/apache/struts/main/core/src/site/resources/tags/text-attributes.html %}

> **NOTE**: When the `var` attribute is used with the `text` tag, the tag's generated value **will not** be written out to the
> visible page (it will only be placed into the action scope).

## Examples

> Accessing messages from a given bundle (the i18n Shop example bundle in the first example) and using bundle defined 
> through the framework in the second example.

```jsp
 <!-- First Example -->
 <s:i18n name="struts.action.test.i18n.Shop">
     <s:text name="main.title"/>
 </s:i18n>

 <!-- Second Example -->
 <s:text name="main.title" />

 <!-- Third Examlpe -->
 <s:text name="i18n.label.greetings">
    <s:param >Mr Smith</s:param>
 </s:text>
```

### Other example

```jsp
<s:text name="format.money"><s:param name="value" value="myMoneyValue"/></s:text>
```

where the following is in a regular (possibly locale-specific) properties file:

```
format.money={0,number,currency}
```

For more about formatting text, see

1. [MessageFormat](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/text/MessageFormat.html)

2. [DecimalFormat](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/text/DecimalFormat.html)

### If you wish to use i18n in your tag attributes

This will **not** work:

```jsp
<s:textfield name="lastName" label="<s:text name="person.lastName"/>" ../>
```

Instead, you should use the `getText()` method that you inherit when your Action extends `ActionSupport`:

```jsp
<s:textfield name="lastName" label="getText('person.lastName')" ../>
```

## Escaping

The message read from the resource bundle is the application's own markup, so the tag writes it as it is. Set 
`escapeHtml="true"` to escape the whole message instead, including any markup it contains.

Since Struts 7.6.0 the values of the nested `<s:param>` tags can be HTML-escaped before they are formatted into 
the message, leaving the markup of the message in place. Set `escapeHtmlParams="true"` on the tag, or enable it for 
all text tags with the `struts.ui.escapeHtmlParams` constant; the attribute takes precedence over the constant. 
Numbers and dates are not escaped, so `{0,number}` and `{0,date}` keep formatting. Param escaping is skipped when 
`escapeHtml` or `escapeXml` already escapes the whole message.

```
greeting=Hello <b>{0}</b>
```

```jsp
<s:text name="greeting" escapeHtmlParams="true">
    <s:param value="user.name"/>
</s:text>
```

With `user.name` set to `<i>Bob</i>` the tag writes `Hello <b>&lt;i&gt;Bob&lt;/i&gt;</b>`.

```xml
<constant name="struts.ui.escapeHtmlParams" value="true"/>
```

Use either of them whenever a parameter can come from a request.
