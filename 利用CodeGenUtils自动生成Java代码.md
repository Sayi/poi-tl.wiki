`CodeGenUtils`提供了静态方法generateJavaObject返回String格式的Java代码作为渲染数据的模型。
默认会优化模板名称，采用驼峰结构，使用@Name注解字段。

注意：模板名称不能是数字开头。
```
@Test
public void testCodeGen(){
	XWPFTemplate template = XWPFTemplate.compile("~/complex.docx");
	System.out.println(CodeGenUtils.generateJavaObject(template, "package com.deepoove.poi.tl.datasource;", "MyData"));
}
```