Welcome to the onedrive-cf-index wiki!
如果服务器设置了HTTP重定向到HTTPS，由于CloudFlare CDN默认SSL设置为“Flexible”模式（HTTP请求），这时服务器对于CloudFlare的响应会被加密，从而访问失败并不断重复发送相同请求。访问网站会提示“将您重定向的次数过多”或“ERR_TOO_MANY_REDIRECTS”错误，按提示清除浏览器Cookie也没用。

该问题的正常解决方法，只需调整CloudFlare后台Crypto页面里的SSL设置，改为 Full 或 Full (strict) 模式（前者不验证服务器证书，后者则会）
![CloudFlare CDN SSL设置](https://www.vpsdp.net/wp-content/uploads/cloudflare-redirect-loop.png)
修改很快生效，一般几分钟时间。如果刷新页面还是有问题，清除浏览器缓存后再试。