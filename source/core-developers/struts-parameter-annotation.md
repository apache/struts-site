---
layout: default
title: StrutsParameter Annotation
parent:
    title: Annotations
    url: annotations
---

# StrutsParameter Annotation
{:.no_toc}

* Will be replaced with the ToC, excluding a header
{:toc}

`@StrutsParameter` is a security annotation that marks which fields and methods in your Action class can receive values from user requests.

Why it matters: by default (when annotations are required), Struts will only inject request parameters into fields or setter methods that have this annotation. This prevents attackers from setting values on fields you didn't intend to expose.

## Where authorization applies

As of Struts 7.2.0 the `@StrutsParameter` authorization is enforced across every
channel that can populate an action from request data:

- [Parameters Interceptor](parameters-interceptor.html) — request parameters
  (default, governed by `struts.parameters.requireAnnotations`).
- [Chaining Interceptor](chaining-interceptor.html) — value-stack copying during
  action chaining (opt-in via `struts.chaining.requireAnnotations`).
- [Alias Interceptor](alias-interceptor.html) — its raw-request-parameter fallback follows
  `struts.parameters.requireAnnotations` like the Parameters Interceptor; copying a value already
  resolved on the stack follows `struts.chaining.requireAnnotations` like the Chaining Interceptor
  (since Struts 7.5.0 — see [Parameter Authorization](alias-interceptor.html#parameter-authorization)).
- [Cookie Interceptor](cookie-interceptor.html) — cookie values.
- [JSON](../../plugins/json) and [REST](../../plugins/rest) plugins — per-property
  authorization performed during deserialization, so an unauthorized property is not set on
  the target object. This covers the properties the deserializer binds **by name**; in the
  REST plugin a Jackson any-setter is covered only when you opt in — see
  [Jackson any-setters](#jackson-any-setters) below.

### The member that receives the value

A parameter name is resolved against the value stack, which can hold more than one object, for example a `ModelDriven`
model above the action. Struts first checks the annotation on the member the name is expected to reach. Since Struts
7.6.0 it also checks the member OGNL actually uses on an object in the value stack while the value is bound
([WW-5993](https://issues.apache.org/jira/browse/WW-5993)). If that member does not belong to the model and is not
annotated with a sufficient `depth`, the value is not bound. Nested objects need no annotations of their own: the
`depth` on the getter that leads to them covers them, as before.

The check covers request parameters, cookies and aliases. An alias is checked when its value comes from a request
parameter, or from the value stack with `struts.chaining.requireAnnotations` enabled. Action chaining and the JSON and
REST plugins do not use this check. It is on by default, only has an effect when `struts.parameters.requireAnnotations`
is enabled, and skips non-nested names when `struts.parameters.requireAnnotations.transitionMode` is enabled.

If a value stops binding after an upgrade to 7.6.0, enable `devMode` in development. The refused member and its class
are then logged as an error, and also added as an action message when the object is `ValidationAware`, as `ActionSupport`
is. Without `devMode` the refusal is logged at debug level. If a request is meant to set that member, annotate it with an
appropriate `depth`. To bind without the check while you prepare the application, turn it off:

```xml
<constant name="struts.parameters.requireAnnotations.enforceOnResolvedMember" value="false"/>
```

An annotated getter that returns the action itself does not cover the action's other members. With `getSelf()` returning
`this`, `self.name` binds only if `setName` is annotated too, with a `depth` that covers the whole name:
`@StrutsParameter(depth = 1)`. Prefer sending `name` directly.

### Creator-bound properties

Up to Struts 7.2.1 the REST plugin's authorization wrapper covered only properties Jackson populates through a setter,
a field or a builder. Properties bound through a **constructor** — Java records, `@JsonCreator` constructors and
`@ConstructorProperties` — were deserialized on a path that bypassed the wrapper entirely, so with
`struts.parameters.requireAnnotations` enabled a record-typed value anywhere in a REST request body was populated with
no authorization check at all. This is fixed in Struts 7.3.0, see
[WW-5642](https://issues.apache.org/jira/browse/WW-5642).

Creator-bound properties are now authorized like any other property, by their path. Values that are not authorized are
redacted — the component is left unset rather than taking the client-supplied value — and if a record's own constructor
rejects that (a compact constructor calling `Objects.requireNonNull`, or `FAIL_ON_NULL_FOR_PRIMITIVES`), the whole
object under construction is dropped instead of failing the request.

If a REST action relied on record-typed request-body properties binding without annotations, they now need authorizing
the same way as any nested object: `@StrutsParameter(depth = ...)` on the getter that reaches them, or a `ModelDriven`
model. Otherwise those values silently stop arriving.
{:.alert .alert-warning}

### REST body properties are matched by their Java name

The REST plugin authorizes a request-body property against the Java member Jackson writes to — the
field, or the bean property its setter is named after — not against the name used on the wire. A
member renamed with `@JsonProperty`, `@JsonAlias` or a `PropertyNamingStrategy` is authorized by the
annotation on that member. Up to Struts 7.3.0 the wire name was used, so a renamed annotated member
was rejected as unannotated ([WW-5715](https://issues.apache.org/jira/browse/WW-5715)).

Since Struts 7.4.0 two more REST paths are checked like any other property:

- the id property of a type using a property-based `@JsonIdentityInfo`
  ([WW-5727](https://issues.apache.org/jira/browse/WW-5727));
- a polymorphic (`@JsonTypeInfo`) property that is mergeable and already holds a value. The body is no longer merged
  into the existing value; the property is replaced through the authorized path, so the body must carry the type id
  ([WW-5726](https://issues.apache.org/jira/browse/WW-5726)).

### Jackson any-setters

A class that declares a Jackson any-setter — `@JsonAnySetter` on a method, on a field, or on a
`@JsonCreator` parameter — tells Jackson to route **every otherwise-unknown key** in the request body
to that member. The REST plugin's authorization wrapper covers the properties Jackson binds by name;
by default an any-setter is not wrapped, so keys arriving through it are set without an
`@StrutsParameter` check, even with `struts.parameters.requireAnnotations` enabled.

Since Struts 7.4.0 you can bring any-setters under authorization by setting
`struts.rest.anySetter.requireAnnotations` to `true`
([WW-5712](https://issues.apache.org/jira/browse/WW-5712)). The setting defaults to `false` for compatibility and,
like the rest of REST body authorization, takes effect only when `struts.parameters.requireAnnotations` is enabled.
With it on, an any-setter receives keys only when the method or field carries
`@StrutsParameter(allowDynamicKeys = true)`:

```java
@StrutsParameter(allowDynamicKeys = true, depth = 1)
@JsonAnySetter
public void setExtra(String key, Object value) {
    extras.put(key, value);
}
```

`depth` limits how deeply nested each dynamic key's value may be: `depth = 0` accepts scalar values only, `depth = 1`
also accepts an object or array one level deep. A key whose any-setter is unannotated, or whose value is nested deeper
than allowed, is dropped. An any-setter on a `@JsonCreator` parameter rejects every key. Rejected keys are logged as
one WARN per any-setter and reason, not one per key. `allowDynamicKeys` has no effect on ordinary request parameters.

```xml
<constant name="struts.rest.anySetter.requireAnnotations" value="true"/>
```

An any-setter beneath an **unauthorized parent** is unreachable either way: the parent is rejected first and its whole
subtree is skipped. `@JsonUnwrapped` is a named property, so it is unaffected by this.

With `struts.rest.anySetter.requireAnnotations` left at `false`, declaring an any-setter on a class bound from a REST
request body is the application accepting arbitrary names and values off the wire — the same decision as binding a
`Map`, and it deserves the same scrutiny. Enable the setting, do not declare an any-setter on a request-bound class, or
narrow what the method accepts before storing it.
{:.alert .alert-warning}

## ModelDriven actions

When an action implements `ModelDriven` and the [Model Driven
Interceptor](model-driven-interceptor.html) has pushed the model onto the value
stack, the **model** — not the action — is the authorization target, and the
model's members are exempt from the annotation requirement. The whole model is
bindable, including its nested properties, whether or not any of its fields or
accessors carry `@StrutsParameter`.

This follows from what the interface declares: returning an object from
`getModel()` designates that object as the request surface. The model has
been the authorization target since Struts 7.0.0.

The exemption holds on **every** input channel listed above — request
parameters, JSON bodies and REST bodies alike — because they all resolve the
authorization target the same way. It is not a JSON- or REST-specific behavior.

The exemption applies only when the action itself implements `ModelDriven` *and*
the object being populated is its model or, for a JSON body, the bean the
interceptor's `root` points to: by configuring `root` you choose to expose that
bean. On an action that does not implement `ModelDriven`, a `root`
bean is not exempt, and each member it binds still requires `@StrutsParameter`.
See [Annotations and the `root` object](../plugins/json/#annotations-and-the-root-object).

The exemption lifts the annotation requirement only. The other parameter-name
checks — accepted and excluded name patterns, and `ParameterNameAware` — still
apply to a model's parameters as they do to an action's.

### The action's own members are not exempt

Since Struts 7.4.0 the exemption covers the model, or the bean the JSON
interceptor's `root` points to, but not the action's own members. A parameter
name is resolved against the whole value stack, which holds the action underneath
the model, so a name can land on a property of the action itself; that property
needs `@StrutsParameter` exactly as it would on any other action. The decision is
made in this order:

1. the model declares the property — bound, no annotation needed;
2. the action declares the property — bound only if it is annotated;
3. neither declares it — bound, to keep models that resolve properties through a
   custom OGNL accessor (a `Map`-backed model, for instance) working. This says
   nothing about the action: it only means introspection found no member of that
   name on either object. Since Struts 7.5.0, if another object further down the
   value stack would take the parameter — for example the previous action left
   there by a `chain` result — that object is held to the `@StrutsParameter`
   requirement instead.

Because the model is checked first, a model property that shadows an action
property of the same name binds without an annotation, matching how OGNL resolves
the name against the top of the stack.

Before 7.4.0 every parameter sent to a `ModelDriven` action was exempt, including
those reaching the action's own unannotated setters. An application relying on
that must either annotate those setters or enable
`struts.parameters.requireAnnotations.transitionMode=true`, which exempts
non-nested parameters on `ModelDriven` actions as well while the annotations are
added — see the [security guide](../../security/#defining-and-annotating-your-action-parameters).
{:.alert .alert-warning}

Because the entire model is bindable, a `ModelDriven` model should be a request
DTO carrying only the fields the action intends to accept from a request, never
a domain or persistence entity. If you need member-level control over what is
bindable, use action properties annotated with `@StrutsParameter` rather than
`ModelDriven`.
{:.alert .alert-warning}

## Usage

The placement of the `@StrutsParameter` annotation is crucial and depends on how you want to populate your action properties.

- **On a public setter method:** Place the annotation on a setter method when you want to populate the property with a value from the request. Since Struts 7.4.0 this includes fluent setters that return a value instead of `void`; before, an annotation on a fluent setter was ignored ([WW-5709](https://issues.apache.org/jira/browse/WW-5709)). This applies to:
    - Simple types (String, int, boolean, etc.).
    - Checkboxes (single or multiple values).
    - Collections and Maps, when you are populating the whole collection/map from the request.

- **On a public getter method:** Place the annotation on a getter method when you want to allow populating the properties of the object (or objects) returned by the getter. The `depth` parameter controls how deep into that object graph population is allowed — see [Understanding the `depth` parameter](#understanding-the-depth-parameter) below. This is typically used for complex objects or collections of complex objects.

- **On a public field:** For simple types, you can place the annotation directly on the public field as a shorthand for a setter annotation.

## Understanding the `depth` parameter

When you annotate a getter, `depth` limits how far Struts may traverse the object
graph reachable from that getter while applying request parameters. **Each
navigation step counts as one level** — following a property *or* indexing into a
collection or map.

To find the value you need, count the segments after the annotated property in the
request expression:

| Request expression      | Annotated getter | Steps beyond the getter        | Required `depth` |
|-------------------------|------------------|--------------------------------|------------------|
| `user.name`             | `getUser()`      | `.name`                        | `1`              |
| `user.address.city`     | `getUser()`      | `.address` → `.city`           | `2`              |
| `users[0].name`         | `getUsers()`     | `[0]` → `.name`                | `2`              |

The key point for collections and maps: **indexing into the collection is itself a
level.** Reaching a property of a collection element therefore always costs one more
level than reaching the same property on a plain object. This holds even when the
element type is a flat POJO with only simple fields — populating `contents[0].title`
still needs `depth = 2` (one level to reach the element, one more to reach its
property), not `depth = 1`.

In the annotation's own terms, `depth` is *the number of periods or brackets that
may appear in the parameter name*. The default is `depth = 0`, which permits only
setters and fields directly on the action class. Reaching a property of a returned
object needs `depth = 1` or more; reaching a property of an object held in a
collection or map needs `depth = 2` or more.

## Examples

### Simple field

Annotating the field:
```java
public class MyAction {
    @StrutsParameter
    public String username;  // ✅ Can receive request parameter
}
```
Annotating the setter:
```java
public class MyAction {
    private String username;
    @StrutsParameter
    public void setUsername(String username) {
        this.username = username;
    }
}
```

### Checkbox

For a single checkbox, the annotation must be on the setter.
```java
public class MyAction {
    private boolean myCheckbox;

    @StrutsParameter
    public void setMyCheckbox(boolean myCheckbox) {
        this.myCheckbox = myCheckbox;
    }
    // ... getter
}
```

### Collections

#### Populating a collection of simple types

When populating a collection of simple types (e.g., from a checkbox list), annotate the setter.
```java
public class MyAction {
    private List<String> mySelection;

    @StrutsParameter
    public void setMySelection(List<String> mySelection) {
        this.mySelection = mySelection;
    }
    // ... getter
}
```

This covers the case where the whole collection is assigned at once (name
`mySelection`, `depth = 0`), as a checkbox list submits it.

When the collection is instead populated **element by element** through indexed
names — `mySelection[0]`, `mySelection[1]` — the annotation must be on the
**getter** with `depth = 1`, because each element path contains one bracket.
```java
public class MyAction {
    private List<String> mySelection;

    @StrutsParameter(depth = 1)
    public List<String> getMySelection() {
        return mySelection;
    }
    // ... setter
}
```

A request body such as `{"mySelection":["A","B"]}` is handled differently by the two
plugins that read one:

- The [REST plugin](../../plugins/rest) assigns the whole collection through the
  setter, as a checkbox list does, so the annotated setter is enough. The same holds
  for an array or a `Map` of simple types.
- The [JSON plugin](../../plugins/json) checks the property itself (`mySelection`)
  and then each element (`mySelection[0]`), so it needs **both** the annotated setter
  and the getter annotated with `depth = 1`. With only the setter annotated the
  collection is assigned empty.

In both plugins the property itself is checked against the setter first, so
annotating only the getter binds nothing from a request body.
```java
public class MyAction {
    private List<String> mySelection;

    @StrutsParameter(depth = 1)
    public List<String> getMySelection() {
        return mySelection;
    }

    @StrutsParameter
    public void setMySelection(List<String> mySelection) {
        this.mySelection = mySelection;
    }
}
```

When populating properties of objects that are already in a collection, annotate the
getter. Because reaching an element's property requires indexing into the collection
*and then* following the property, this needs `depth = 2` (see
[Understanding the `depth` parameter](#understanding-the-depth-parameter)).
```java
public class MyAction {
    private List<User> users; // assume this is initialized in the constructor or elsewhere

    @StrutsParameter(depth = 2)
    public List<User> getUsers() {
        return users;
    }
    // ...
}
```
This allows requests like `users[0].name=John`. Note that `depth = 2` is required
even when `User` is a flat object with only simple properties — the extra level pays
for indexing into the collection, not for nesting within the element.

The same rule applies to JSON and REST payloads: a body such as
`{"users":[{"name":"John"}]}` populates `users[0].name`, so the `getUsers()` getter
must be annotated with `depth = 2` for the nested value to be accepted. Annotating
only the setter is not enough — the JSON/REST authorization checks the getter when
descending into the collection's elements — and neither is annotating only the
getter: for a request body the `users` property itself is checked against the setter.

### Complex object

#### Populating the object itself

To populate the whole object from the request (e.g., using a custom type converter), annotate the setter.
```java
public class MyAction {
    private User user;

    @StrutsParameter
    public void setUser(User user) {
        this.user = user;
    }
    // ... getter
}
```

#### Populating properties of a complex object

To populate the properties of a complex object, annotate the getter.
```java
public class MyAction {
    private User user = new User();

    @StrutsParameter(depth = 1)
    public User getUser() {
        return user;
    }
}
```
This allows requests like `user.name=John`. A JSON or REST request body such as
`{"user":{"name":"John"}}` also needs the annotated setter from the previous
section: for a body the `user` property itself is checked against the setter
before its properties are checked against the getter.
