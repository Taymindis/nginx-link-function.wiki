## 1. Use pool memory to your response buffer.
```c
char* resp = (char*)ngx_http_c_func_pcalloc(ctx, output.size() + 1);

strcpy(resp, output.c_str());

ngx_http_c_func_write_resp(
    ctx,
    200,
    NULL,
    ngx_http_c_func_content_type_json,
    resp
    );

ngx_http_c_func_log(debug, ctx, "===Done Response===");
```

## 2. How many worker process, how many application initialing
As long as you have N(>1) worker process, your applications will be duplicated N times.
