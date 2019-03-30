

### python environment

#### general setting

  - file -> preferences -> settings -> **user settings**
---

#### python3

  1. F1 -> python: select workspace interpreter -> python3
  1. edit settings.json

  ```shell
      "python.autoComplete.extraPaths": [
      "/usr/lib/python3"
      ],
  ```
---

### c++ environment

#### root folderの選択

  - FILE -> open folder.

  - main.cppのあるフォルダを選択

---

#### cmake

  - F1 -> cmake:configure -> debug
---

#### debug

  - edit F5 -> c++(gdb) -> launch.json

1. specify execute file in **"program":**
1. specify input argment in **"args:"**

    - 各引数は，　"" で囲む必要がある

    ```shell
        "args":["arg1", "arg2"]
    ```
---

#### include path

- edit c_cpp_properties.json (F1 -> c/cpp : edit configuration)

    - specify relative path in "browse" and "path"
    ```shell
        ["${workspaceRoot}/../../include", "${workspaceRoot}/../../src"]
    ```
---

#### intellisence

- edit(add) settings.json (F1 -> preferences : user settings)

    ```shell
        "clang.cxxflags": ["-I${workspaceRoot}/../../include", "-I${workspaceRoot}/../src"]
    ```

    - edit(add) settings.json (users)

    ```shell
        "clang.executable": "clang++"
    ```
---

#### color theme

- edit(add) settings.json (users)
    ```shell
        "workbench.colorTheme": "Monokai"
    ```
---

#### font

- edit(add) settings.json (users)
    ```shell
        // Controls the font family.

        "editor.fontFamily": "Monaco"
        "editor.fontSize": 14,
    ```
