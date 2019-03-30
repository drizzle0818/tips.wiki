### cmakeでeclipse projectの作成 (c++)
```shell
$ mkdir build
$ cd build
$ cmake -G "Eclipse CDT4 - Unix Makefiles" -D CMAKE_BUILD_TYPE=Debug ../
```
---

### vc++用のdirectory階層のあるproject fileを作る
#### ヘッダーは，めんどいので全部取ってくる

```shell
if (MSVC)
  file(GLOB_RECURSE ALL_HEADERS ${CMAKE_CURRENT_SOURCE_DIR}/../include/*.h)

  set(
     HEADER_FILES
     ${ALL_HEADERS})
endif ()
```
---
#### ライブラリにヘッダーを追加するのを忘れずに．
```shell
if (MSVC)
  add_library(${LIBNAME} ${BUILDOP_LIBTYPE} ${SOURCE_FILES} ${HEADER_FILES})
else()
```
---

#### ヘッダーとソースを連結して，処理を行う．
```shell
if (MSVC)
  set (ALL_FILES ${HEADER_FILES} ${SOURCE_FILES})

  foreach(FILE ${ALL_FILES})
     get_filename_component(PARENT_DIR "${FILE}" PATH)

     string(REPLACE ${CMAKE_CURRENT_SOURCE_DIR}/../ "" PARENT_DIR2 "${PARENT_DIR}")
     #message (${PARENT_DIR2})

     # skip src or include and changes /'s to \\'s
     string(REGEX REPLACE "(\\./)?(src|include)/?" "" GROUP "${PARENT_DIR2}")
     string(REPLACE "/" "\\" GROUP "${GROUP}")

     # group into "Source Files" and "Header Files"
     if ("${FILE}" MATCHES ".*\\.cpp")
        set(GROUP "Source Files\\${GROUP}")
     elseif ("${FILE}" MATCHES ".*\\.cc")
        set(GROUP "Source Files\\${GROUP}")
     elseif ("${FILE}" MATCHES ".*\\.c")
        set(GROUP "Source Files\\${GROUP}")
     elseif("${FILE}" MATCHES ".*\\.h")
        set(GROUP "Header Files\\${GROUP}")
     endif()

     source_group("${GROUP}" FILES "${FILE}")
   endforeach()
endif()
```
---

#### main.cppを無視する場合

```shell
if (MSVC)
  set (ALL_FILES ${HEADER_FILES} ${SOURCE_FILES})

  foreach(FILE ${ALL_FILES})
     get_filename_component(PARENT_DIR "${FILE}" PATH)

     string(REPLACE ${CMAKE_CURRENT_SOURCE_DIR}/../ "" PARENT_DIR2 "${PARENT_DIR}")
     if (NOT "${FILE} MATCHES ".*/main.cpp") # <---ここ
       #message (${PARENT_DIR2})

       # skip src or include and changes /'s to \\'s
       string(REGEX REPLACE "(\\./)?(src|include)/?" "" GROUP "${PARENT_DIR2}")
       string(REPLACE "/" "\\" GROUP "${GROUP}")

       # group into "Source Files" and "Header Files"
       if ("${FILE}" MATCHES ".*\\.cpp")
          set(GROUP "Source Files\\${GROUP}")
       elseif ("${FILE}" MATCHES ".*\\.cc")
          set(GROUP "Source Files\\${GROUP}")
       elseif ("${FILE}" MATCHES ".*\\.c")
          set(GROUP "Source Files\\${GROUP}")
       elseif("${FILE}" MATCHES ".*\\.h")
          set(GROUP "Header Files\\${GROUP}")
       endif()

       source_group("${GROUP}" FILES "${FILE}")
     endif()
   endforeach()
endif()
```
---
