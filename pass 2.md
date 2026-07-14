```php
$is_upload = false;
$msg = null;
if (isset($_POST['submit'])) {
    if (file_exists(UPLOAD_PATH)) {
        if (($_FILES['upload_file']['type'] == 'image/jpeg') || ($_FILES['upload_file']['type'] == 'image/png') || ($_FILES['upload_file']['type'] == 'image/gif')) {
            $temp_file = $_FILES['upload_file']['tmp_name'];
            $img_path = UPLOAD_PATH . '/' . $_FILES['upload_file']['name']            
            if (move_uploaded_file($temp_file, $img_path)) {
                $is_upload = true;
            } else {
                $msg = '上传出错！';
            }
        } else {
            $msg = '文件类型不正确，请重新上传！';
        }
    } else {
        $msg = UPLOAD_PATH.'文件夹不存在,请手工创建！';
    }
}
```
![[Pasted image 20260701111711.png]]
MIME Type 就是文件在网络传输时的「身份标识」，告诉程序这是什么类型的文件。
本关卡检验http中的字段 可以直接修改
直接上传php文件即可 原理是本关MIME类型位于http请求头位置 可以通过改Content-Type进行修改
步骤：1上传文件，抓包
![[Pasted image 20260701114710.png]]
2.修改参数为image/jpeg
![[Pasted image 20260701114832.png]]
3.发送后和第一关相同步骤
![[Pasted image 20260701115050.png]]
![[Pasted image 20260701115101.png]]
因为后端代码中要求只允许MIME为jpg/png的图片 所以修改参数中的二进制流变为图片
