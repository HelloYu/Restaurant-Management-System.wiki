## Login
get /login/:username/:password 
**成功**返回信息：{status:'success',user:{一些客户端需要的用户信息}};
**失败**返回信息：{status:'failure',message:{失败原因}};