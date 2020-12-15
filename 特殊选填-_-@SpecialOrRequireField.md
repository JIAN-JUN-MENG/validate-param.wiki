 **@SpecialOrRequireField** 

 **作用** 

验证当前修饰字段和关联字段,选一必填

 **参数** 

- `fieldNames` : 特殊必填注解数组 `fieldNames = {"orTwo","orThree"}`

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 


- 当 orOne 有值时,字段 orTwo,orThree 可不填

- 当 orTwo 有值时,字段 orOne,orThree 可不填

- 当 orThree 有值时,字段 orOne,orTwo 可不填

    
```
@SpecialOrRequireField(fieldNames = {"orTwo","orThree"},description = "返回描述")
private String orOne;

private String orTwo;

private String orThree;
```
