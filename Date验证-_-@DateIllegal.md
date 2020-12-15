 **@DateIllegal** 

 **作用** 

验证字段是否是Date类型,并是否是符合规则

 **参数** 

- `format（选填）` : 日期格式,默认"yyyy-MM-dd"格式 `format = "yyyy-MM-dd HH:mm:ss"`

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 

    
```
@DateIllegal
private String dateDefault;

@DateIllegal(format = "yyyy-MM-dd HH:mm:ss")
private String dateCustomer;
```


