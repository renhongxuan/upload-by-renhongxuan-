```php
$is_upload = false;
$msg = null;
if(isset($_POST['submit'])){
    $ext_arr = array('jpg','png','gif');
    $file_ext = substr($_FILES['upload_file']['name'],strrpos($_FILES['upload_file']['name'],".")+1);
    if(in_array($file_ext,$ext_arr)){
        $temp_file = $_FILES['upload_file']['tmp_name'];
        $img_path = $_GET['save_path']."/".rand(10, 99).date("YmdHis").".".$file_ext;

        if(move_uploaded_file($temp_file,$img_path)){
            $is_upload = true;
        } else {
            $msg = '上传出错！';
        }
    } else{
        $msg = "只允许上传.jpg|.png|.gif类型文件！";
    }
}
```
观察上面代码 黑名单变成了白名单
传参方式是GET传参
后端拼接文件名格式：save_path+/"随机名字"+"."+图片后缀

由于php版本问题 导致输入后解析出现问题 第12，13关都暂且跳过
步骤：上传一个文件5.jpg 上传之后抓包
在抓包处改路径 添加一个5.php%00
这样解析之后就会成为5.php\0/.jpg这样之后的部分就会被windows删除掉 自动变成5.php
