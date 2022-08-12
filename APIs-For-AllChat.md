# AllChat 's APIs Doc

## Register and Login System

### Register api

* 主体

{
 "type":"register",
 "user":用户名,
 "password":密码
}

* 返回

1. 错误 用户已存在！ reqtype=uff_err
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




