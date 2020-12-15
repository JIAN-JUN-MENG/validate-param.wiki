 **@LengthIllegal** 

 **作用** 

验证字段长度是否符合规则

 **参数** 

- `start` : 最小长度,大于等于 `start = "1"`

- `end` : 最大长度,小于等于 `end = "10"`

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 

    
```
@LengthIllegal(start = 1,end = 10)
private String length;
```


