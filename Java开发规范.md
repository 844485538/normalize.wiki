## 技术栈规约

|类别|版本|备注|
|--|--|--|
|JDK|8|-|
|Maven|3.x||
|ORM|MyBatis-plus|禁止使用Spring JPA或Hibernate|
|SpringBoot|||


## 命名规范

- 命名使用英文词组合驼峰形式，严禁使用中文拼音或拼音首字母组合命名（专有名词例外）
- groupId，package包名前缀统一为:  com.sxd
- 包名第三位为产品分类名，如com.sxd.xxxx
- 常量命名全大写，单词间下划线分隔。
- 特定标识命名:
    - 领域模型增加类型后缀标识
        - 参数对象后缀为PARAM
        - 返回值对象后缀为VO 
    - 接口实现类添加Impl后缀标识
    - 枚举类添加Enum后缀标识
    - CRUD接口采用统一前缀: get, count, create, delete, update, batchCreate

## 代码编写规范

1. 类、接口、方法、常量统一添加Java Doc标准注释。
2. 废弃的/无用的代码一律直接删除，禁止以注释等方式保留。如需查看历史代码，通过Git的history找回。
3. 接口类中的方法不需添加 public 修饰符
4. if/else/for/while语句后必须使用大括号，即使只有一行代码。(需求总是变化的，一行是暂时的)
5. 方法单一职责: 单个方法代码行数控制在100行以内，超长的需要拆分。
6. 事务处理必须使用 @Transactional(rollbackFor = Exception.class)


```java
package com.normalize.resuful.controller;

/**
 * @Author xxx
 * @Date 2022/3/31
 * @Description
 *
 *      类功能描述
 *
 *      如 云终端 - 终端管理
 */
public class Demo {

    /**
     * 常量描述
     */
    public static final String XXX_XXX = "";

    /**
     * 方法功能描述
     *
     * @param param 参数内容描述
     * @return
     */
    public String methodName(String param){
        return param;
    }

}
```

