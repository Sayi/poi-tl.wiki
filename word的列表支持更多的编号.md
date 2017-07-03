默认支持很多编号样式：
//1. 2. 3. //A B C //a b c //ⅰ ⅱ ⅲ //Ⅰ Ⅱ Ⅲ //● ● ●

可以通过代码自定义编号样式`Pair.of(STNumberFormat.BULLET, "♬")`,可以定义任何字符编号。
```
new NumbericRenderData(Pair.of(STNumberFormat.BULLET, "♬"), new ArrayList<TextRenderData>() {{
		add(new TextRenderData("df2d4f", "Deeply in love with the things you love."));
		add(new TextRenderData("Deeply in love with the things you love."));
	}});
```