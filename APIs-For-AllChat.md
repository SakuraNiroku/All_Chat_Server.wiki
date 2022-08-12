# AllChat 's APIs Doc

## 常规错误别名

1. ErrorToken = reqtype=tke_err (Token错误)
2. UserNotFound = reqtype=unf_err (未找到用户错误)
3. UserFound = reqtype=uf_err (用户存在错误)

## Register and Login System

### Register api

* 主体

{
 "type":"register",
 "user":用户名,
 "password":密码
}

* 返回

1. UserNotFound
2. 成功 reqtype=finish


## Login api

* 主体

{
 "type":"login",
 "user":用户名,
 "password":密码
}

* 返回

1. 错误 用户不存在！ reqtype=unf_err
2. 错误 密码错误！ reqtype=pnr_err
3. 成功 reqtype=finish , token=用户身份码，基本所以的操作都需要token

***

## Friend System

### FriendAdd

* 主体

{
 "type":"friendAdd",
 "token":Token,
 "user":好友名
}

* 返回

1. ErrorToken
2. UserNotFound(好友)
3. 成功 reqtype=finish




