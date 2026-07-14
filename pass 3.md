```php
$is_upload = false;
$msg = null;
if (isset($_POST['submit'])) {
    if (file_exists(UPLOAD_PATH)) {
        $deny_ext = array('.asp','.aspx','.php','.jsp');
        $file_name = trim($_FILES['upload_file']['name']);
        $file_name = deldot($file_name);//删除文件名末尾的点
        $file_ext = strrchr($file_name, '.');
        $file_ext = strtolower($file_ext); //转换为小写
        $file_ext = str_ireplace('::$DATA', '', $file_ext);//去除字符串::$DATA
        $file_ext = trim($file_ext); //收尾去空

        if(!in_array($file_ext, $deny_ext)) {
            $temp_file = $_FILES['upload_file']['tmp_name'];
            $img_path = UPLOAD_PATH.'/'.date("YmdHis").rand(1000,9999).$file_ext;            
            if (move_uploaded_file($temp_file,$img_path)) {
                 $is_upload = true;
            } else {
                $msg = '上传出错！';
            }
        } else {
            $msg = '不允许上传.asp,.aspx,.php,.jsp后缀文件！';
        }
    } else {
        $msg = UPLOAD_PATH . '文件夹不存在,请手工创建！';
    }
}
```
阿帕奇服务器的漏洞：
![[Pasted image 20260702122809.png]]
看到这一部分会发现 阿帕奇服务器会将php3,phtml,php都当作php进行解析
![[Pasted image 20260702123053.png]]
直接上传就行 将1.php转换为1.php3让阿帕奇服务器解析即可
![[Pasted image 20260702141129.png]]这部分上传之后 可以发现能够上传成功 打开也可以 之后的步骤就是选择中国蚁剑进行攻击 不再赘述
#如何配置阿帕奇服务器 
默认的阿帕奇不会解析php3 需要配置文件
PS:由于之前修改太多 我修改阿帕奇成2.4.43版本
在配置文件中 我的位置在这里
"D:\phpstudy\phpstudy_pro\Extensions\Apache2.4.43\conf\vhosts\0localhost_80.conf"
这个是127.0.0.1网站的配置文件位置
在其中
`<VirtualHost _default_:80>`
    `DocumentRoot "D:/phpstudy/phpstudy_pro/WWW"`
    `FcgidInitialEnv PHPRC "D:/phpstudy/phpstudy_pro/Extensions/php/php7.3.4nts"`
    ==`AddHandler fcgid-script .php .php3`==
    ==`FcgidWrapper "D:/phpstudy/phpstudy_pro/Extensions/php/php7.3.4nts/php-cgi.exe"` ==
  `<Directory "D:/phpstudy/phpstudy_pro/WWW">`
      `Options FollowSymLinks ExecCGI`
      `AllowOverride All`
      `Order allow,deny`
      `Allow from all`
      `Require all granted`
	  `DirectoryIndex index.php index.html`
  `</Directory>`
  `ErrorDocument 400 /error/400.html`
  `ErrorDocument 403 /error/403.html`
  `ErrorDocument 404 /error/404.html`
  `ErrorDocument 500 /error/500.html`
  `ErrorDocument 501 /error/501.html`
  `ErrorDocument 502 /error/502.html`
  `ErrorDocument 503 /error/503.html`
  `ErrorDocument 504 /error/504.html`
  `ErrorDocument 505 /error/505.html`
  `ErrorDocument 506 /error/506.html`
  `ErrorDocument 507 /error/507.html`
  `ErrorDocument 510 /error/510.html`
`</VirtualHost>`
上面的高亮部分是要修改的 让阿帕奇能够解析php3

在httpd.config中是要配置的
![[Pasted image 20260702142005.png]]
其中的
LoadModule fcgid_module modules/mod_fcgid.so	是一定要不加注释的
[[中国蚁剑利用]]
