
```
@Data
public class ParamTestDto extends ParamTestDto_father
{
    /**
     * 必填参数注解
     *
     * 参数 : description = 返回描述
     *
     * 备注 :
     */
    @RequireField
    private String requireField;

    /**
     * 必填参数注解
     *
     * 参数 : description = 返回描述
     *
     * 备注 :
     */
    @RequireField(description = "自定义参数不符合规范的描述")
    private String requireFieldDesc;

    /**
     * 特殊必填参数注解
     *
     * 参数 : description = 返回描述
     *
     * 参数 : fieldNames = {"fieldName"}; fieldNames为字段名
     *
     * 参数 : values = {"andOne匹配的值"};
     *
     *  当 andOne = 1时, andTwo andThree 字段必填
     *
     */
    @SpecialAndRequireField(fieldNames = {"andTwo","andThree"},values = {"1"})
    private String andOne;

    /**
     * 特殊必填参数注解
     *
     * 参数 : description = 返回描述
     *
     * 参数 : fieldNames = {"fieldName"}; fieldNames为字段名
     *
     * 参数 : values = {"andOne匹配的值"};
     *
     *  当 andTwo 不为空时, andTwo andThree 字段必填
     *
     */
    @SpecialAndRequireField(fieldNames = {"andOne","andThree"})
    private String andTwo;

    private String andThree;


    /**
     *
     * 参数 values = [@SpecialAndRequireField,@SpecialAndRequireField]
     *
     * 参数 : description = 返回描述
     *
     * 当 andOneOrAndTwo = 1 时 ，andTwo andThree 字段必填
     *
     * 当 andOneOrAndTwo = 2 时 ，andOne 字段必填
     *
     */
    @SpecialAndRequireFieldMany(values = {
             @SpecialAndRequireField(fieldNames = {"andTwo"},values = {"1"})
            ,@SpecialAndRequireField(fieldNames = {"andOne"},values = {"2"})
            },description = "返回描述")
    private String andOneOrAndTwo;



    /**
     * 特殊必填参数注解
     *
     * 参数 : description = 返回描述
     *
     * 备注 : 1: 字段 Or1 , Or2 和 Or3 其中必须有一个不为空
     */
    @SpecialOrRequireField(fieldNames = {"orTwo","orThree"})
    private String orOne;

    private String orTwo;

    private String orThree;

    /**
     * 实体类嵌套参数验证注解 一对一
     *
     * 参数 : description = 返回描述
     *
     * 备注 : 1: 实体字段并加上 @ModelIllegal 注解,才可以继续验证中实体中的字段
     *
     * 对象不能为空,需要加上 @RequireField 字段
     *
     */
    @ModelIllegal
    private ParamTestModelDto paramTestModelDto;

    /**
     * List实体类嵌套参数验证注解 一对多
     *
     * 参数 : description = 返回描述
     *
     * 备注 : 1:List字段并加上 @ListIllegal 注解,才可以继续验证中实体中的字段
     */
    @ListIllegal
    @RequireField
    private List<ParamTestModelDto> paramTestModelDtoList;

    /**
     * 自定义正则参数验证注解
     *
     * 参数 : * reg = 正则, description = 返回描述
     *
     * 备注 : 1: reg 参数必填,需要符合正则规则
     */
    @RegularIllegal(reg = "^1[3|4|5|7|8][0-9]{9}$",description = "xxx符合规范")
    private String reg;

    /**
     * 字符长度参数验证注解
     *
     * 参数 : * start = 最低长度, * end = 最长长度, description = 返回描述
     *
     * 备注 : 1: start,end 参数必填 ,>= start, end <=
     */
    @LengthIllegal(start = 1,end = 10)
    private String length;

    /**
     * Integer类型参数验证注解
     *
     * 参数 : start = 最小值, end = 最大值, description = 返回描述
     *
     * 备注 : 1: >= start , <= end
     */
    @IntegerIllegal
    private String intNum;
    @IntegerIllegal(start = 1, end = 5)
    private String intScopeNum;

    /**
     * Double类型参数验证注解
     *
     * 参数 : start = 最小值, end = 最大值, description = 返回描述
     *
     * 备注 : 1: >= start , <= end
     */
    @DoubleIllegal
    private String douNum;
    @DoubleIllegal(start = 1.5, end = 5.5)
    private String douScopeNum;


    /**
     * Long类型参数验证注解
     *
     * 参数 : start = 最小值, end = 最大值, description = 返回描述
     *
     * 备注 : 1: >= start , <= end
     */
    @LongIllegal
    private String longNum;
    @LongIllegal(start = 1L, end = 5L)
    private String longScopeNum;

    /**
     * Date类型参数验证注解
     *
     * 参数 : format = 日期格式, description = 返回描述
     *
     * 备注 : 1: format 默认等于 "yyyy-MM-dd"
     */
    @DateIllegal
    private String dateDefault;
    @DateIllegal(format = "yyyy-MM-dd HH:mm:ss")
    private String dateCustomer;

    /**
     * 包含有 validateSign 函数,会自动执行验签函数
     *
     * @return
     */
    public Boolean validateSign()
    {
        String sign = "";//获取sign

        //TODO 验签

        return true;
    }

}


/**
 * 父级 参数验证测试 Data transfer object
 *
 * @author MENG
 * @version 2020/3/24
 * @see
 */
@Data
public class ParamTestDto_father
{
    @RequireField
    public String testField;

    public String testField2;
}

/**
 * Model 参数验证测试 Data transfer object
 *
 * @author MENG
 * @version 2020/3/24
 * @see
 */
public class ParamTestModelDto
{
    /**
     * 必填选项
     */
    @RequireField
    private String travelId;

}
```
