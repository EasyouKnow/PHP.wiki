ERROR 1045 (28000): Access denied for user 'ODBC'@'localhost' (using password: NO)

ERROR 1045 (28000): Access denied for user 'ODBC'@'localhost' (using password: YES)

1、找到配置文件my.ini  ，然后将其打开，可以选择用记事本打开

2、打开后，搜索mysqld关键字
找到后，在mysqld下面添加skip-grant-tables，保存退出。
PS：若提示不让保存时，可以将该文件剪切到桌面，更改保存后再复制到mySQL目录下

3、保存后重启mySQL

4、然后运行cmd
输入mysql -u root -p就可以不用密码登录了，出现password：的时候直接回车可以进入。