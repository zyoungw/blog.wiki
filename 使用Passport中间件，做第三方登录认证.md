## 1 oAuth协议

oAuth协议为用户资源的授权提供了一个安全的、开放而又简易的标准。oAuth的授权不会使第三方触及用户的账号信息（如用户名与密码）,
即第三方无须使用用户的用户名和密码就可以申请获得该用户资源的授权，因此oAUth是安全的。

## 2 说明

本例，使用的是github的第三方授权方式。代码分支在 https://github.com/zyoungw/blog/tree/feature/github-auth

## 3 步骤

1 登陆Github -> Setting -> Developer settings -> OAuth Apps -> 右上角 New OAuth App 

2 填写好对应的 
* Application name （如：_blog_）
* Homepage URL （如：_http://localhost:3000_）
* Authorization callback URL （如：_http://localhost:3000/login/github/callback_）
* 点击 register application

3 打开package.json,在项目安装依赖中添加如下， 并执行npm i
"passport": "*",
"passport-github": "*"

在代码中使用Passport 与 Passport-github，并根据刚才注册得到的信息实现相关代码


