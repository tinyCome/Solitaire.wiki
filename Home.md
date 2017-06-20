# 用户注册
# 用户登录
# 用户登出
# 用户基本信增删改查
# token生成
`getToken`

`getToken()

request:
notify_url:
username:
pwd:

return:
{
"state":"1"
"msg":"ok"
"data":{"token":"a12334b2323232"}
}`
# 系统校验
`checkToken()
request:
{
"token":
"system_secret":
}

return:
{
"state":"1"
"msg":"ok"
"data":{}
}`


