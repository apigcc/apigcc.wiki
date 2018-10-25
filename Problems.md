1. 解决自定义的argumentResolve。 配置忽略某种参数类型 （实现有难度）
2. 多个接口公用一个请求参数，如 add update，update 多一个id，解决方案是 自定义注释 @ignore ？
3. postman脚本
4. 哪些参数必传，哪些非必传
5. 增加对jsonProperty的支持，解决字段名与参数名不一致的情况。
6. 增加对JSR 303的支持，标注字段校验情况
7. 对Spring内置对象ResponseEntity，ModelAndView，Model的支持。
8. 生成的文档自动上传
9. 对公共响应码的支持 @responseCode
10. 格式化的文档说明，写在Application的类注释，或者配置类注释，或者错误码类注释 @readme
11. 某些controller不生成文档的功能
12. 模拟数据的模拟值
13. 对ModelAttribute的支持