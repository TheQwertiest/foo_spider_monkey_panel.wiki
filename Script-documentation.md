All SMP panels are defined with JavaScript, which is:
- Implemented via Mozilla SpiderMonkey engine.
- Conformant with ECMAScript 2017 (with the exception of modules).
- Has built-in ActiveX support (so `Microsoft.XMLHTTP` can be used for network access).
- Has various extensions for managing foobar2000 and interacting with WinAPI.
- Has no built-in web browser specific objects: e.g. XMLHttpRequest, Web Workers API and etc.

Full documentation can be found in [docs](../blob/master/component/docs) sub-folder inside your `foo_spider_monkey_panel` installation (e.g. `foobar2000/user-components/foo_spider_monkey_panel/docs`)

#### Table of Contents
- [Handling foobar2000 events](#handling-foobar2000-events)
- [Controlling foobar2000 and accessing WinAPI](#controlling-foobar2000-and-accessing-winapi)
- [Web access and file system access](#web-access-and-file-system-access)
- [Samples](#samples)
___
### Handling foobar2000 events

Foobar2000 and panel events are translated to callback invocations (see [docs/Callbacks.js](../blob/master/component/docs/Callbacks.js) for the full list), for example: 
- `new track being played` event from fb2k will invoke `on_playback_new_track(new_track_handle)` function from user script, if such function was defined.
- `panel's size has changed` > `on_size(width, height)`; 
- `mouse moved` > `on_mouse_move(x, y, mask)`

Note: for performance reasons it's advised to define only those callbacks that you actually need.

### Controlling foobar2000 and accessing WinAPI

SMP provides a lot of JavaScript extensions to simplify the work with foobar2000. All of those are documented in see [docs/js_doc/Interfaces.js](../blob/master/component/docs/js_doc/Interfaces.js).

These extension are divided in the following namespaces:

- `fb`: functions for controlling foobar2000 and accessing it's data.
- `gdi`: functions for working with graphics. Most of them are wrappers for Gdi and GdiPlus methods.
- `plman`: functions for managing foobar2000 playlists.
- `console`: has only one method `log`, which is used for logging messages to foobar200 console.
- `utils`: various utility functions.
- `window`: functions for working with the current SMP panel and accessing it's properties.

### Web access and file system access

Built-in `ActiveX` support further expands the range of available features and allows for easy file system and web access:
- `Microsoft.XMLHTTP`: this object can be used in place of `XMLHttpRequest` for web access.
- `FileSystemObject`: used for file system access (see [MSDN documentation](https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/windows-scripting/6kxy1a51(v%3dvs.84))).

Example:
```javascript
var xmlhttp = new ActiveXObject('Microsoft.XMLHTTP');
```

### Samples

SMP includes some samples which demonstrate it's API usage (see [samples](../blob/master/component/samples) sub-folder of your `foo_spider_monkey_panel` installation):
- [samples/basic](../blob/master/component/samples/basic): basic short examples.
- [samples/complete](https://github.com/marc2k3/smp_2003): feature complete and feature rich samples created by [marc2003](https://github.com/marc2k3/smp_2003).

See [samples/readme.md](../blob/master/component/samples/readme.md) for more info.
