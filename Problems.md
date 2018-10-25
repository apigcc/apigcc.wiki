* 解决自定义的argumentResolve。 配置忽略某种参数类型 （实现有难度）
* 多个接口公用一个请求参数，如 add update，update 多一个id，解决方案是 自定义注释 @ignore ？
* postman脚本
* 哪些参数必传，哪些非必传
* 增加对jsonProperty的支持，解决字段名与参数名不一致的情况。
* 增加对JSR 303的支持，标注字段校验情况
* 对Spring内置对象ResponseEntity，ModelAndView，Model的支持。
* 生成的文档自动上传
* 对公共响应码的支持 @responseCode
* 格式化的文档说明，写在Application的类注释，或者配置类注释，或者错误码类注释 @readme
* 某些controller不生成文档的功能
* 模拟数据的模拟值
* 对ModelAttribute的支持
* 自定义html样式