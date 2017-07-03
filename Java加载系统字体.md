加载微软雅黑，首先加载系统安装好的雅黑字体，如果没有，则加载服务器的字体文件。
```
public Font loadYaHeiFont(int style, int size){
	Font newFont = null;
	newFont = new Font("Microsoft YaHei", style, size);
	if (newFont.getFontName().contains("YaHei")) return newFont;
	try {
		File file = new File("~/font/MSYH.TTF"");
		if (style == Font.BOLD){
			file = new File("~/font/MSYHBD.TTF"");
		}
		newFont = Font.createFont(Font.TRUETYPE_FONT, file);
		newFont = newFont.deriveFont(style, (float)size);
	} catch (Exception e) {
		logger.error("cannot load locale Microsoftyahei font", e);
		newFont = new Font(Font.MONOSPACED, style, size);
	}
	return newFont;
}
```