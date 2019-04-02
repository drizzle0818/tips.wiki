### rtags
#### start rdm
```shell
$ rdm &
```

#### compile_commands.json の作成

  a) cmakeで作成
  ```shell
  $ cmake ../ -DCMAKE_EXPORT_COMPILE_COMMANDS=1
  ```

  b) bear (Build EAR) で作成

  1.  https://github.com/rizsotto/Bear からdownload

  1.  install
      cmake, make, make install

  ```shell
  $ bear make
  ```

  c) scan-buildで作成

  1. install
  ```shell
  $ pip install scan-build
  ```
  ```shell
  $ intercept-build make
  ```
 #### rcにコンパイルコマンドを与える
 1. compile_commands.jsonのディレクトリの移動
 1. compile_commands.jsonの読み込み
 ```shell
 $ rc -J .
 ```
 #### irony-modeの設定
 irony-cdb-json-add-compile-commands-pathで, project root, compile_commands.jsonのパスを設定

 再起動

