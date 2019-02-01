## SELinux
Чтобы был доступен semanage:
```
yum install policycoreutils-python
```
Про то как установить для папки правила, чтоб не глючило когда меняешь права на файлы:
https://www.dmosk.ru/miniinstruktions.php?mini=selinux-setting

для nginx нужно у папки установить домен httpd_sys_content_t 