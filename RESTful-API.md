## Login
**POST** /login<br>
data:{username:'admin',password:'admin'}<br>
**成功**返回信息：{status:200,user:{一些客户端需要的用户信息}};<br>
**失败**返回信息：{status:http状态码,message:{失败原因}};<br>
