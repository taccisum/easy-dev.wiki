## 简介
easy-dev默认集成了Swagger作为系统生成API文档的第三方框架。

## 如何使用

### 如何查看API文档
与Swagger本身的方式一致。启动应用后，通过{host}:{port}/{context}/swagger-ui.html页面即可查看。

### 如何为一个API编写文档
使用Swagger官方提供的[Swagger Annotations](https://github.com/swagger-api/swagger-core/wiki/annotations)来编写API文档即可。

### 相关配置
easy-dev不止是简单地集成了Swagger，还对其做了一些适用Spring-Boot风格的封装，因此可以通过配置文件来对Swagger进行配置：
**application.yml**(prefix: easy-dev.web.swagger)

- enable`bool|true`: 是否启用swagger
- base-package`string|"cn.tac"`: 包扫描路径
- title`string`: 文档标题
- version`string`: 文档版本
- show-env`bool|true`: 在文档中展示当前环境
- show-uptime`bool|true`: 在文档中展示应用启动时间
- global-operation-parameters`map<string, ParameterProperties>`: 全局的操作参数，会在每一个api中出现
  - modelRef`string|"string"`: 类型
  - parameter-type`string|"query"`: 参数类型，可以为[path, query, body, header, form]
  - required`bool|false`: 是否必填项
  - default-value`string`: 默认值
  - description`string`: 描述
  - hidden`bool|false`: 是否隐藏

