 **@LongIllegal** 

 **作用** 

验证字段是否是Long类型,并是否在范围内

 **参数** 

- `start（选填）` : 最小长度,大于等于 默认Long最小值 `start = "1L"`

- `end（选填）` : 最大长度,小于等于 默认Long最大值 `end = "5L"`

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 

    
```
@LongIllegal
private String longNum;

@LongIllegal(start = 1L, end = 5L)
private String longScopeNum;
```


