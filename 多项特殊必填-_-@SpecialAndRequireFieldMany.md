 **@SpecialAndRequireFieldMany** 

 **作用** 

验证当前修饰字段是否有值,或者等于匹配值,如有值:关联字段必填（多项）

 **参数** 

- `values` : 特殊必填注解数组 `values = {@SpecialAndRequireField{},@SpecialAndRequireField{}}） `

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 


- 当 andOneOrAndTwo = "1" 时,字段 andOne 必填

- 当 andOneOrAndTwo = "2" 时,字段 andTwo 必填

    
```
@SpecialAndRequireFieldMany(
        values = {
               @SpecialAndRequireField(fieldNames = {"andOne"},values = {"1"})
               ,@SpecialAndRequireField(fieldNames = {"andTwo"},values = {"2"})
        },description = "返回描述")
private String andOneOrAndTwo;

private String andOne;

private String andTwo;
```
