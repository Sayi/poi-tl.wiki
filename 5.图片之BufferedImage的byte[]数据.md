Java代码对图像进行操作，进而获得byte[]数据，插入到word模板中。
```
BufferedImage bufferImage = BytePictureUtils.newBufferImage(100, 100);
Graphics2D g = (Graphics2D)bufferImage.getGraphics();
g.setColor(Color.red);
g.fillRect(0, 0, 100, 100);
g.dispose();
bufferImage.flush();

...

new PictureRenderData(100, 120, ".png", BytePictureUtils.getBufferByteArray(bufferImage));

```