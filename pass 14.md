```php
function getReailFileType($filename){
    $file = fopen($filename, "rb");
    $bin = fread($file, 2); //只读2字节
    fclose($file);
    $strInfo = @unpack("C2chars", $bin);    
    $typeCode = intval($strInfo['chars1'].$strInfo['chars2']);    
    $fileType = '';    
    switch($typeCode){      
        case 255216:            
            $fileType = 'jpg';
            break;
        case 13780:            
            $fileType = 'png';
            break;        
        case 7173:            
            $fileType = 'gif';
            break;
        default:            
            $fileType = 'unknown';
        }    
        return $fileType;
}

$is_upload = false;
$msg = null;
if(isset($_POST['submit'])){
    $temp_file = $_FILES['upload_file']['tmp_name'];
    $file_type = getReailFileType($temp_file);

    if($file_type == 'unknown'){
        $msg = "文件未知，上传失败！";
    }else{
        $img_path = UPLOAD_PATH."/".rand(10, 99).date("YmdHis").".".$file_type;
        if(move_uploaded_file($temp_file,$img_path)){
            $is_upload = true;
        } else {
            $msg = "上传出错！";
        }
    }
}
```
==上传一个图片马== =>图片中包含木马代码
代码读取文件头的二进制数据判断文件真实类型，而非文件扩展名，简单来说他会通过读取文件头的前两个字节来判断是否是合法的jpg文件
每个文件类型都有特定的头部字节序列（称为魔法书或签名），用于标识文件的真实类型
之前我们可以将5.php后缀改成jpg来绕过，但是文件的内容仍然是恶意代码，这里显然无法通过文件头的检测。这关我们将尝试用图片马的方式来绕过。
==图片马的制作==
*利用cmd命令中的copy*
copy /b 1.jpg+2.jpg 3.jpg =>cmd中将图片1和2合成图片3
步骤：
准备php文件和正常的图片
![[Pasted image 20260711092700.png]]
由于先写好png 会导致vs中无法识别 选择在vs中写
创建一个空png文件
在vs中以16进制打开这个空文件 写木马
最后上传这个文件就行