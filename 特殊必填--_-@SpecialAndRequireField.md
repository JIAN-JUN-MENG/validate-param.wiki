 **@SpecialAndRequireField** 

 **作用** 

验证当前修饰字段是否有值,或者等于匹配值,如有值:关联字段必填

 **参数** 

- `fieldNames` : 关联字段 `fieldNames = {"andTwo","andThree"}`

- `values（选填）` : 匹配值 `values = {"1","2"}`

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 


- andNotValue 有值,字段 andTwo,andThree 必填

- andOne = "1" 或者 andOne = "2" 时,字段 andTwo,andThree 必填


```
@SpecialAndRequireField(fieldNames = {"andTwo","andThree"},description = "返回描述")
private String andNotValue;

@SpecialAndRequireField(fieldNames = {"andTwo","andThree"},values = {"1","2"},description = "返回描述")
private String andOne;

private String andTwo;

private String andThree;
```




       