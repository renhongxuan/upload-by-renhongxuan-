1. ```php
    function isImage($filename){
        //需要开启php_exif模块
        $image_type = exif_imagetype($filename);
        switch ($image_type) {
            case IMAGETYPE_GIF:
                return "gif";
                break;
            case IMAGETYPE_JPEG:
                return "jpg";
                break;
            case IMAGETYPE_PNG:
                return "png";
                break;    
            default:
                return false;
                break;
        }
    }
    
    $is_upload = false;
    $msg = null;
    if(isset($_POST['submit'])){
        $temp_file = $_FILES['upload_file']['tmp_name'];
        $res = isImage($temp_file);
        if(!$res){
            $msg = "文件未知，上传失败！";
        }else{
            $img_path = UPLOAD_PATH."/".rand(10, 99).date("YmdHis").".".$res;
            if(move_uploaded_file($temp_file,$img_path)){
                $is_upload = true;
            } else {
                $msg = "上传出错！";
            }
        }
    }
    ```
第十六关采用exif_imagetype()函数进行校验
![[Pasted image 20260711184216.png]]
确保exif使用
这关使用 `exif_imagetype` 函数来检测文件的 `MIME` 类型，并返回相应的文件扩展名。
- `Png`图片文件包括8字节：`89 50 4E 47 0D 0A 1A 0A`。即为 `.PNG`。
- `Jpg`图片文件包括2字节：`FF D8`。
- `Gif`图片文件包括6字节：`47 49 46 38 39|37 61` 。即为 `GIF89(7)a`。
- `Bmp`图片文件包括2字节：`42 4D`。即为 `BM`。
也就是说 创建一个php文件 在php文件头上加一个GIF89(7)a就可以伪装成GIF

由于服务器问题 本关先跳过
*方案二*
直接上传之前生成的带木马的图片即可
