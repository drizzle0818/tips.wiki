

### Jupyter

#### password setting

    1. generate configuration file

    ```shell
    $ jupyter notebook --generate-config
    ```

    2. get passwrod hash

    ```shell
    $ python -c 'from notebook.auth import passwd;print(passwd())'
    >>>
    sha1:152704c5513c:0e0781437e7d013892eb7662f5ee5a67b235ec1a
    ```

    3. edit configuration file ('~/.jupyter/jupyter_notebook_config.py')

    下記を追加
    ```shell
    c.NotebookApp.password = 'sha1:152704c5513c:0e0781437e7d013892eb7662f5ee5a67b235ec1a'
    ```

### ctypes debug

#### eclipseのpydev + CDTで可能

    1. pydevのdebug modeで実行

        .soは，CDTでdebugビルドしたものを読み込む

    2. CDTのdebug configurationの作成で"C/C++ Attach to Application"を選択

    3. CDT debug実行

    4. pythonのpidを指定

        attach できない場合, try rootとか出る場合は，gdbをrootで実行

        ```shell
        $ echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
        1. ```

    http://stackoverflow.com/questions/25507911/debug-c-library-from-python-ctypes

    http://askubuntu.com/questions/41629/after-upgrade-gdb-wont-attach-to-process-

#### ipdb + eclipse CDTで可能

    1. 適当にbp()を打つ
        .soは，CDTでdebugビルドしたものを読み込む
    1. CDTのdebug configurationの作成で"C/C++ Attach to Application"を選択
    1. CDT debug実行
    1. pythonのpidを指定

        attach できない場合, try rootとか出る場合は，
        gdbをrootで実行

        ```shell
        $ echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
        ```

#### core dump

    1. segmentation faultが起こった場合，まずcoreをはかせれるようにする

    ```shell
    $ ulimit -c unlimited
    ```

    2. GDBでcoreを読み込み解析

    ```shell
    $ gdb python core
    $ bt
    $ frame 0
    ```

### cythonでEigenの利用

c++ libraryでEigenを使っている場合, cythonでEigenが使えるとDebugしやすい.

#### Eigen matrix / vector class 宣言

    pxdファイルで, 使うMethodとともに宣言

    ```python
         cdef extern from "Eigen/Core" namespace "Eigen":
              cdef cppclass TMatrix "Eigen::Matrix<double, Eigen::Dynamic, Eigen::Dynamic>":
                  TMatrix() except +
                  void resize(int row, int col)
                  int cols()
                  int rows()
                  double& element "operator()"(int i, int j)
                  double coeff(int row, int col)
                  double& coeffRef(int row, int col)
    ```

#### Eigen matrix / vectorへの値の代入

    coeffRefを宣言しても, なぜか代入で怒られる.

    回避方法は, pointerをGetして, 代入.

    ```python
              cdef void _set_matrix_element(self, eigen.TMatrix& mat, int row, int col, double elm):
                  cdef double* mat_ptr = &(mat.coeffRef(row, col))
                  mat_ptr[0] = elm

              cdef eigen.TMatrix _get_eigen_matrix(self, mat):
                  cdef eigen.TMatrix eigen_mat

                  row, col = np.array(mat).shape
                  eigen_mat.resize(row, col)
                  for i in range(row):
                      for j in range(col):
                          self._set_matrix_element(eigen_mat, i, j, mat[i, j])

                  return eigen_mat

    ```
    とやれば, numpy arrayからの変換が実現できる.


### pip (proxy)

```shell
$ sudo pip --proxy=http://proxy.xxxx.co.jp:10080 install [package name] -U
```

### callgraph

#### profile結果の視覚化

    1. install package

    ```shell
    $ sudo pip install pycallgraph
    $ sudo apt-get intall graphviz
    ```

    download [gprof2dot](https://code.google.com/p/jrfonseca/wiki/Gprof2Dot#Download)

    1. execute
    ```shell
    $ python -m cProfile -o profile.pstats mine.py
    $ python gprof2dot -f pstats profile.pstats | dot -Tsvg -o mine.svg
    ```

    1. open svg file by eog.

    * これは, gprofの出力使うから,C++とかでもいける
    * this instruction is based on output of gprof,
    so same process can be used in c++.

### matplotlib

#### key 入力まち（簡単編)

    ```python
    plt.draw()
    plt.waitforbuttonpress()
    ```

#### 画像を複数出す，保存時に余白をなくす
  ```python
  from mpl_toolkits.axes_grid1 import ImageGrid

  fig = plt.figure(1)

  grid = ImageGrid(fig, 111,  # similar to subplot(111)
                   nrows_ncols=(4, 5),  # creates 4x5 grid of axes
                   axes_pad=0.0,  # pad between axes in inch.
                   )

  for i, (metaf, imgf) in enumerate(zip(metalist, imglist)):
      img = dv.draw_meta_from_file(imgf, metaf)[0]
      print os.path.basename(imgf)
      grid[i].imshow(img)
      grid[i].get_xaxis().set_visible(False) <--- 目盛りを非表示
      grid[i].get_yaxis().set_visible(False)

  plt.savefig('./hoge.png', bbox_inches="tight", pad_inches=0.0)  <--- 保存時に余白をなくす
  plt.show()
  ```
