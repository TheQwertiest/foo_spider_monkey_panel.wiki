## Prerequisites

 - Windows 7 or later.
 - Visual Studio 2017.
 - git client (e.g. GitHub Dekstop).
 - 7zip.

## Building foo_spider_monkey_panel.dll

1. Download this repository.
1. (Optional) Build your own Mozilla SpiderMonkey engine binaries (ESR60):
   1. Build from the official repository [repository](https://github.com/mozilla/gecko-dev/tree/esr60).
   1. Put Spider Monkey engine binaries and headers in `foo-jscript-panel/mozjs` folder using the following pattern:  
     `Configuration = Release or Debug`  
     `mozjs / %Configuration% / bin / *.dll`  
     `mozjs / %Configuration% / lib / *.lib`  
     `mozjs / %Configuration% / include / *.h`
1. Change current directory to `foo-jscript-panel/scripts`.
1. Prepare submodules:
   - If you use pre-built SpiderMonkey, execute `prepare_submodules.bat`: this script will download and initialize all submodules and will also apply compatibility patches.
   - Otherwise, execute `prepare_submodules.bat --skip_mozjs`: this is the same as above, but won't initialize SpiderMonkey dependency.
1. Main solution can be found at `foo-jscript-panel/workspaces/foo_spider_monkey_panel.sln`.
1. Output artifacts will be placed in `foo-jscript-panel/_result/%Configuration%/bin/`.

NOTE:
- `prepare_submodules.bat --init_only` will download and initialize all submodules without modifying them.
- `prepare_submodules.bat --patch_only` will only apply compatibility patches, but will not download not initialize submodules.

## Creating .fb2k-component package

1. Change current directory to `foo-jscript-panel/scripts`.
1. Execute `pack_component.bat`: this script will pack all the required files to `foo-jscript-panel/scripts/foo_spider_monkey_panel.fb2k-component`.
   - `pack_component.bat --debug` will create the package from debug binaries.