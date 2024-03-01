> 本章接口为SFTP设置更新维护

# 获取当前设置

> /v6.services.pub.PubSftpConfig/Get

_此操作无参数，传递空的 DavConfig 实体_

> 响应

```json
{
	"user_identity": "25373cff1a764f52893093b6c4976df3",
	"enable_flag": 1,
	"root": "/",
	"write_flag": 1,
	"lock_flag": 1,
	"chunked_flag": 1,
	"path_style": 1,
	"status": 1,
	"username": "65dcc7f4",
	"password": "65dcc7",
        "ssh_key": "...balabala...每行一个",
	"update_ts": 1708968428774
}
```

|     参数    |           说明           |  类型  | 默认值 | 必要参数 |
|:-----------:|:------------------------:|:------:|:------:|:--------:|
|    enable_flag    |    是否开启WebDAV，大于0开启，小于0关闭        | int |    -1   |    否    |
|   root   |        WebDAV根目录        | string |    /   |    是    |
|   username   |        用户名，大于4位小于16位，且只能为[0-9A-Za-z]        | string |    /   |    是    |
|   password   |        密码，大于4位小于16位，且只能为[0-9A-Za-z]         | string |    /   |    是    |


# 更新设置

> /v6.services.pub.PubSftpConfig/Update


|     参数    |           说明           |  类型  | 默认值 | 必要参数 |
|:-----------:|:------------------------:|:------:|:------:|:--------:|
|    enable_flag    |    是否开启WebDAV，大于0开启，小于0关闭        | int |    -1   |    否    |
|   root   |        WebDAV根目录        | string |    /   |    是    |
|   username   |        用户名，大于4位小于16位，且只能为[0-9A-Za-z]        | string |    /   |    是    |
|
> 响应

```json
{
	"user_identity": "25373cff1a764f52893093b6c4976df3",
	"enable_flag": 1,
	"root": "/",
	"write_flag": 1,
	"lock_flag": 1,
	"chunked_flag": 1,
	"path_style": 1,
	"status": 1,
	"username": "3121",
        "ssh_key": "...balabala...每行一个",
	"password": "2301",
	"update_ts": 1708968428774
}
```



# 开启WebDAV

> /v6.services.pub.PubSftpConfig/Enable

_此操作无参数，传递空的 DavConfig 实体_


> 响应

```json
{
	"user_identity": "25373cff1a764f52893093b6c4976df3",
	"enable_flag": 1,
	"root": "/",
	"write_flag": 1,
	"lock_flag": 1,
	"chunked_flag": 1,
	"path_style": 1,
	"status": 1,
	"username": "65dcc7f4",
        "ssh_key": "...balabala...每行一个",
	"password": "65dcc7",
	"update_ts": 1708968428774
}
```


# 关闭WebDAV

> /v6.services.pub.PubSftpConfig/Disable

_此操作无参数，传递空的 DavConfig 实体_


> 响应

```json
{
	"user_identity": "25373cff1a764f52893093b6c4976df3",
	"enable_flag": -1,
	"root": "/",
	"write_flag": 1,
	"lock_flag": 1,
	"chunked_flag": 1,
	"path_style": 1,
	"status": 1,
	"username": "233da3",
	"password": "facw21",
        "ssh_key": "...balabala...每行一个",
	"update_ts": 1708968428774
}
```
