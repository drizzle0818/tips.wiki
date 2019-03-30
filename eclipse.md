### Ecllipse

#### break point
下準備

Window -> Customize perspective -> Command Groups Availability -> Check breakpoints

その後, General->key で "toggle break point"を設定

#### cmakeでeclipse projectの作成 (c++)

```shell
    $ mkdir build
    $ cd build
    $ cmake -G "Eclipse CDT4 - Unix Makefiles" -D CMAKE_BUILD_TYPE=Debug ../
```

Import the created project file into Eclipse

1. Import project using Menu File->Import
1. Select General->Existing projects into workspace:
1. Browse where your build tree is and select the root build tree directory.

    **Keep "Copy projects into workspace" unchecked.**

1. You get a fully functional eclipse project


#### makefile project

1. File -> New -> Makefile Project with Existing Code
1. Project name -> 任意
1. Existing code location -> codeのtop directory)
1. Toolchain for indexer Settings -> Linux GCC
1. Finish
1. Property C/C++ Build -> Build location -> build directory -> makefileのある場所を指定
