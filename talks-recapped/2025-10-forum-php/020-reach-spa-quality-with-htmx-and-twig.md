# Reach SPA Quality with HTMX and Twig

> **Talk Abstract**
>
> Discover how HTMX can transform the way you develop by bringing the power and
> flexibility of Single Page Applications (SPA) to your projects, without
> writing any JavaScript!

_Originally in French_
Speaker: Damien Alexandre
* [Video](https://www.youtube.com/watch?v=wjmCTfVr4Q8)
* [Related article](https://jolicode.com/blog/making-a-single-page-application-with-htmx-and-symfony)

## Recap

Damien Alexandre works at JoliCode and describes HTMX as a small JavaScript
library whose main purpose is to let you avoid writing JavaScript.

The talk is aimed at backend developers.

### The problem with modern web applications

Users expect web applications to behave like native apps: no full-page reloads
when opening an email, instant cart additions, real-time search results.
With plain HTML, you can't do this:
it was designed for links and forms, with full-page navigation, and nothing more.

To bridge the gap, the industry built SPAs.
But with SPAs, there's a cost: the backend stops returning HTML and returns JSON
instead, a JavaScript router manages navigation, a JavaScript rendering engine
replaces the browser's own, client-side state management is needed, and the
team splits into frontend and backend disciplines with an API contract between
them.

Damien calls this the thick client model: HTML is only a rendering target, all
application behavior lives in JavaScript, and everything relies on JSON.

### The HTMX approach

With HTMX, instead of layering a full application framework on top of HTML,
you get the missing capabilities added to HTML itself.
The application state lives entirely on the server, the backend returns HTML,
and there's no separate frontend layer.

This is sometimes called HATEOAS: Hypermedia as the Engine of Application State.

HTMX was created by Carson Gross in 2020 as a rewrite of Intercooler.js (2013).
It gained traction through memes.
The library has zero dependencies, ships as a single file, and weighs 50KB,
compared to jQuery at ~80KB, Unpoly at ~160KB, and Hotwire Turbo at ~200KB.

### Four limitations of HTML

Damien lists four limitations of HTML that you can work around with HTMX:

1. Only `<a>` and `<form>` elements can make HTTP requests.
2. Those requests are only triggered by click and submit events.
3. Only GET and POST are supported, not PUT, DELETE, PATCH, etc.
4. Every response replaces the entire page.

### Core attributes

You use HTMX through HTML attributes,
and with four of them you cover the vast majority of use cases.

**`hx-get`, `hx-post`, `hx-delete`, etc.** declare the HTTP verb and the URL
for an Ajax request.
When a button carries `hx-post="/like/42"`, clicking it sends a POST request
and places the response in the DOM.

**`hx-trigger`** sets the event that fires the request.
The default is sensible: click for buttons, submit for forms.
Any JavaScript event works, including custom ones.
Modifiers add behavior: `once` fires only once, `changed` fires only when the
input value has actually changed, `delay:200ms` debounces, `every 5s` polls.

**`hx-target`** is a CSS selector pointing to the element that will receive
the response.
The response does not have to replace the element that triggered the request.
A button at the bottom of the page can update the navigation menu at the top.

**`hx-swap`** controls how the response is inserted: `innerHTML` (default),
`outerHTML`, `afterend`, `beforeend`, `afterbegin`, `beforebegin`.

### Demos

**Like button.**
A button carries `hx-post="/like/42"` and `hx-swap="outerHTML"`.
The backend saves the toggle to the session and returns only the button
template, with a different CSS class when liked.
If you add an `id` attribute to the button, you get HTMX morphing:
the DOM node is preserved during replacement, so CSS transitions animate
smoothly.
And there's no JavaScript to write.

**Live search.**
An input carries four attributes:
- `hx-get="/search"` to call the search endpoint
- `hx-trigger="input changed delay:200ms"` to debounce keystrokes
- `hx-target="#search-results"` to update only the results list
- `hx-push-url="true"` to keep the address bar in sync, so a page refresh
  restores the same results

On the backend, check the `HX-Request` header (present on all HTMX requests)
to render only the results block, instead of the full layout.

**Boosted navigation.**
Add `hx-boost="true"` to a container, and all links inside it behave like
TurboDrive: instead of a full navigation, the browser makes an Ajax request,
replaces only the `<body>`, merges any changed `<head>` elements, and updates
the history.
That's progressive enhancement: the page still works without JavaScript,
and feels smoother with it.

**Lazy loading.**
Combine `hx-get="/user-block"` with `hx-trigger="load"` to send a request the
moment the element enters the page.
This is useful for pages served from an aggressive cache: the cached page
contains no session-dependent content, and the personalized block (a greeting,
a user badge) is loaded separately on every visit.

**Infinite pagination.**
On the last item in a loop, if there is a next page, add:
- `hx-get="/emojis?page=2"` pointing to the next page
- `hx-trigger="revealed"` to fire when the element enters the viewport
- `hx-swap="afterend"` to append results below rather than replace

When the user scrolls to the bottom of the list, the next page loads
automatically, with just these attributes.

**Forms.**
Add `hx-boost="true"` to a form, and it gets submitted via Ajax, with the
response merged into the page without a full reload,
so you no longer need the PRG (Post/Redirect/Get) pattern.
By default, Symfony validation errors come back with an HTTP 422 status,
and non-2xx responses are ignored by HTMX,
so you need a small configuration to let 422 responses update the DOM:

```html
<meta name="htmx-config" content='{"responseHandling": [{"code":"422", "swap": true}]}'>
```

**Out-of-band swaps.**
With a single Ajax response, you can update multiple independent parts of the
page.
Any element in the response carrying `hx-swap-oob="true"` and matching an `id`
in the page will be swapped into that position, regardless of where the
triggering element is.
For example, when submitting a form, you can update the form itself and a
results panel elsewhere in the layout in one round trip.

**Server-sent events.**
There's an HTMX extension for server-sent events and Mercure:
with two attributes, you can connect a `<div>` to a Mercure hub and render
streamed updates into it.

### Tips

With HTMX, there are several ways to achieve the same result (boost, explicit
attributes, full-page vs partial renders).
Without agreed conventions, the codebase quickly becomes inconsistent,
so Damien recommends settling on one approach as a team, and sticking to it.

At each stage of a request (before request, before swap, after swap),
a JavaScript event is emitted.
That's where you hook any JavaScript you still need to write.
Call `htmx.logAll()` in the browser console to list every event.

In PHPStorm, HTMX is fully supported, and you get a prompt to enable it when an
`hx-*` attribute is detected.

You also need to think differently about error handling:
when a request comes from HTMX, the user gets no visible feedback for a 404 or
500 response.
Damien recommends returning a 200 with a human-readable error message instead.

### When to use HTMX

Damien recommends HTMX for smaller projects, CRUD applications, backend admin
panels, and any application that is mostly forms and text.
Add a handful of attributes to a traditional server-rendered application,
and it already feels noticeably more responsive.

He wouldn't use it for applications with heavy client-side interdependencies,
offline requirements, or spreadsheet-like interfaces where many elements update
simultaneously.

### Hotwire users

If you already use Hotwire with Stimulus, Damien sees no reason to switch to
HTMX, as you can already do the same things with Turbo.
He recommends HTMX to teams that aren't already invested in the Hotwire stack,
and that want to add reactivity without committing to a full frontend layer.

### Q&A

On testing: you test backend responses as usual.
But to check that HTMX swaps the right DOM element in the right place,
you need a real browser, so you still need end-to-end tests with Playwright or
equivalent for full coverage.

On why HTMX is not more widely used in production: Damien's view is that it is
difficult to adopt mid-project once a JavaScript codebase already exists.
It's best to choose it from the start.
He also mentions Unpoly, a competing library with which you get both Ajax
behavior and UI interactions (modals, overlays) in a single package.

On accessibility: you get nothing from HTMX itself.
Damien recommends progressive enhancement, building accessible behavior first
and layering HTMX on top, but the accessibility work is still up to you.
