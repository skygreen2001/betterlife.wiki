## FAQ
* 一般来讲：中文字符集都采用UTF-8，但在Ajax发送Json中文数据发现Firefox正常，IE为乱码;
  需要标明：contentType: "application/x-www-form-urlencoded; charset=utf-8",
  解决方法参考：http://91jquery.com/jQuery/1769.html
      jQuery(form).ajaxSubmit({
        url: "ajax.aspx?a=memberlogin",
        type: "post",
        dataType: "json",
        contentType: "application/x-www-form-urlencoded; charset=utf-8",
        success: showLoginResponse
      });

* 网站框架访问样式不正常，发现无法正常加载Css或者Gzip；
    提示：
      内容编码错误
      无法显示您尝试查看的页面，因为它使用了无效或者不支持的压缩格式。
    回答：
      1.清除所有文件带有的BOM.
      2.反置PHP.ini里的zlib output compression设置。
      3.mysql数据库列字段名不能为desc关键字。