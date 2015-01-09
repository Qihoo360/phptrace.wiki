* `phptrace`支持哪些PHP版本?
 * 目前已测试支持 `php-5.2.5` – `php-5.6` 所有最新版本， 不包括`phpng`;

* 没有make install, make没有编译PHP扩展？
  * 目前phptrace/Makefile只编译cmdtool(命令行工具)，没有编译PHP扩展, cmdtool暂不支持make install；
  * 编译扩展需要在phpext/ 目录下
    ```
    phpize

    ./configure --with-php-config=/path/to/php-config

    make
    ```
* phptrace工具提示 Sorry, tool internal error(1) ?
  * 目前master版本会出现这一错误提示，新的版本已经删除这一提示；
  * 请确认phptrace的PHP扩展已经成功安装，并且在配置文件php.ini中配置
    ```
    [phptrace] 

    extension=phptrace.so 

    phptrace.enabled = 1
    ```

* 启用phptrace的扩展后，对性能有什么影响?
   * 对性能影响非常微小，完全可以线上使用, 可以参考我们后续的性能测试报告；