## Prerequisites

 - Windows 7 or later.
 - Visual Studio 2017.
 - Git client (e.g. https://desktop.github.com/). Must be present in %PATH%.
 - Git LFS extension (https://github.com/git-lfs/git-lfs/releases/latest). Execute `git lfs install` after installation.
 - Python 2.+ (https://www.python.org/downloads/windows/). Must be present in %PATH%.
 - 7-Zip (https://www.7-zip.org/download.html). Must be present in %PATH%.

## Building foo_spider_monkey_panel.dll

1. Download this repository.
1. Change current directory to `foo_spider_monkey_panel/scripts`.
1. Prepare submodules:
   - If you want to use pre-built SpiderMonkey, execute `setup.bat`: this script will download and initialize all submodules and will also apply compatibility patches.
   - Otherwise, you can build and use your own Mozilla SpiderMonkey engine binaries (ESR60):
     <details><summary>Instructions</summary><p>
     1. Build from the official <a href="https://github.com/mozilla/gecko-dev/tree/esr60">repository</a>.<br>
     2. Put SpiderMonkey engine binaries and headers in `foo_spider_monkey_panel/mozjs` folder using the following pattern:<br>
        <blockquote>Configuration = Release or Debug<br>
        mozjs / %Configuration% / bin / *.dll<br>
        mozjs / %Configuration% / lib / *.lib<br>
        mozjs / %Configuration% / include / *.h</blockquote>
     3. Execute `setup.bat --skip_mozjs`.
     </p></details>
1. Main solution can be found at `foo_spider_monkey_panel/workspaces/foo_spider_monkey_panel.sln`.
1. Output artifacts will be placed in `foo_spider_monkey_panel/_result/%Configuration%/bin/`.

## Creating .fb2k-component package

1. Change current directory to `foo_spider_monkey_panel/scripts`.
1. Execute `pack_component.bat`: this script will pack all the required files to `foo_spider_monkey_panel/scripts/foo_spider_monkey_panel.fb2k-component`.
   - `pack_component.bat --debug` will create the package from debug binaries.