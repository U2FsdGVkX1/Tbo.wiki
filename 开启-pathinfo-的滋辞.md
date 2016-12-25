Tbo 需要 PHP 的 pathinfo 滋辞，所以说本文就来说明如何开启睾贵的 pathinfo

**

首先需要打开你的 php.ini，搜索 ```cgi.fix_pathinfo ``` 将其改为 1

```
cgi.fix_pathinfo = 1
```

**

> nginx

更改你的 nginx.conf

```
location ~ \.php {
     fastcgi_pass   127.0.0.1:9000;
     fastcgi_index  index.php;
     fastcgi_split_path_info ^(.+\.php)(.*)$;
     fastcgi_param  PATH_INFO $fastcgi_path_info;
     fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
     include        fastcgi_params;
}
```

> apache

you need nginx.org