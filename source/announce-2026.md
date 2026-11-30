---
layout: default
title: Announcements 2026
---

# Announcements 2026
{:.no_toc}

* Will be replaced with the ToC, excluding a header
{:toc}

<p class="pull-right">
  Skip to: <a href="announce-2025">Announcements - 2025</a>
</p>

#### 30 November 2026 - CVE-2026-133649: HTTP method restriction declared on an action class is not enforced in Struts 6.9.0 {#a20261130-s2079}

The Apache Struts group recommends upgrading to Apache Struts version 6.10.0 or later to mitigate potential security
vulnerability in applications running Struts 6.9.0 that restrict actions to specific HTTP methods with the framework's
[HTTP method annotations](https://struts.apache.org/core-developers/action-configuration). Struts 6.8.0 and
earlier and every 7.x release are not affected.

> Please read the Security Bulletin [S2-079](https://cwiki.apache.org/confluence/display/WW/S2-079) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133636: Fetch Metadata Interceptor accepts cross-site requests its resource isolation policy rejects {#a20261130-s2080}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 or 6.13.0 to mitigate potential security
vulnerability in applications that rely on the
[Fetch Metadata Interceptor](https://struts.apache.org/core-developers/fetch-metadata-interceptor) of the
default interceptor stack as a defence against cross-site request forgery and cross-origin information leaks.

> Please read the Security Bulletin [S2-080](https://cwiki.apache.org/confluence/display/WW/S2-080) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133637: Validation message evaluated as an expression in the Bean Validation plugin {#a20261130-s2081}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 or 6.13.0 to mitigate potential security
vulnerability in applications using the [Bean Validation plugin](https://struts.apache.org/plugins/bean-validation/).
Struts 7 is affected only when the OGNL allowlist is disabled; it is enabled by default.

> Please read the Security Bulletin [S2-081](https://cwiki.apache.org/confluence/display/WW/S2-081) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133638: Execute and Wait Interceptor lets the Token Interceptor accept a token the application did not issue {#a20261130-s2082}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 or 6.13.0 to mitigate potential security
vulnerability in applications using the
[Execute and Wait Interceptor](https://struts.apache.org/core-developers/execute-and-wait-interceptor) together
with the Token Interceptor or the Token Session Interceptor.

> Please read the Security Bulletin [S2-082](https://cwiki.apache.org/confluence/display/WW/S2-082) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133639: Javatemplates plugin writes additional tag attributes without HTML escaping {#a20261130-s2083}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 or 6.13.0 to mitigate potential security
vulnerability in applications rendering the UI tags with the [Javatemplates plugin](https://struts.apache.org/plugins/javatemplates/).

> Please read the Security Bulletin [S2-083](https://cwiki.apache.org/confluence/display/WW/S2-083) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133640: Incomplete fix for CVE-2026-104712: disproportionate response size when rendering BigDecimal request parameters {#a20261130-s2084}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 or 6.13.0 to mitigate potential security
vulnerability in applications that bind request parameters to java.math.BigDecimal properties and render them
as text through the property tag or a form field.

> Please read the Security Bulletin [S2-084](https://cwiki.apache.org/confluence/display/WW/S2-084) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133641: Disproportionate expansion of BigDecimal request parameters in the number tag and localized messages {#a20261130-s2085}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 or 6.13.0 to mitigate potential security
vulnerability in applications that bind request parameters to java.math.BigDecimal properties and render them
with the number tag or pass them into localized messages.

> Please read the Security Bulletin [S2-085](https://cwiki.apache.org/confluence/display/WW/S2-085) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133642: Action mapped from a path that differs from the one the servlet container authorized {#a20261130-s2086}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 or 6.13.0 to mitigate potential security
vulnerability in applications that restrict access to actions by URL pattern in front of Struts, such as a
`security-constraint`, a URL-pattern filter or a reverse-proxy rule.

> Please read the Security Bulletin [S2-086](https://cwiki.apache.org/confluence/display/WW/S2-086) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133643: doubleselect tag writes a value into the page script without script escaping {#a20261130-s2087}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 or 6.13.0 to mitigate potential security
vulnerability in applications using the [doubleselect tag](https://struts.apache.org/tag-developers/doubleselect-tag)
with the `doubleMultiple` attribute.

> Please read the Security Bulletin [S2-087](https://cwiki.apache.org/confluence/display/WW/S2-087) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 30 November 2026 - CVE-2026-133644: HTTP method restriction declared on an action's default method is not enforced {#a20261130-s2088}

The Apache Struts group recommends upgrading to Apache Struts version 7.5.0 to mitigate potential security
vulnerability in applications that place an [HTTP method annotation](https://struts.apache.org/core-developers/action-configuration)
on an action's default method. The 6.x line does not carry this fix; the bulletin describes a workaround for it.

> Please read the Security Bulletin [S2-088](https://cwiki.apache.org/confluence/display/WW/S2-088) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 26 November 2026 - Apache Struts version 7.5.1 General Availability {#a20261126}

The Apache Struts group is pleased to announce that Apache Struts version 7.5.1 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

This is a fast-track release with a single fix: request parameters bound to String properties keep their leading
and trailing whitespace again, as they did before 7.5.0.

Please read the [Migration Guide]({{ site.wiki_url }}/Struts+6.x.x+to+7.x.x+migration) to find more details about
how to adopt a new version.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+7.5.1) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 7.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Java 17 and JakartaEE.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 20 November 2026 - Apache Struts version 7.5.0 General Availability {#a20261120}

The Apache Struts group is pleased to announce that Apache Struts version 7.5.0 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

Please read the [Migration Guide]({{ site.wiki_url }}/Struts+6.x.x+to+7.x.x+migration) to find more details about
how to adopt a new version.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+7.5.0) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 7.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Java 17 and JakartaEE.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 20 November 2026 - Apache Struts version 6.13.0 General Availability {#a20261120-6130}

The Apache Struts group is pleased to announce that Apache Struts version 6.13.0 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+6.13.0) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 6.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Servlet API 3.1, JSP API 2.1, and Java 8.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 5 October 2026 - CVE-2026-104711: OGNL injection in the legacy RESTful action mapper {#a20261005-s2075}

The Apache Struts group recommends upgrading to Apache Struts version 7.4.0 or 6.12.0 to mitigate potential security
vulnerability in applications configured to use the legacy
[RESTful action mapper](https://struts.apache.org/core-developers/restful-action-mapper). Struts 7 is affected only
when the OGNL allowlist is disabled; it is enabled by default.

> Please read the Security Bulletin [S2-075](https://cwiki.apache.org/confluence/display/WW/S2-075) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 5 October 2026 - CVE-2026-104712: Disproportionate response size when rendering BigDecimal request parameters {#a20261005-s2076}

The Apache Struts group recommends upgrading to Apache Struts version 7.4.0 or 6.12.0 to mitigate potential security
vulnerability in applications that bind request parameters to java.math.BigDecimal properties and render them
through the Struts tag library.

> Please read the Security Bulletin [S2-076](https://cwiki.apache.org/confluence/display/WW/S2-076) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 5 October 2026 - CVE-2026-104713: Unbounded request body read in the REST plugin {#a20261005-s2077}

The Apache Struts group recommends upgrading to Apache Struts version 7.4.0 or 6.12.0 to mitigate potential security
vulnerability in applications using the [REST plugin](https://struts.apache.org/plugins/rest/).

> Please read the Security Bulletin [S2-077](https://cwiki.apache.org/confluence/display/WW/S2-077) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 5 October 2026 - CVE-2026-104714: Shared message formatter exposes date and time values across concurrent requests {#a20261005-s2078}

The Apache Struts group recommends upgrading to Apache Struts version 7.4.0 or 6.12.0 to mitigate potential security
vulnerability in applications whose [localized messages](https://struts.apache.org/core-developers/localization)
format a date or time argument.

> Please read the Security Bulletin [S2-078](https://cwiki.apache.org/confluence/display/WW/S2-078) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 2 October 2026 - Apache Struts version 7.4.0 General Availability {#a20261002}

The Apache Struts group is pleased to announce that Apache Struts version 7.4.0 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

Please read the [Migration Guide]({{ site.wiki_url }}/Struts+6.x.x+to+7.x.x+migration) to find more details about
how to adopt a new version.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+7.4.0) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 7.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Java 17 and JakartaEE.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 2 October 2026 - Apache Struts version 6.12.0 General Availability {#a20261002-6120}

The Apache Struts group is pleased to announce that Apache Struts version 6.12.0 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+6.12.0) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 6.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Servlet API 3.1, JSP API 2.1, and Java 8.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 14 August 2026 - CVE-2026-73631: Shared parsing state in the JSON plugin {#a20260814-s2070}

The Apache Struts group recommends upgrading to Apache Struts version 7.3.0 to mitigate potential security
vulnerability when populating actions from a JSON request body with the
[JSON plugin](https://struts.apache.org/plugins/json/). Only Struts 7.2.1 is affected.

> Please read the Security Bulletin [S2-070](https://cwiki.apache.org/confluence/display/WW/S2-070) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 14 August 2026 - CVE-2026-73632: Shared serialization state in the JSON plugin {#a20260814-s2071}

The Apache Struts group recommends upgrading to Apache Struts version 7.3.0 to mitigate potential security
vulnerability when using the SMD / JSON-RPC support of the
[JSON plugin](https://struts.apache.org/plugins/json/). Only Struts 7.2.1 is affected.

> Please read the Security Bulletin [S2-071](https://cwiki.apache.org/confluence/display/WW/S2-071) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 14 August 2026 - CVE-2026-73633: Unbounded read of a JSON request body {#a20260814-s2072}

The Apache Struts group recommends upgrading to Apache Struts version 7.3.0 or 6.11.0 to mitigate potential security
vulnerability when populating actions from a JSON request body with the
[JSON plugin](https://struts.apache.org/plugins/json/).

> Please read the Security Bulletin [S2-072](https://cwiki.apache.org/confluence/display/WW/S2-072) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 14 August 2026 - CVE-2026-73634: Unbounded read of a Content Security Policy violation report {#a20260814-s2073}

The Apache Struts group recommends upgrading to Apache Struts version 7.3.0 or 6.11.0 to mitigate potential security
vulnerability in applications that expose an endpoint collecting Content Security Policy violation reports.

> Please read the Security Bulletin [S2-073](https://cwiki.apache.org/confluence/display/WW/S2-073) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 14 August 2026 - CVE-2026-73635: Unbounded growth of localized-text caches driven by the request locale {#a20260814-s2074}

The Apache Struts group recommends upgrading to Apache Struts version 7.3.0 or 6.11.0 to mitigate potential security
vulnerability affecting [localized-text](https://struts.apache.org/core-developers/localization) lookups when no fixed
locale is configured.

> Please read the Security Bulletin [S2-074](https://cwiki.apache.org/confluence/display/WW/S2-074) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

#### 1 August 2026 - Apache Struts version 7.3.0 General Availability {#a20260801}

The Apache Struts group is pleased to announce that Apache Struts version 7.3.0 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

Please read the [Migration Guide]({{ site.wiki_url }}/Struts+6.x.x+to+7.x.x+migration) to find more details about
how to adopt a new version.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+7.3.0) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 7.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Java 17 and JakartaEE.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 1 August 2026 - Apache Struts version 6.11.0 General Availability {#a20260801-6110}

The Apache Struts group is pleased to announce that Apache Struts version 6.11.0 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+6.11.0) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 6.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Servlet API 3.1, JSP API 2.1, and Java 8.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 15 June 2026 - Apache Struts version 7.2.1 General Availability {#a20260615}

The Apache Struts group is pleased to announce that Apache Struts version 7.2.1 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

Please read the [Migration Guide]({{ site.wiki_url }}/Struts+6.x.x+to+7.x.x+migration) to find more details about
how to adopt a new version.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+7.2.1) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 7.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Java 17 and JakartaEE.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 25 May 2026 - Apache Struts version 6.10.0 General Availability {#a20260525}

The Apache Struts group is pleased to announce that Apache Struts version 6.10.0 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+6.10.0) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 6.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Servlet API 3.1, JSP API 2.1, and Java 8.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 27 April 2026 - Apache Struts version 6.9.0 General Availability {#a20260427}

The Apache Struts group is pleased to announce that Apache Struts version 6.9.0 is available as a "General Availability"
release. The GA designation is our highest quality grade.

The Apache Struts is an elegant, extensible framework for creating enterprise-ready Java web applications.
The framework has been designed to streamline the full development cycle, from building, to deploying,
to maintaining applications over time.

> Please read the [Version Notes]({{ site.wiki_url }}/Version+Notes+6.9.0) to find more details about performed
> bug fixes and improvements.

**All developers are strongly advised to perform this upgrade.**

The 6.x series of the Apache Struts framework has a minimum requirement of the following specification versions:
Servlet API 3.1, JSP API 2.1, and Java 8.

Should any issues arise with your use of any version of the Struts framework, please post your comments to the user list,
and, if appropriate, file [a tracking ticket]({{ site.jira_url }}).

You can download this version from our [download](download.cgi#struts-ga) page.

#### 11 January 2026 - CVE-2025-68493: XXE vulnerability in XWork component {#a20260111}

The Apache Struts group recommends upgrading to at least Apache Struts version 6.1.1 to mitigate potential security
vulnerability.

> Please read the Security Bulletin [S2-069](https://cwiki.apache.org/confluence/display/WW/S2-069) to find more
> details about this security vulnerability

**All developers are strongly advised to perform this upgrade.**

You can download the latest version from our [download](download.cgi#struts-ga) page.

<p class="pull-right">
  Skip to: <a href="announce-2025">Announcements - 2025</a>
</p>

<p class="pull-left">
  <strong>Next:</strong>
  <a href="kickstart">Kickstart FAQ</a>
</p>
