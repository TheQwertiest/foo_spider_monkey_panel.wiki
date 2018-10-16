SMP JavaScript interface can be integrated in various IDE for early error detection, auto-completion and type-checking.  

### Instructions
- [Visual Studio Code](https://code.visualstudio.com/download): 
   - Either add a comment to the top of your file pointing to `foo_spider_monkey_panel.js` interface file:
     ```javascript
     /// <reference path="./../../docs/js/foo_spider_monkey_panel.js">
     ```
   - Or add a `jsconfig.json` file in the root of your Visual Studio Code project with the path to interface directory:
     ```json
     {
         "include": [
             "./../../docs/js/*.js"
         ]
     }
     ```
- IntelliJ [Idea Ultimate](https://www.jetbrains.com/idea/download/#section=windows)/[WebStorm](https://www.jetbrains.com/webstorm/download/#section=windows):  
   - `File`>`Settings`>`Languages`>`JavaScript`>`Libraries`>`Add...`>`+`>`Attach Directories...`> Choose `foo_spider_monkey_panel\docs\js` directory.  
<p style="padding=100px;"><details style="color:blue;font-size:46px;"><summary style="color:blue;font-size:46px;">Screenshot</summary><p>

![IntelliJ integration](https://github.com/theqwertiest/foo_spider_monkey_panel/wiki/images/intellij_integration.png)
</details><p>
