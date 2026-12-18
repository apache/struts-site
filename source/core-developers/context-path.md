---
layout: default
title: Context Path
parent:
  title: Core Developers
  url: index
---

# Context Path
{:.no_toc}

* Will be replaced with the ToC, excluding a header
{:toc}

The framework puts the context path of the application in front of the URLs it generates. Since Struts 7.6.0, and
since Struts 6.14.0 on the 6.x line, it takes the context path from one place, the `ContextPathProvider` bean. What is
different on the 6.x line is listed [at the end of this page](#struts-6).

## Where the context path is used

- the `base` variable of the [FreeMarker](../tag-developers/freemarker) and [Velocity](../tag-developers/velocity)
  templates, which the themes use to build the URLs of their static resources
- the URLs built by the `url`, `a` and `form` tags, and by the `webjar` tag
- the [Redirect](redirect-result), [Redirect Action](redirect-action-result) and [Postback](postback-result) results
- the `reportUri` of the [CSP Interceptor](csp-interceptor)
- the image URLs of the HTML export of the JasperReports plugins
- the `base` attribute and the script URL of the `head` tag of the Java Templates plugin
- `struts.context` in a template
- the message that reports a request for an action that is not mapped

## Which context path is used

The servlet container reports the context path of a request as the part of the request URI that selected the
application. Depending on the container that part is taken from the URI as it was sent, so it can differ from the path
the application is deployed at. For example, a request to `/shop;v=1/list.action` can report `/shop;v=1` for
an application deployed at `/shop`.

The default provider, `StrutsContextPathProvider`, chooses the context path in this order:

1. The context path of the request, when it matches the pattern set with `struts.allowed.context.path`.
2. The value of `struts.fallback.context.path`, when it is set.
3. The context path the application is deployed at, as reported by the servlet context.

When the context path of the request is not used, a warning is logged once for that request.

### Allowed context path

`struts.allowed.context.path` is a regular expression the whole context path of the request has to match. The default
accepts the same characters as the [namespace names](action-mapper#allowed-namespace-name-regex): letters, digits,
`.`, `_`, `/` and `-`.

The default as it is written in `default.properties`, where a backslash is doubled:

```
struts.allowed.context.path=[a-zA-Z0-9._/\\-]*
```

A context path with any other character, such as a path parameter or a percent-encoded character, does not match.
For an application that is deployed under such a path the fallback, or the deployed context path, is then used for
every request and the warning is logged each time, until the pattern is widened to accept the path.

The context path of the root context is an empty string. A pattern that does not accept it has the same effect on an
application deployed as the root context.

The same setting in `struts.xml`, widened to accept percent-encoded characters:

```xml
<constant name="struts.allowed.context.path" value="[a-zA-Z0-9._/%\-]*"/>
```

### Fallback context path

`struts.fallback.context.path` is not set by default. Set it when the application is published under a path the
servlet container does not know, for example behind a proxy that maps `/public/shop` to an application deployed at
`/shop`:

```xml
<constant name="struts.fallback.context.path" value="/public/shop"/>
```

The value is used as it is written and is not checked against the allowed pattern. A slash at the end is removed, so
`/` stands for the root context.

A proxy prefix that a filter adds to the context path of the request, such as one taken from a forwarded header, is
kept as long as the resulting context path matches the allowed pattern.

## Customizing the provider

The context path is provided by the `org.apache.struts2.url.ContextPathProvider` container bean, which has one method,
`getContextPath(HttpServletRequest)`. It returns the context path to use for the request, an empty string for the root
context. On Struts 7 an application or a plugin can replace it by declaring its own bean:

```xml
<bean type="org.apache.struts2.url.ContextPathProvider" class="com.example.MyContextPathProvider" name="myProvider"/>
<constant name="struts.contextPathProvider" value="myProvider"/>
```

Code that creates a framework class with a `setContextPathProvider` method by hand, such as a result, the
`CspInterceptor`, `DefaultUrlHelper` or `StrutsWebJarUrlProvider`, has to let the container inject it or call that
method.

## URLs that do not use the provider

A URL the framework builds from the URI of the current request repeats that URI and does not go through the
provider. This happens with a relative URL when the `scheme` changes, and with the `url` tag when it has neither an
`action` nor a `value` and is used outside an action.

## Struts 6

Struts 6.14.0 has the same bean and the same two settings, `struts.allowed.context.path` and
`struts.fallback.context.path`, with these differences:

- The provider cannot be replaced through configuration: there is no `struts.contextPathProvider` constant on the
  6.x line, and declaring a second `ContextPathProvider` bean fails at startup.
- The `webjar` tag and `StrutsWebJarUrlProvider` do not exist on the 6.x line, and there is one JasperReports plugin.
- The `base` variable of the FreeMarker and Velocity decorators of the Sitemesh plugin also comes from the provider.
- With the Portlet plugin, set `struts.fallback.context.path` when the context path of a request can fail the allowed
  pattern. A portlet request has no servlet context, so there is no deployed context path to fall back to and, without
  the setting, the URL cannot be generated.
