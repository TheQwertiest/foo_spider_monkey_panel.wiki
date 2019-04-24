It is rather simple to migrate your script from `foo_jscript_panel` to `foo_spider_monkey_panel`: you only need to perform all the steps listed below.  
Most of these can be automated by using `Find & Replace` command in your favourite text editor.

#### Replace old headers:
<details><summary>Before</summary><p>

```javascript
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

```javascript
window.DefinePanel('MyScript', {author: 'Me', version: '1.2.3', features: {drag_n_drop: true} });
include(fb.FoobarPath + 'path\\to\\script1.js');
include(fb.FoobarPath + 'path\\to\\script2.js');
```
</p></details>

#### Remove `.toArray()` and `.Dispose()` methods:
<details><summary>Before</summary><p>

```javascript
var artists = tfo.EvalWithMetadbs(handle_list).toArray();
var artist = artists[0];
tfo.Dispose();
```
</p></details>
<details><summary>After</summary><p>

```javascript
var artists = tfo.EvalWithMetadbs(handle_list);
var artist = artists[0];
```
</p></details>

#### Replace `FbMetadbHandleList.Item(i)` calls with `FbMetadbHandleList[i]`:
<details><summary>Before</summary><p>

```javascript
var items = plman.GetPlaylistItems(plman.ActivePlaylist);
var item = items.Item(0);
```
</p></details>
<details><summary>After</summary><p>

```javascript
var items = plman.GetPlaylistItems(plman.ActivePlaylist);
var item = items[0];
```
</p></details>

#### Replace `plman.PlaylistRecyclerManager` with `plman.PlaylistRecycler`; replace calls to it's properties:  `Name`>`GetName`, `Content`>`GetContent`:
<details><summary>Before</summary><p>

```javascript
var playlist_name = plman.PlaylistRecyclerManager.Name(i);
var playlist_content = plman.PlaylistRecyclerManager.Content(i);
```
</p></details>
<details><summary>After</summary><p>

```javascript
var playlist_name = plman.PlaylistRecycler.GetName(i);
var playlist_content = plman.PlaylistRecycler.GetContent(i);
```
</p></details>

#### Add `window.ID` argument to `fb.DoDragDrop`:
<details><summary>Before</summary><p>

```javascript
fb.DoDragDrop(cur_playlist_selection, g_drop_effect.copy);
```
</p></details>
<details><summary>After</summary><p>

```javascript
fb.DoDragDrop(window.ID, cur_playlist_selection, g_drop_effect.copy);
```
</p></details>

#### If there are errors about unknown methods or properties, make sure that corresponding methods and properties have the valid case:
<details><summary>Before</summary><p>

```javascript
Console.Log('Log message');
var items = plman.getPlaylistItems(plman.activePlaylist);
```
</p></details>
<details><summary>After</summary><p>

```javascript
console.log('Log message');
var items = plman.GetPlaylistItems(plman.ActivePlaylist);
```
</p></details>

#### Some methods have more rigorous error checks, so you'll have to pass the valid arguments:
<details><summary>Before</summary><p>

```javascript
menu.CheckMenuRadioItem(StartIndex, StartIndex, StartIndex + (checked ? 0 : 1)); ///< out of bounds error
```
</p></details>
<details><summary>After</summary><p>

```javascript
if (checked) {
    menu.CheckMenuRadioItem(StartIndex, StartIndex, StartIndex);
}
```
</p></details>