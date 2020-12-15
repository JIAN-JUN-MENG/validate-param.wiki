 **@PrintParameter** 

 **作用** 

打印接口参数及返回值

 **参数** 

- `description` : 接口描述 `description = "登录"`

 **示例 :** 

    
```
@RequestMapping(method = RequestMethod.POST,value = "login")
@ValidateParameter
@PrintParameter(description = "登录")
public ValidateResult login(HttpServletRequest request, @RequestBody LoginParam loginParam)
{
    return userService.login(request,loginParam);
}
```


