See [Interfaces.js][Interfaces_JS] for the latest detailed documentation.

## [Unreleased]

Note: despite changing scripting engine to `SpiderMonkey`, the file-system and web access is still provided via ActiveX objects.

### Added
- JavaScript is now conformant to ES2017 standard and has quite a few new features:
   - [ES2015/ES6](http://es6-features.org).
   - [ES2016/ES7](https://medium.freecodecamp.org/ecmascript-2016-es7-features-86903c5cab70).
   - [ES2017/ES8](https://edgecoders.com/whats-new-in-es2017-or-es8-for-javascript-40352b089780).
   - [Full ES2015-ES2017 overview](https://flaviocopes.com/ecmascript/).
- All methods that returned `VBArray` before return a proper JS array now.
- `FbMetadbHandleList` items now can be accessed with [ ] operator.
- Added global `include('path/to/script.js')` method.  
  This method is like `eval(ReadFile('path/to/script.js'))`, but provides better error reporting and might have more features in the future (e.g. script caching; one time include only aka include guard).
- Added `window.DefinePanel()` method.  
  A replacement for the old `==PREPROCESSOR==` header.  
  `window.DefinePanel(panel_name, { author: author_name, version: version_string, features: {drag_n_drop: boolean} } )`.  
  - The second argument and all of it's properties are optional.  
  - `drag_n_drop` is `false` by default.
- Added `utils.CreateHtmlWindow()` method.  
  This method allows the creation of HTML windows rendered by IE8 engine.  
  `utils.CreateHtmlWindow(html_code, { width: window_w, height: window_h, title: window_title, data: callback_data, fn: callback_fn })`.  
  - The second argument and all of it's properties are optional.  
  - `data`: will be saved in `window.stored_data` object and can be accessed from JavaScript executed inside HTML window. This data is read-only and should not be modified.  
  - `fn`: will be saved in `window.stored_function` object and can be accessed from JavaScript as well. This function can have up to 7 arguments and can be used as callback to pass some data back to the caller.

### Breaking changes
| Change | Reason | Workaround |
| ------------- |-------------| ----- |
| Dropped support for Windows XP/Vista (Windows 7 is the minimum requirement) | SpiderMonkey engine and CUI SDK require Windows 7 or higher | Use [foo_jscript_panel](https://github.com/marc2k3/foo_jscript_panel) or upgrade your OS |
| All methods and properties are case-sensitive | Required by ECMAScript standard | Fix the wrong case :) |
| Removed `Dispose()` | Not needed anymore: JS GC destroys those by itself now when corresponding reference count is zero | Remove those methods and assign `null` or `undefined` to variables if needed |
| Removed `toArray()` | Not needed anymore: all corresponding methods return a proper JS array now | Remove those methods |
| Removed `FbMetadbHandleList.Item()` | Not needed anymore: `FbMetadbHandleList` has proper array accessors now | Replace `.Item(i)` with `[i]` |
| Changed `utils.Version` return type: returns `string` instead of `number` | Component uses [semantic versioning](https://semver.org/), which  requires string representation | Remove all version checks - the versioning is different from JSP anyway | 
| Removed old `==PREPROCESSOR==` panel header support | Old header could only be used in the main configure panel and was not a proper JS method | Replace with the following:<br>`window.DefinePanel('Panel Name', { author: 'Author', version: 'Version', features: {drag_n_drop: true\|false}} );` |
| Most methods have much stricter error checks | Before, methods could fail silently without doing anything, which made diagnosing errors unnecessary hard | Fix incorrect calls and arguments |

[Interfaces_JS]: https://github.com/TheQwertiest/foo_spider_monkey_panel/blob/master/component/docs/js_doc/Interfaces.js