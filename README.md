# Issue description

PyCharm's context menu doesn't suggest imports from neither third party or first party dependencies. If they are
imported manually though, the IDE doesn't report any errors.

When manually importing there are no auto suggestions for the path for first party dependencies. Auto suggestions work
for third party dependencies though.

See IDE and Bazel plugin versions attached at the end of this file. 

## Steps of reproduction

1. Load the project as a Bazel project
2. Go to `project/main.py` and remove the `from project.lib.main_dependency import MainDependency` line
3. Open the context menu for `MainDependency` and see there are no import suggestions for first party dependencies
4. Go to `project/lib/main_dependency.py` and remove the `from pydantic import BaseModel` line
5. Open the context menu for `BaseModel` and see there are no import suggestions for third party dependencies

The repository is a valid Python Bazel repository as Bazel Sync and `bazel run //project:bin` run successfully.

## Images

* Third party dependency doesn't appear in context menu
  ![third-party-dependency-no-suggestion-in-context-menu](imgs/third-party-dependency-no-suggestion-in-context-menu.png)
* Third party dependency correctly resolved if imported manually
  ![third-party-dependency-correctly-resolved-if-imported-manually](imgs/third-party-dependency-correctly-resolved-if-imported-manually.png)
* First party dependency doesn't appear in context menu
  ![first-party-dependency-no-suggestion-in-context-menu](imgs/first-party-dependency-no-suggestion-in-context-menu.png)
* First party dependency correctly resolved if imported manually
  ![first-party-dependency-correctly-resolved-if-imported-manually](imgs/first-party-dependency-correctly-resolved-if-imported-manually.png)
* No auto suggestions for the path when manually importing
  ![no-auto-suggestions-for-path-when-manually-importing](imgs/no-auto-suggestions-for-path-when-manually-importing.png)
* Third party dependencies have auto suggestions for the path
  ![auto-suggestions-for-path-when-manually-importing-for-third-party-dependencies-1](imgs/auto-suggestions-for-path-when-manually-importing-for-third-party-dependencies-1.png)
  ![auto-suggestions-for-path-when-manually-importing-for-third-party-dependencies-2](imgs/auto-suggestions-for-path-when-manually-importing-for-third-party-dependencies-2.png)

# Versions

IDE:
```
PyCharm 2025.2.2
Build #PY-252.26199.168, built on September 18, 2025
Source revision: 7fd6c69de64ef
Runtime version: 21.0.8+9-b1038.71 amd64 (JCEF 122.1.9)
VM: OpenJDK 64-Bit Server VM by JetBrains s.r.o.
Toolkit: sun.awt.X11.XToolkit
Linux 6.8.0-85-generic
Ubuntu 24.04.3 LTS; glibc: 2.39
GC: G1 Young Generation, G1 Concurrent GC, G1 Old Generation
Memory: 3980M
Cores: 24
Registry:
  ide.experimental.ui=true
Non-Bundled Plugins:
  lermitage.intellij.extratci (2025.1.14)
  org.intellij.plugins.hcl (252.26199.7)
  com.anthropic.code.plugin (0.1.11-beta)
  String Manipulation (9.16.0)
  Key Promoter X (2024.2.2)
  com.lawmillenium.narutoprogress (1.3.1)
  elegant-theme (1.3.0)
  com.koxudaxi.ruff (0.0.50)
  org.reloadium (1.5.1)
  com.koxudaxi.pydantic (0.4.19)
  com.github.copilot (1.5.57-243)
  org.jetbrains.bazel (2025.2.5.1)
Current Desktop: ubuntu:GNOME
```

Bazel plugin: 2025.2.5.1
