jQuery 设置同步请求

```javascrpt


let urls = 'http://www.baidu.com'

// GET
let data = $.ajax({ url: urls,type: 'GET',,async: false});

// POST
let data = $.ajax({ url: urls,type: 'POST',data: { id: id},async: false});


```
