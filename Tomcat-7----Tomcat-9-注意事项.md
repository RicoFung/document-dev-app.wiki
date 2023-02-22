/rest/lenjoy/lenjoyOrdersSave/{v100}

【问题】

1.

Tomcat7 正常访问

Tomcat9 会报异常

2.
Postman 正常访问

Appcode 会报异常

【解答】

1.

根据rfc规范，url中不允许有 |，{，}等特殊字符，但在实际生产中还是有些url有可能携带有这些字符，特别是|还是较为常见的。在tomcat升级到8以后，对url字符的检查都变严格了，如果出现这类字符，tomcat将直接返回400状态码

2.

Postman 会自动为url的特殊字符转义，所以使用时需要特别留意

Appcode 一般没有进行转义，所以对接时需要手动转义

