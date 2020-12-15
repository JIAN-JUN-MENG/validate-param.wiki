 **@DoubleIllegal** 

 **作用** 

验证字段是否是Double类型,并是否在范围内

 **参数** 

- `start（选填）` : 最小长度,大于等于 默认Double最小值 `start = "1.5"`

- `end（选填）` : 最大长度,小于等于 默认Double最大值 `end = "5.5"`

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 

    
```
@DoubleIllegal
private String douNum;

@DoubleIllegal(start = 1.5, end = 5.5)
private String douScopeNum;
```


