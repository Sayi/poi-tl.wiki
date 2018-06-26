:warning: **这里是旧版1.2.0文档，最新文档参见[http://deepoove.com/poi-tl/](http://deepoove.com/poi-tl/)**

### Feature:

* 支持文本、本地图片、网络图片、表格Table、有序列表、无序列表、页眉、页脚等模板
* 语法插件化，通过插件自定义新语法，新模板
* 支持自定义文本颜色、字体、字体样式等
* 模板，不仅仅是模板，还是样式模板
* 模板数据的结构支持Map和Object，提供注解@Name
* 高级：通过接口RenderPolicy，指定自己的策略，自定义模板引擎

### Not Feature
* 暂时不支持文本框

### Change log
v1.3.0 2018-06-26
1. 新增语法{{+var}}
2. 新增表格策略 `MiniTableRenderPolicy`
3. BUGFIX

v1.2.0 2017-10-12
1. 新增api：`XWPFTemplate compile(InputStream inputStream)`
2. **不兼容升级：文本模板换行符由原先的\\\n替换成更符合语言的\n**


v1.1.0 2017-09-15
1. 修复老版本office打开表格模板时出错
2. 新增列表字符样式：设置编号颜色、字体、粗体、斜体等

v1.0.0 2017-07-04
1. 以插件的思想进行了重新设计
2. **高度扩展性：语法即插件，像新增插件一样新增语法**
3. 新增工具类BytePictureUtils，便于操作图片的byte[]数据
4. 新增Annotation @Name
5. NiceXWPFDocument新增插入段落insertNewParagraph方法
6. 新增代码生成工具类CodeGenUtils 

V0.0.5 2017-06-30
1. bugfix: 解决0.0.4版本解析模板时CTSignedTwips类加载不到的问题  
2. new feature: 新增列表语法*，支持对有序列表和无序列表的插入 

V0.0.4 2017-06-8
1. 增加新的api:XWPFTemplate.compile  
2. 渲染数据除了支持Map以外，还支持JavaBean渲染 
3. 升级poi组件至最新版本3.16

V0.0.3  2015-04-23
1. 新增表单语法#  
2. 支持表单插入  
2. 渲染器支持对table动态处理DynamicTableRenderPolicy  
3. 支持单元格的合并  
4. 丰富文本样式