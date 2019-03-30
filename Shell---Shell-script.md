### Shell
#### ファイルリストを絶対パスで取得

```shell
$ find [pathname] -print > hoge.txt
```
---

#### 特定の拡張子を絶対パスで取得
```shell
$ find [pathname] -name [filename] -print > hoge.txt
```

ex)

```
$ find ~/DB/Hoge/ -name "*.png", -print > hoge.txt
```
---

#### 文字コード一括変換

- cppファイルを UTF-8 (BOM有り) に変更する場合

    ```shell
    $ find . -name "*.cpp" | xargs nkf -w8 -Lw --overwrite
    ```

- 確認方法

    ```shell
    $ file main.cpp
    main.cpp: UTF-8 Unicode (with BOM) C++ program text, with CRLF line terminators
    ```
---

### Shell script
#### input argument parser

- getoptsを使うと，pythonのargparseみたいなことができる．

- read -pでANSに読み込む

    ```shell
    read -p "ok?[Y/n]" ANS
    case $ANS in
    "" | "Y" | "y" | "yes" | "Yes" | "YES" ) ;;
    * ) echo "canceled." exit;;
    esac
    ```
---

#### shell script内でvirtual envにworkon

- workonでなくactivateを使う

    ```
    source ~/.virtualenvs/$VENV_NAME/bin/activate
    ```

- ちなみに，この戻り値は0でないっぽい．なので，scriptの最初で

    ```
    #!/bin/bash -e
    ```

    とかやってると，勝手にexitする．error messageもでないからハマる．．．

---
#### shell script内でsudo

- 1回sudo passwordを入力すれば，それを使いまわせる．

    ```shell
    read -s -p "[sudo] password for iwai: " sudopwd
    echo $sudopwd | sudo -S apt-get update
    ```

    とか．パイプでsudo コマンドに渡す．-Sオプションが必要．
---

#### function

- 前方に定義する必要がある．書き方は，こんな感じ

    ```shell
    hoge () {
        echo $1 #a
        echo $2 #b
        code
    }

    hoge a b
    ```
    a, bは引数．関数内部では$1, $2とかでアクセス．
---

#### error時に強制終了

- scriptの先頭に -eオプションをつける

    ```
    #!/bin/bash -e
    ```
---

#### error handling

- mkdir, lnとかファイルが存在する場合にerrorとなるコマンドは注意．

    ```shell
    if [! -e <filename or dirname>]; then
        <your command>
    ```

    存在をチェックすること．

