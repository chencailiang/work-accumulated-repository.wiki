[《阿里巴巴Java开发规约》插件使用详细指南](https://developer.aliyun.com/article/225500)  

### 补充规范
#### 类注释规范  
每个类/文件都需要按照如下样式添加注释：  

```
/**
 * @author Xiong Zhijun
 * @since  2018/09/10
 */
```
* author：开发人员的姓名，用姓名的汉语拼音
* since：第一次编写这个类的日期
eclipse/idea 编辑器可以设置模板，这样在每次创建类/文件的时候可以自动生成
```
/**
 * @author Xiong Zhijun
 * @since  ${DATE}
 */
```
#### 编码规范
开发同学需要在IDEA开发环境安装Alibaba Java Coding Guidelines插件。大家以统一的编码风格提交代码。原则上，插件暴露出来的Blocker和Critical都需要解决后，才能合入master。