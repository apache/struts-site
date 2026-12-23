---
layout: default
title: JSON plugin
parent:
    url: ../
    title: Plugins
---

# JSON Plugin
{:.no_toc}

* Will be replaced with the ToC, excluding a header
{:toc}

## Description

The JSON plugin provides a `json` result type that serializes actions into JSON

1. The `content-type` must be `application/json`
2. The JSON content must be well formed, see [json.org](http://www.json.org) for grammar.
3. Action must have a public "setter" method for fields that must be populated.
4. Supported types for population are: Primitives (int,long...String), Date, List, Map, Primitive Arrays, 
  other class (more on this later), and Array of Other class.
5. Any object in JSON, that is to be populated inside a list, or a map, will be of type Map (mapping from properties 
  to values), any whole number will be of type Long, any decimal number will be of type Double, and any array of type List.

Given this JSON string:

```json
{
   "doubleValue": 10.10,
   "nestedBean": {
      "name": "Mr Bean"
   },
   "list": ["A", 10, 20.20, {
      "firstName": "El Zorro"
   }],
   "array": [10, 20] 
}
```

The action must have a `setDoubleValue` method, taking either a `float` or a `double` argument (the interceptor will 
convert the value to the right one). There must be a `setNestedBean` whose argument type can be any class, that has 
a `setName` method taking as argument an `String`. There must be a `setList` method that takes a `List` as argument, 
that list will contain: "A" (`String`), 10 (`Long`), 20.20 (`Double`), Map (`firstName` -> `El Zorro`). 
The `setArray` method can take as parameter either a `List`, or any numeric array.

> So serialize your objects to JSON in javascript see [json2](http://json.org/json2.js).

`root` attribute must be set on the `JSONInterceptor` when dealing with JSON array.

This plugin also provides [JSON Ajax Validation](json-ajax-validation).

## Installation

This plugin can be installed by copying the plugin jar into your application's `/WEB-INF/lib` directory. No other 
files need to be copied or created.

To use maven, add this to your pom:

```xml
<dependencies>
   ...
   <dependency>
       <groupId>org.apache.struts</groupId>
       <artifactId>struts2-json-plugin</artifactId>
       <version>STRUTS_VERSION</version>
   </dependency>
   ...
</dependencies>
```

## Customizing Serialization and Deserialization

Use the JSON annotation to customize the serialization/deserialization process. Available JSON annotation fields:

|Name|Description|Default Value|Serialization|Deserialization|
|----|-----------|-------------|-------------|---------------|
|name|Customize field name|empty|yes|no|
|serialize|Include in serialization|true|yes|no|
|deserialize|Include in deserialization|true|no|yes|
|format|Format used to format/parse a Date field|"yyyy-MM-dd'T'HH:mm:ss"|yes|yes|

### Excluding properties

A comma-delimited list of regular expressions can be passed to the JSON Result and Interceptor, properties matching 
any of these regular expressions will be ignored on the serialization process:

```xml
<!-- Result fragment -->
<result type="json">
  <param name="excludeProperties">
    login.password,
    studentList.*.sin
  </param>
</result>

<!-- Interceptor fragment -->
<interceptor-ref name="json">
  <param name="enableSMD">true</param>
  <param name="excludeProperties">
    login.password,
    studentList.*.sin
  </param>
</interceptor-ref>
```

### Including properties

A comma-delimited list of regular expressions can be passed to the JSON Result to restrict which properties will 
be serialized. ONLY properties matching any of these regular expressions will be included in the serialized output.

> Exclude property expressions take precedence over include property expressions. That is, if you use include 
> and exclude property expressions on the same result, include property expressions will not be applied if an 
> exclude property expression matches a property first.

```xml
<!-- Result fragment -->
<result type="json">
  <param name="includeProperties">
    ^entries\[\d+\].clientNumber,
    ^entries\[\d+\].scheduleNumber,
    ^entries\[\d+\].createUserId
  </param>
</result>
```

### Root Object

Use the `root` attribute (OGNL expression) to specify the root object to be serialized.

```xml
<result type="json">
  <param name="root">
    person.job
  </param>
</result>
```

The `root` attribute (OGNL expression) can also be used on the interceptor to specify the object that must be 
populated, **make sure this object is not null**.

```xml
<interceptor-ref name="json">
  <param name="root">bean1.bean2</param>
</interceptor-ref>
```

On the interceptor, use a plain property path such as `preferences` or `user.preferences`: for a JSON array body the last
segment is used as the property name. The setting also affects which properties need `@StrutsParameter`, see
[Annotations and the `root` object](#annotations-and-the-root-object).

### Wrapping

For several reasons you might want to wrap the JSON output with some text, like wrapping with comments, adding a prefix, 
or to use file uploads which require the result to be wrapped in a textarea. Use `wrapPrefix` to add content in 
the beginning and `wrapPostfix` to add content at the end. This settings take precedence over `wrapWithComments` 
and `prefix` which are deprecated from 0.34 on. Examples:

- Wrap with comments:

```xml
<result type="json">
  <param name="wrapPrefix">/*</param>
  <param name="wrapSuffix">*/</param>
</result>
```

- Add a prefix:

```xml
<result type="json">
  <param name="wrapPrefix">{}&&</param>
</result>
```

- Wrap for file upload:

```xml
<result type="json">
  <param name="wrapPrefix"><![CDATA[<html><body><textarea>]]></param>
  <param name="wrapSuffix"><![CDATA[</textarea></body></html>]]></param>
</result>
```

### Wrap with Comments

`wrapWithComments` is deprecated from 0.34, use `wrapPrefix` and `wrapSuffix` instead.

> `wrapWithComments` can turn safe JSON text into dangerous text. For example,
> `"\*/ alert('XSS'); /\*"` 
> Thanks to Douglas Crockford for the tip! Consider using **prefix** instead.

If the serialized JSON is `{name: 'El Zorro'}`. Then the output will be: `{}&& ({name: 'El Zorro'})`. 

If the `wrapWithComments` (false by default) attribute is set to true, the generated JSON is wrapped with comments like:

```json
/* {
   "doubleVal": 10.10,
   "nestedBean": {
      "name": "Mr Bean"
   },
   "list": ["A", 10, 20.20, {
      "firstName": "El Zorro"
   }],
   "array": [10, 20] 
} */
```
To strip those comments use:

```javascript
var responseObject = eval("("+data.substring(data.indexOf("\/\*")+2, data.lastIndexOf("\*\/"))+")");
```

### Prefix

`prefix` is deprecated from 0.34, use `wrapPrefix` and `wrapSuffix` instead.

If the parameter `prefix` is set to true, the generated JSON will be prefixed with `{}&& `. This will help prevent 
hijacking. See [this Dojo Ticket](http://trac.dojotoolkit.org/ticket/6380) for details:

```xml
<result type="json">
  <param name="prefix">true</param>
</result>
```

### Base Classes

By default properties defined on base classes of the `root` object won't be serialized, to serialize properties 
in all base classes (up to Object) set `ignoreHierarchy` to false in the JSON result:

```xml
<result type="json">
  <param name="ignoreHierarchy">false</param>
</result>
```

### Enumerations

By default, an Enum is serialized as a `name=value` pair where `value = name()`.

```java
  public enum AnEnum {
     ValueA,
     ValueB
  }
```

```json  
  "myEnum":"ValueA"
```

Use the `enumAsBean` result parameter to serialize Enum's as a bean with a special property `_name` with value `name()`. 
All properties of the enum are also serialized.

```java
  public enum AnEnum {
     ValueA("A"),
     ValueB("B");

     private String val;
     
     public AnEnum(val) {
        this.val = val;
     }
     public getVal() {
        return val;
     }
   }
```

```json
  myEnum: { "_name": "ValueA", "val": "A" }
```

Enable this parameter through `struts.xml`:

```xml
<result type="json">
  <param name="enumAsBean">true</param>
</result>
```

### Java records and Optional

> Since Struts 7.3.0

Java records are serialized by iterating their record components, so a record no longer has to be wrapped in a bean to
be returned as JSON:

```java
public record Person(String name, int age) {}
```

```json
{"name": "Alice", "age": 30}
```

The `@JSON` and `@JSONFieldBridge` annotations now also target record components, so they can be declared on the
component itself and are honoured on the generated accessor:

```java
public record Person(String name, @JSON(name = "years") int age) {}
```

The `excludeProperties` / `includeProperties` result parameters apply to record components as they do to bean
properties.

`java.util.Optional` values are serialized as the contained value, or as `null` when empty — an empty `Optional` is
therefore subject to `excludeNullProperties` like any other null:

```java
public record Person(String name, Optional<String> nickname) {}
```

```json
{"name": "Alice", "nickname": null}
```

### Using registered type converters

> Since Struts 7.5.0

A value type that has an [application-wide type converter](../../core-developers/type-conversion.html#applying-a-type-converter-for-an-application)
can be serialized with that converter instead of as a nested bean, so the JSON response shows the same string as
the HTML view. This is off by default; enable it with a constant:

```xml
<constant name="struts.json.writer.useTypeConverters" value="true"/>
```

With a converter registered in `struts-conversion.properties`:

```
com.acme.Money = com.acme.MoneyConverter
```

a `Money` property is written as the string returned by the converter's `convertToString()`:

```json
{"price": "12.50 EUR"}
```

instead of:

```json
{"price": {"amount": "12.50", "currency": "EUR"}}
```

- Only converters registered **per type** are used — in `struts-conversion.properties` or with
  `@TypeConversion(type = ConversionType.APPLICATION)`. A converter registered for a superclass or an interface applies to its subtypes. Per-property
  mappings from `Foo-conversion.properties` are not used.
- Types the plugin serializes natively are never converted: strings, numbers (including `BigDecimal`), booleans,
  characters, maps, collections, arrays, dates, `java.time` values, locales and enums. Use `@JSON(format)` or
  `struts.json.dateformat` for dates.
- A `@JSONFieldBridge` on the property takes precedence over a registered converter.
- If the converter throws or returns something other than a `String`, the value is serialized as a bean, as before.
- A converted value is written as a single string, so `includeProperties` / `excludeProperties` patterns that point
  inside it, and `@JSON` annotations on its members, no longer apply to it. Make sure the converter's output contains
  only what the response may expose.

### Compressing the output

Set the `enableGZIP` attribute to true to gzip the generated json response. The request **must** include `gzip` 
in the `Accept-Encoding` header for this to work.

```xml
<result type="json">
  <param name="enableGZIP">true</param>
</result>
```

### Preventing the browser from caching the response

Set `noCache` to true (false by default) to set the following headers in the response:

- `Cache-Control: no-cache`
- `Expires: 0`
- `Pragma: No-cache`

```xml
<result type="json">
  <param name="noCache">true</param>
</result>
```

### Excluding properties with null values

By default fields with null values are serialized like `{property_name: null}`. This can be prevented 
by setting `excludeNullProperties` to true.

```xml
<result type="json">
  <param name="excludeNullProperties">true</param>
</result>
```

### Status and Error code

Use `statusCode` to set the status of the response:

```xml
<result type="json">
  <param name="statusCode">304</param>
</result>
```

And `errorCode` to send an error (the server might end up sending something to the client which is not the serialized JSON):

```json
<result type="json">
  <param name="errorCode">404</param>
</result>
```

### JSONP

To enable JSONP, set the parameter `callbackParameter` in either the JSON Result or the Interceptor. A parameter with 
that name will be read from the request, and it value will be used as the JSONP function. Assuming that a request is 
made with the parameter "callback"="exec":

```xml
<result type="json">
  <param name="callbackParameter">callback</param>
</result>
```

And that the serialized JSON is `{name: 'El Zorro'}`. Then the output will be: `exec({name: 'El Zorro'})`. 

Since Struts 7.5.0 the callback name must be a JavaScript identifier, optionally a dotted path such as
`app.handlers.exec`, of at most 128 characters. Any other value is not used: the response is the plain JSON without
a wrapper, and a warning is logged.
{:.alert .alert-info}

### Content Type

Content type will be set to `application/json-rpc` by default if SMD is being used, or `application/json` otherwise. 
Sometimes it is necessary to set the content type to something else, like when uploading files with Dojo and YUI. 
Use the `contentType`  parameter in those cases.

```xml
<result type="json">
  <param name="contentType">text/html</param>
</result>
```

### Encoding

User can define encoding per result or base on default assigned to `struts.i18n.encoding`. To define encoding for 
given result add encoding param as below:

```xml
<result type="json">
  <param name="encoding">UTF-8</param>
</result>
```

### Customizing the output

Since Struts 2.5.14, you can implement the `org.apache.struts2.json.JSONWriter` interface to customize the generated json response.
The implementation should then be defined in `struts.xml` like:

```xml
<struts>
    <bean type="org.apache.struts2.json.JSONWriter" name="myJSONWriter" class="com.mycompany.MyJSONWriter"
          scope="prototype"/>
    <constant name="struts.json.writer" value="myJSONWriter"/>
</struts>
```

The `struts.json.writer` and `struts.json.reader` overrides were ignored in Struts 7.2.x — the plugin's bean selection
ran before the application's `struts.xml` was folded in, freezing the binding to the built-in implementations. This is
fixed in Struts 7.3.0, see [WW-5641](https://issues.apache.org/jira/browse/WW-5641); if you carried a workaround for
that regression, you can drop it.
{:.alert .alert-warning}

Declare the bean with `scope="prototype"`, as in the example above. Since Struts 7.3.0 the `json` interceptor obtains a
fresh reader and writer per request, and the built-in implementations keep their parse/write state in plain instance
fields — cross-request safety relies on the bean being prototype-scoped. A singleton-scoped custom implementation that
holds per-request state will leak it between concurrent requests.
{:.alert .alert-warning}

There is an example at [struts-examples/json-customize/FlexJSONWriter.java](https://gitbox.apache.org/repos/asf?p=struts-examples.git;a=blob_plain;f=json-customize/src/main/java/org/demo/FlexJSONWriter.java;hb=HEAD).
It replaces Struts default json serializer with [Flexjson](http://flexjson.sourceforge.net/) as below:

```java
import flexjson.JSONSerializer;
import flexjson.transformer.DateTransformer;
import org.apache.struts2.json.JSONException;
import org.apache.struts2.json.JSONWriter;

public class FlexJSONWriter implements JSONWriter {
    private String dateFormatter;

    public String write(Object object) throws JSONException {
        return this.write(object, null, null, false);
    }

    public String write(Object object, Collection<Pattern> excludeProperties, Collection<Pattern> includeProperties,
                        boolean excludeNullProperties) throws JSONException {

        JSONSerializer serializer = new JSONSerializer();
        if (excludeProperties != null) {
            for (Pattern p : excludeProperties) {
                serializer = serializer.exclude(p.pattern());
            }
        }
        if (includeProperties != null) {
            for (Pattern p : includeProperties) {
                serializer = serializer.include(p.pattern());
            }
        }
        if (excludeNullProperties) {
            serializer = serializer.transform(new ExcludeTransformer(), void.class);
        }
        if (dateFormatter != null) {
            serializer = serializer.transform(new DateTransformer(dateFormatter), Date.class);
        }
        return serializer.serialize(object);
    }
    //...
```

> Flexjson is a lightweight library for serializing and deserializing Java objects into and from JSON.

## Example

### Setup Action

This simple action has some fields:

Example:

```java
import java.util.HashMap;
import java.util.Map;

import com.opensymphony.xwork2.Action;

public class JSONExample {
    private String field1 = "str";
    private int[] ints = {10, 20};
    private Map map = new HashMap();
    private String customName = "custom";

    //'transient' fields are not serialized
    private transient String field2;

    //fields without getter method are not serialized
    private String field3;

    public String execute() {
        map.put("John", "Galt");
        return Action.SUCCESS;
    }

    public String getField1() {
        return field1;
    }

    public void setField1(String field1) {
        this.field1 = field1;
    }

    public int[] getInts() {
        return ints;
    }

    public void setInts(int[] ints) {
        this.ints = ints;
    }

    public Map getMap() {
        return map;
    }

    public void setMap(Map map) {
        this.map = map;
    }

    @JSON(name="newName")
    public String getCustomName() {
        return this.customName;
    }
}
```

### Write the mapping for the action

1. Add the map inside a package that extends `json-default`
2. Add a result of type `json`

Example with Convention Plugin Configuration:

```java
import java.util.HashMap;
import java.util.Map;

import com.opensymphony.xwork2.ActionSupport;
import org.apache.struts2.convention.annotation.Result;

@Result(type = "json")
public class JSONExample extends ActionSupport {
// action code
}
```

Example with XML Configuration:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE struts PUBLIC
    "-//Apache Software Foundation//DTD Struts Configuration 2.0//EN"
    "http://struts.apache.org/dtds/struts-2.0.dtd">

<struts>

  <package name="example"  extends="json-default">
     <action name="JSONExample" class="example.JSONExample">
        <result type="json"/>
     </action>
  </package>

</struts>
```

### JSON example output

```json
{  
   "field1" : "str", 
   "ints": [10, 20],
   "map": {
       "John":"Galt"
   },
   "newName": "custom"
}
```

### Accepting JSON

Your actions can accept incoming JSON if they are in package which uses `json` interceptor or by adding reference 
to it as follow:

```jaba
@InterceptorRef(value="json")
```

By default `Content-Type` of value `application/json` is recognised to be used for de-serialisation 
and `application/json-rpc` to execute SMD processing. You can override those settings be defining `jsonContentType`
and `jsonRpcContentType` params, see example:

```xml
<interceptor-ref name="json">
  <param name="jsonContentType">text/json</param>
  <param name="jsonRpcContentType">text/json-rpc</param>
</interceptor-ref>
```

Please be aware that those are scoped params per stack, which means, once set it will be used by actions in scope of this stack.

### Deserialization limits

To guard against malicious or oversized payloads, JSON deserialization enforces
the following limits. Each can be set globally as a constant or per-interceptor as
a `<param>` (following the same pattern as the fileUpload interceptor):

| Constant | Default | Controls |
|----------|---------|----------|
| `struts.json.maxElements` | `10000` | Maximum number of elements in a single JSON array or object |
| `struts.json.maxDepth` | `64` | Maximum nesting depth of the JSON structure |
| `struts.json.maxLength` | `2097152` (2 MB) | Maximum length of the JSON input |
| `struts.json.maxStringLength` | `262144` (256 KB) | Maximum length of an individual JSON string value |
| `struts.json.maxKeyLength` | `512` | Maximum length of a JSON object key |

```xml
<constant name="struts.json.maxLength" value="1048576"/>
```

Since Struts 6.11.0 and 7.3.0 `struts.json.maxLength` is evaluated **while** the input is read, in fixed-size chunks,
rather than after accumulating each line, so enforcement no longer depends on how the payload is split into lines. As
part of the same change, line terminators are no longer stripped while reading: they are insignificant whitespace
between tokens, but an unescaped control character inside a string value is now preserved rather than silently removed.
{:.alert .alert-info}

Since Struts 6.14.0 and 7.6.0 a JSON string bound to a `BigDecimal` property is rejected when it has more than 340
integer digits or more than 340 fraction digits, so the strings `"1E400"` and `"1E-400"` no longer bind
([WW-5903](https://issues.apache.org/jira/browse/WW-5903)). Since Struts 7.6.0 a JSON string bound to a `BigDecimal`
or `BigInteger` property is also rejected when it is longer than 1000 characters. These are the limits
[type conversion](../../core-developers/type-conversion.html) applies to request parameters; they are fixed and have
no constant.

The reader and writer implementations are also pluggable via
`struts.json.reader` and `struts.json.writer` (both default to `struts`).

### Parameter authorization

JSON deserialization enforces the [`@StrutsParameter`](../../core-developers/struts-parameter-annotation.html)
annotation **per property, during deserialization**. Annotate the action
properties that may be populated from the JSON request body; a property that
needs the annotation and does not have it is not set.

#### Annotations and the `root` object

Which properties need the annotation depends on the action and on the
interceptor's `root`:

| Action | `root` | What the JSON body may set |
|--------|--------|----------------------------|
| implements `ModelDriven` | not set | every property of the model, no annotations needed |
| implements `ModelDriven` | a bean, for example `preferences` | every property of that bean, no annotations needed |
| any other action | not set | the annotated properties of the action |
| any other action | a bean, for example `preferences` | the annotated properties of that bean |

On a `ModelDriven` action, configuring `root` is your decision to expose that
bean, just as returning an object from `getModel()` exposes the model. The whole
bean can be populated, including its nested properties, and annotations on some of
its members do not protect the others. Point `root` only at an object made to
receive request data, never at a domain or persistence entity.
{:.alert .alert-warning}

When the request body is a JSON array, `root` names the collection property to
set, for example `items` or `user.items`. The table then applies to the object
that holds the collection: for `items` the model of a `ModelDriven` action or the
action itself, for `user.items` the `user` bean. Where annotations are needed,
annotate the collection property, see
[Collections](../../core-developers/struts-parameter-annotation.html#collections).

On a `ModelDriven` action only the annotation requirement is lifted. For every
action the checks in [Input parameter filtering](#input-parameter-filtering)
still apply as configured.

The first row assumes that the `modelDriven` interceptor runs before `json`, so
that the model is already on the value stack. Otherwise the body is applied to
the action, and only its annotated properties are set. The second row applies in
either order.

### Input parameter filtering

Since Struts 7.3.0, populating an action from a JSON request body applies the
same name/value acceptability controls that the
[Parameters Interceptor](../../core-developers/parameters-interceptor.html)
applies to ordinary HTTP request parameters. Filtering uses the same
dotted/indexed key paths as form parameters (`address.city`, `items[0].name`),
so the shared pattern checkers behave identically on JSON and form input.
Population itself stays pure reflection over bean setters — no OGNL name
evaluation is introduced on the JSON path.

The following controls are **always on**:

- **Excluded and accepted name patterns** — the same framework-wide
  accepted/excluded parameter-name patterns the Parameters Interceptor uses. A
  JSON key whose full dotted/indexed path matches an excluded pattern, or fails
  to match any accepted pattern, is not populated.
- **Maximum key-path length** — set with the `paramNameMaxLength` interceptor
  param (default `100`). JSON keys whose full dotted path is longer are rejected.
- **`ParameterNameAware` / `ParameterValueAware`** action callbacks — honored for
  JSON input exactly as for form parameters.
- **`@StrutsParameter` authorization** — see
  [Parameter authorization](#parameter-authorization) above.

The following controls are **opt-in** — disabled by default to preserve existing
behavior for permissive JSON apps:

| Interceptor param | Default | Effect |
|-------------------|---------|--------|
| `acceptedValuePatterns` | *(none)* | Comma-delimited regular expressions; when set, only JSON leaf **values** matching one of them are accepted (matching is case-insensitive). |
| `excludedValuePatterns` | *(none)* | Comma-delimited regular expressions; JSON leaf **values** matching any of them are removed (matching is case-insensitive). |
| `applyPropertyFiltersToInput` | `false` | When `true`, the interceptor's own `excludeProperties` / `includeProperties` patterns — otherwise used only for serialization output — also gate which JSON keys are populated on **input**. |

```xml
<interceptor-ref name="json">
  <param name="paramNameMaxLength">120</param>
  <param name="acceptedValuePatterns">[\w\s.@-]+</param>
  <param name="applyPropertyFiltersToInput">true</param>
  <param name="excludeProperties">login.password</param>
</interceptor-ref>
```

## JSON RPC

The json plugin can be used to execute action methods from javascript and return the output. This feature was developed 
with Dojo in mind, so it uses [Simple Method Definition](http://manual.dojotoolkit.org/WikiHome/DojoDotBook/Book9)
to advertise the remote service. Let's work it out with an example(useless as most examples).

First write the action:

```java
package smd;

import com.googlecode.jsonplugin.annotations.SMDMethod;
import com.opensymphony.xwork2.Action;

public class SMDAction {
    public String smd() {
        return Action.SUCCESS;
    }
    
    @SMDMethod
    public Bean doSomething(Bean bean, int quantity) {
        bean.setPrice(quantity * 10);
        return bean;
    }
}
```

Methods that will be called remotely **must** be annotated with the `SMDMethod` annotation, for security reasons. 
The method will take a bean object, modify its price and return it. The action can be annotated with the `SMD` annotation 
to customize the generated SMD (more on that soon), and parameters can be annotated with `SMDMethodParameter`. As you 
can see, we have a "dummy", `smd` method. This method will be used to generate the Simple Method Definition 
(a definition of all the services provided by this class), using the `json` result.

The bean class:

```java
package smd;

public class Bean {
    private String type;
    private int price;
    
    public String getType() {
        return type;
    }

    public void setType(String type) {
        this.type = type;
    }

    public int getPrice() {
        return price;
    }

    public void setPrice(int price) {
        this.price = price;
    }

}
```

The mapping:

```xml
<package name="RPC" namespace="/nodecorate" extends="json-default">
    <action name="SMDAction" class="smd.SMDAction" method="smd">
        <interceptor-ref name="json">
            <param name="enableSMD">true</param>
        </interceptor-ref>
        <result type="json">
             <param name="enableSMD">true</param>
        </result>
    </action>
</package>
```

Nothing special here, except that **both** the interceptor and the result must be applied to the action, and `enableSMD` 
must be enabled for both.

Now the javascript code:

```jsp
<s:url id="smdUrl" namespace="/nodecorate" action="SMDAction" />
<script type="text/javascript">
    //load dojo RPC
    dojo.require("dojo.rpc.*");
    
    //create service object(proxy) using SMD (generated by the json result)
    var service = new dojo.rpc.JsonService("${smdUrl}");
    
    //function called when remote method returns
    var callback = function(bean) {
        alert("Price for " + bean.type + " is " + bean.price);
    };
    
    //parameter
    var bean = {type: "Mocca"};
    
    //execute remote method
    var defered = service.doSomething(bean, 5);

    //attach callback to defered object
    defered.addCallback(callback);
</script>
```

Dojo's JsonService will make a request to the action to load the SMD, which will return a JSON object with the definition 
of the available remote methods, using that information Dojo creates a "proxy" for those methods. Because of the asynchronous 
nature of the request, when the method is executed, a deferred object is returned, to which a callback function can be attached. 
The callback function will receive as a parameter the object returned from your action. That's it.

## Proxied objects

An action is proxied when AOP advice is attached to it, for example when the action is declared as a Spring bean and 
Spring wraps it in a proxy. This is not the recommended setup: keep AOP advice on the service beans injected into 
the action, and use a proxied action only when there is a real need. See 
[Declaring an Action as a Spring bean](../spring/#declaring-an-action-as-a-spring-bean) in the Spring Plugin 
documentation.

As annotations are not inherited in Java, the plugin does not find the `@SMDMethod` annotations on the methods of 
a proxied action.

If the action has to be a proxy, set the `ignoreInterfaces` parameter of the `json` result and 
the `ignoreSMDMethodInterfaces` parameter of the `json` interceptor to false (both are true by default) to request 
that the plugin inspects all interfaces and superclasses of the action for `@SMDMethod` annotations.

> These parameters should only be set to false if your action could be a proxy as there is a performance cost caused 
> by recursion through the interfaces.

```xml
<action name="contact" class="package.ContactAction" method="smd">
   <interceptor-ref name="json">
      <param name="enableSMD">true</param>
      <param name="ignoreSMDMethodInterfaces">false</param>
   </interceptor-ref>
   <result type="json">
      <param name="enableSMD">true</param>
      <param name="ignoreInterfaces">false</param>
   </result>
   <interceptor-ref name="default"/>
</action>
```
