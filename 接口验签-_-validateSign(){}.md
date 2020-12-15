
 **作用** 

接口参数对象中包含 validateSign 函数时,调用接口会自动先行调用 validateSign 函数,返回值 boolean, true:验签成功 false:验签失败 

 **示例** 

- 登录接口会执行验签操作

```
@RequestMapping(method = RequestMethod.POST,value = "login")
@ValidateParameter
@PrintParameter(description = "登录")
public ValidateResult login(HttpServletRequest request, @RequestBody LoginParam loginParam)
{
    return userService.login(request,loginParam);
}

public class LoginParam extends ValidateSign
{
    @RequireField
    @RegularIllegal(reg = "^1[3|4|5|7|8][0-9]{9}$")
    private String phone;

    @RequireField
    @Length(start = 6,end = 20)
    private String password;
}

public class ValidateSign
{
    /**
     * 公钥
     */
    public static String publicKey_App2048 = "";

    /**
     * 私钥
     */
    public static String privateKey_App2048 = "";

    /**
     * 字符集
     */
    private static String CHARSET = "UTF-8";

    private static String TYPE = "RSA2";

    public String sign = "";

    /**
     * 包含有 validateSign 函数,会自动执行验签函数
     *
     * @return
     */
    public Boolean validateSign()
    {
        //this.sign
        String sign = "";//获取sign
        
        //TODO 验签 操作
        //return AlipaySignature.rsaCheckV2(Utils.obj2StrMap(this), publicKey_App2048, CHARSET, TYPE);
        
        return true;
    }
}
```
