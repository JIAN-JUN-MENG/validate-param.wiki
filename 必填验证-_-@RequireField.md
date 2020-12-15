 **@RequireField** 

 **作用** 

添加该注解,字段为必填项

 **参数** 

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 

    
```
@RequireField
private String requireField;

@RequireField(description = "自定义参数不符合规范的描述")
private String requireFieldDesc;
```


