```java

package com.deepoove.hooks.web.controller;

import java.io.BufferedOutputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.core.io.Resource;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.RequestContextUtils;

import com.deepoove.poi.XWPFTemplate;

@RestController
@RequestMapping("/download")
public class DownloadController {

    @SuppressWarnings("serial")
    @RequestMapping("/word")
    public void hook(HttpServletRequest request, HttpServletResponse response) throws IOException {
        //不要像这里一样，放在方法里面初始化资源
        Resource resource = RequestContextUtils.getWebApplicationContext(request).getResource("plugin.docx");
        
        Map<String, Object> datas = new HashMap<String, Object>() {
            {
                put("text", "text value");
            }
        };

        //模板引擎
        XWPFTemplate template = XWPFTemplate.compile(resource.getFile()).render(datas);

        //设置Content Type
        String contentType="application/octet-stream";  
        response.setContentType(contentType);  
          
        //设置response的头信息  
        response.setHeader("Content-disposition","attachment;filename=\""+"XXX.docx"+"\"");  
        
        //输出流，便于在servlet下载
        OutputStream out = response.getOutputStream();
        BufferedOutputStream bos = new BufferedOutputStream(out);
        template.write(bos);
        template.close();

        out.flush();
        out.close();
        return;
    }

}

```