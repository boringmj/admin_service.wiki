## IUM传输协议
### 什么是IUM传输协议
IUM传输协议是本人自行开发的一个轻量级对称加密传输协议,它的底层是异或和base64编码,通过key加密需要传输的数据\
一般情况下要求客户端通过IUM加密后,将加密内容放入参数`s`中提交,还需提交`app_id`或`api_id`这类验证id(视情况而定)
### IUM加密原理
key的获取: 将`app_id`或`api_id`这类验证id(视情况而定)的key进行md5处理一次,然后base64编码得出key\
得出key后将各个参数通过“参数=值”的形式用“&”符号链接起来,然后base64加密一次,将base64的内容和key异或一次后再次base64即可得出结果
### IUM加密解密原理
key的获取: 将`app_id`或`api_id`这类验证id(视情况而定)的key进行md5处理一次,然后base64编码得出key\
得出key后base64反向编码一次得到IUM加密内容,然后将得出的内容和key异或一次,最后在反向编码一次异或后的内容即可得出结果
### 注意事项
1. key长度不够请循环使用
1. 具体是POST,GET或者其他方式传参请自行参考单个接口
### IUM加密类源码
这里展示目前最新(最后一次更新: 2020-08-04)的php源码
```
<?php

#class/Encryption

class Encryption
{
    /*
    *简单的异或加密解密,秘钥长度不够会被循环使用
    */
    public function xorEnc($str,$key)
    {
        //预定义结果
        $ret='';
        //取秘钥的md5值
        $key=md5($key);
        $keylen=strlen($key);
        for($i=0;$i<strlen($str);$i++)
        {
            $k=$i%$keylen;
            $ret.=$str[$i]^$key[$k];
        }
        return $ret;
    }

    /*
    *在异或的基础上加强加密强度,暂时取名叫IUM加密
    */
    public function encodeIum($str,$key)
    {
        return base64_encode($this->xorEnc(base64_encode($str),base64_encode(md5($key))));
    }

    /*
    *解密加密的数据
    */
    public function decodeIum($str,$key)
    {
        return base64_decode($this->xorEnc(base64_decode($str),base64_encode(md5($key))));
    }
}

?>
```
