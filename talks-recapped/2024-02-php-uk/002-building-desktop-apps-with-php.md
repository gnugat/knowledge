# Building Desktop Apps with PHP

> **Talk Abstract**
>
> Have you ever wanted to write a desktop application? Using existing tools?
> Even with PHP? Well this talk is for you! Let me show you NativePHP - a
> Laravel Package that allows you to create desktop applications with PHP code.
> You can make use of native system APIs, clipboard access and more!

Speaker: Marcel Pociot
* [Video](https://www.youtube.com/watch?v=szi9OIef2oU)

## Recap

Marcel Pociot is the CTO at Beyond Code, a three-person company that builds
tools for PHP developers.
One of their products is Tinkerwell, a GUI application for running PHP code in
the context of a local application, similar to `php artisan tinker` but with a
proper interface.
The first version was written in Swift, which meant it was Mac-only.
Users on Windows and Linux asked for support, and rewriting the app natively
for each platform was not viable for a team of three.

### From Electron to PHP

Marcel looked at the two main options for cross-platform desktop apps.
Tauri needs Rust for the backend, and Marcel knew JavaScript but not Rust,
so he picked Electron, where everything is written in JavaScript.

When an Electron application starts, two processes are spawned.
The main process (sometimes called the background process) is written in
JavaScript and has access to Node.js functionality: the filesystem, native UI
elements like the dock and menu bar, and operating system APIs like Touch ID.
The main process spawns a second process called the renderer, which is
essentially a Chromium browser rendering HTML and JavaScript.
Communication between the two happens over inter-process communication (IPC),
which is somewhat cumbersome to use with Electron.

To introduce PHP, the main process spawns `php artisan serve` alongside the renderer.
The renderer is pointed at the local URL instead of a static HTML file.
Communication from PHP back to the main process happens through a lightweight
HTTP API.
That way, the PHP code can access all the native capabilities the main process
exposes.

That leaves distribution.
To ship a PHP application to end users, you'd have to ask them to install the
right PHP version, along with any required extensions and configuration.
Instead, Marcel bundles a statically compiled PHP binary with the application.
It is a single file with everything included, around 21 megabytes, the same
approach used by FrankenPHP and Laravel Herd.
That way, he has full control over the PHP version, extensions, and settings,
without assuming anything about what the user has installed.

Marcel and Simon Hamp turned this idea into NativePHP, a Laravel package.

### Getting started

NativePHP is a Laravel package installed via Composer.
At the time of the talk, only an Electron driver is available
(`nativephp/electron`).
A Tauri driver is in development: with it, there will be no local HTTP server,
and PHP will be called directly via the C library.

After `composer require nativephp/electron`, run `php artisan native:install`
to download the npm dependencies and Electron, and to publish a configuration
file and a service provider.
From there, start the application in development mode with
`php artisan native:serve`, with hot reloading and developer tools available.

### The NativeAppServiceProvider

The service provider is the entry point for configuring the application.
Its `boot` method is called once the native layer is ready.
Here the developer defines how the application starts: window dimensions, title,
minimum size, whether the window should always be on top, which route to display,
and more.
The API is fluent:

```php
Window::open()
    ->width(250)
    ->height(400)
    ->minWidth(200)
    ->minHeight(300)
    ->alwaysOnTop()
    ->title('Hello London')
    ->route('dialogue')
    ->rememberState();
```

`rememberState()` persists the window's position and size between restarts,
which is the behavior users expect from a desktop application.

### Menu bar applications

With NativePHP, you can also build applications that live entirely in the menu
bar, like Tuple or CleanShot, with no dock icon.
To do so, call `MenuBar::create()` instead of `Window::open()`.
The same fluent API applies for width, height, and route.
If the application needs both a dock window and a menu bar icon, add
`showDockIcon()` to keep the dock entry visible alongside the menu bar icon.

### Menus and events

The application menu can be fully customized.
There are helpers for standard submenus (Edit, View, Window), which you can
chain alongside custom entries.
A custom menu item of type `event` dispatches a plain Laravel event when clicked:

```php
Menu::new()
    ->submenu('PHP UK', Menu::new()
        ->event(SettingsClickEvent::class, 'Preferences', hotkey: 'Cmd+,')
        ->separator()
        ->quit()
    )
    ->register();
```

You listen for this event the standard Laravel way.
In the event listener, `Window::open()->id('settings')->route('settings')` opens
a new window.
The ID is important: if a window with that ID is already open, it gets brought
to focus rather than duplicated.

### Settings and real-time cross-window communication

For persisting application state, there's a `Settings` facade,
a simple key-value store.
In the demo, a settings window contains a dropdown for picking a background
color.
When the component mounts, it reads the stored color.
When the color changes, it writes the new value back.

The interesting part is propagating that change to another open window in real
time.
In a web application, you'd need WebSockets for this.
With NativePHP, it's simpler, thanks to Livewire's `native` modifier on event
listeners.
When a value in the `Settings` store changes, a `SettingChanged` event is
dispatched through the Electron layer.
A Livewire component in another window can listen for this event using the
`native` keyword and receive the update immediately, without polling, without
WebSockets, and without writing any JavaScript.

### Screenshot tool and facades

In the demo, Marcel builds a window picker: a full-screen transparent overlay that
highlights whatever window is under the cursor, then takes a screenshot of the
selected window.

NativePHP's `Screen` facade returns the list of connected displays, the current
cursor position, and the currently active windows.
A transparent, always-on-top, frameless, non-movable window is opened at
display dimensions.
As the mouse moves, the component queries the active windows (cached briefly to
avoid hammering the system on every mouse event), finds the topmost one whose
bounds contain the cursor, and positions a colored overlay div at the same
coordinates.
On click, the component calls `screencapture` with the window ID, stores the result in the
clipboard, and closes the picker window.

The `Clipboard` facade exposes the current clipboard contents as text, HTML, or
image.
Combined with Livewire's `wire:poll`, the main window refreshes automatically
after a screenshot is taken and displays the captured image.

As a final flourish, Marcel prints the screenshot to a Bluetooth thermal printer
(a "cat printer") by shelling out to a Python script.
Output from the script that would normally go to Laravel's log file is
redirected to the developer tools console, so you can debug native
integrations easily.

### What else NativePHP supports

Marcel only covers a slice of the feature set in the talk.
At the time of the talk, you can also use NativePHP for:

- File and folder picker dialogues
- Touch ID and other OS authentication APIs
- SQLite via Eloquent with automatic migrations on startup
- Laravel queues with a background worker
- Laravel scheduler running on a per-second interval if needed
- Auto-updater with support for GitHub, S3, and DigitalOcean Spaces
- Global keyboard shortcuts that dispatch Laravel events
- System notifications
- Dock icon progress bars
- Context menus
- Deep linking from other applications
- Events for window lifecycle (minimize, maximize, close, move, mouse position)
