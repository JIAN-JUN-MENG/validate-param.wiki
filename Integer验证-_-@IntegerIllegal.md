 **@IntegerIllegal** 

 **作用** 

验证字段是否是整型,并是否在范围内

 **参数** 

- `start（选填）` : 最小长度,大于等于 默认Integer最小值 `start = "1"`

- `end（选填）` : 最大长度,小于等于 默认Integer最大值 `end = "10"`

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 

    
```
@IntegerIllegal
private String intNum;

@IntegerIllegal(start = 1,end = 10)
private String intScopeNum;
```


