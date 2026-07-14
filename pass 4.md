![[Pasted image 20260704194824.png]]
可见位于黑名单的后缀越来越多
接下来就是添加一个.htaccess文件在阿帕奇中
==.htaccess==文件时Apache服务器的一个配置文件：
通过htaccess文件，可以帮我们实现：网页301重定向、自定义404错误页面、改变文件扩展名、允许/阻止特定的用户或者目录的访问、禁止目录列表、配置默认文档等功能。
*1.AddType指令*
==`AddType application/x-httpd-php .html .htm .txt`==
此行配置是让.html、.htm 和.txt 后缀的文件都被当作 PHP 文件解析。
*2.AddHandler指令*
==`AddHandler application/x-httpd-php .html .htm`==
此行配置是让.html 和.htm 后缀的文件由 PHP 解析器处理
*3.SetHandler指令*
==`SetHandler application/x-httpd-php`==
此行配置是让所有文件都当作PHP文件解析。
`AddType application/x-httpd-php .png`
需要把Apache服务器中所有Allowoverride部分全部改成all
然后接下来准备一个htaccess文件 这样的文件可以遵循上面的方式  他们单独的话是可以的 可以实现。htaccess的作用 但是apache默认使用fcgid运行php 所以上面的方法没用 
*fcgid的*
````
AddHandler fcgid-script .png
````
*MIME的*
````
AddType application/x-httpd-php .png
````
强制所有的
````
<FilesMatch ".*">
    SetHandler application/x-httpd-php
</FilesMatch>
````
**步骤**
先将htaccess文件上传
接下来就可以上传一句话木马
蚁剑测试连接
[[中国蚁剑利用]]