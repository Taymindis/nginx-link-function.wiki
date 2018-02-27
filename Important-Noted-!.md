## Allocate memory to your response buffer before response if the output is not stack memory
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