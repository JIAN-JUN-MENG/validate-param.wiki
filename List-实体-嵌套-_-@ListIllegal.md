 **@ListIllegal** 

 **作用** 

验证当前修饰字段是否是List<实体>对象,并要对List实体对象中字段进行验证

 **参数** 

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 


- 当 List<ParamTestModelDto> 、实体中字段包含验证注解,需要添加 @ListIllegal 注解

- 当需要验证List不能为空,加上 @RequireField 字段
    
```
@ListIllegal
@RequireField
private List<ParamTestModelDto> paramTestModelDtoList;
```
