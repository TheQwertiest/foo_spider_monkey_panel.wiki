- Replace old headers:
<details><summary>Before</summary><p>

```
// ==PREPROCESSOR==
// @name "MyScript"
// @author "Me"
// @version "1.2.3"
// @import "%fb2k_path%\path\to\script1.js"
// @import "%fb2k_path%\path\to\script2.js"
// @feature "dragdrop"
// ==/PREPROCESSOR==
```
</p></details>
<details><summary>After</summary><p>

```
window.DefinePanel('MyScript', {author: 'Me', version: '1.2.3', features: {drag_n_drop: true} });
include(fb.FoobarPath + 'path\\to\\script1.js');
include(fb.FoobarPath + 'path\\to\\script2.js');
```
</p></details><br/>

- Remove `.toArray()` and `.Dispose()` methods:
<details><summary>Before</summary><p>

```
var artists = tfo.EvalWithMetadbs(handle_list).toArray();
var artist = artists[0];
```
</p></details>
<details><summary>After</summary><p>

```
var artists = tfo.EvalWithMetadbs(handle_list);
var artist = artists[0];
```
</p></details><br/>

- Replace `FbMetadbHandleList.Item(i)` calls with `FbMetadbHandleList[i]`:
<details><summary>Before</summary><p>

```
var items = plman.GetPlaylistItems(plman.ActivePlaylist);
var item = items.Item(0);
```
</p></details>
<details><summary>After</summary><p>

```
var items = plman.GetPlaylistItems(plman.ActivePlaylist);
var item = items[0];
```
</p></details><br/>

- If there are errors about unknown methods or properties, make sure that corresponding methods and properties have the valid case:
<details><summary>Before</summary><p>

```
Console.Log('Log message');
var items = plman.getPlaylistItems(plman.activePlaylist);
```
</p></details>
<details><summary>After</summary><p>

```
console.log('Log message')
var items = plman.GetPlaylistItems(plman.ActivePlaylist);
```
</p></details><br/>

- Some methods have more rigorous error checks, so you'll have to pass the valid arguments:
<details><summary>Before</summary><p>

```
menu.CheckMenuRadioItem(StartIndex, StartIndex, StartIndex + (checked ? 0 : 1)); ///< out of bounds error
```
</p></details>
<details><summary>After</summary><p>

```
if (checked) {
    menu.CheckMenuRadioItem(StartIndex, StartIndex, StartIndex);
}
```
</p></details><br/>