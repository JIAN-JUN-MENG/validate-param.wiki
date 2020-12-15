 **@ModelIllegal** 

 **作用** 

验证当前修饰字段是否是实体对象（非 List,Map,String),并要对实体对象中字段进行验证

 **参数** 

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 


- 当 ParamTestModelDto 实体中字段包含验证注解,需求添加 @ModelIllegal 注解

- 当需要验证对象不能为空,加上 @RequireField 字段
    
```
@ModelIllegal
@RequireField
private ParamTestModelDto paramTestModelDto;
```
