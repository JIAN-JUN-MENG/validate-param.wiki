 **@RegularIllegal** 

 **作用** 

验证字段是否符合当前正则规则

 **参数** 

- `reg` : 正则表达式 `reg = "^1[3|4|5|7|8][0-9]{9}$"`

- `description（选填）` : 返回描述,不填返回默认提示 `description = "返回描述"`

 **示例 :** 

    
```
@RegularIllegal(reg = "^1[3|4|5|7|8][0-9]{9}$",description = "xxx符合规范")
private String reg;
```


