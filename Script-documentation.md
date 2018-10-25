All SMP panels are defined with JavaScript, which is:
- Implemented via Mozilla SpiderMonkey engine (ESR60).
- Conformant with ECMAScript 2018 (with the exception of modules and some RegExp features).
- Has built-in ActiveX support (so `Microsoft.XMLHTTP` can be used for network access).
- Has various extensions for managing foobar2000 and interacting with WinAPI.
- Has no built-in web browser-specific objects: e.g. XMLHttpRequest, Web Workers API and etc.

Full documentation can be found in `docs` sub-folder inside your `foo_spider_monkey_panel` installation (e.g. `foobar2000/user-components/foo_spider_monkey_panel/docs`):
- `html`: contains HTML documentation, which is organized, has proper formatting, has hyperlinks and etc. `index.html` is the main page.
- `js`: contains JSDoc documentation, which is mainly designed for [[IDE integration|Integration in Visual Studio Code, IntelliJ Idea and WebStorm]] (that is for type checking, auto-completition and so on).
___
#### Table of Contents
- [Handling foobar2000 events](#handling-foobar2000-events)
- [Controlling foobar2000 and accessing WinAPI](#controlling-foobar2000-and-accessing-winapi)
- [Web access and file system access](#web-and-file-system-access)
- [Samples](#samples)
___
### Handling foobar2000 events

Foobar2000 and panel events are translated to callback invocations, for example: 
- `new track being played` event from fb2k will invoke `on_playback_new_track(new_track_handle)` function from user script, if such function was defined.
- `panel's size has changed` > `on_size(width, height)`; 
- `mouse moved` > `on_mouse_move(x, y, mask)`

### Controlling foobar2000 and accessing WinAPI

SMP provides a lot of JavaScript extensions to simplify the work with foobar2000, which are divided in the following namespaces:

- `fb`: functions for controlling foobar2000 and accessing it's data.
- `gdi`: functions for working with graphics. Most of them are wrappers for Gdi and GdiPlus methods.
- `plman`: functions for managing foobar2000 playlists.
- `console`: has only one method `log`, which is used for logging messages to foobar200 console.
- `utils`: various utility functions.
- `window`: functions for working with the current SMP panel and accessing it's properties.

### Web and file-system access

Built-in `ActiveX` support further expands the range of available features and allows for easy file-system and web access:
- `Microsoft.XMLHTTP`: this object can be used in place of `XMLHttpRequest` for web access.
- `FileSystemObject`: used for file-system access (see [MSDN documentation](https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/windows-scripting/6kxy1a51(v%3dvs.84))).

Example:
```javascript
var xmlhttp = new ActiveXObject('Microsoft.XMLHTTP');
```

### Samples

SMP includes some samples which demonstrate it's API usage (see `samples` sub-folder of your `foo_spider_monkey_panel` installation):
- `samples/basic`: basic short examples.
- `samples/complete`: feature complete and feature rich samples created by [marc2003](https://github.com/marc2k3/smp_2003).
