### nginx-link-function has provided the following functions to achieve the communication with other application service. These functions are built in on top of nginx, it is purely based on nginx.
```c
extern u_char* ngx_link_func_get_header(ngx_link_func_ctx_t *ctx, const char*key);
extern void* ngx_link_func_get_query_param(ngx_link_func_ctx_t *ctx, const char *key);
extern int ngx_link_func_add_header_in(ngx_link_func_ctx_t *ctx, const char *key, size_t keylen, const char *value, size_t val_len );
extern void ngx_link_func_write_resp(
    ngx_link_func_ctx_t *ctx,
    uintptr_t status_code,
    const char* status_line,
    const char* content_type,
    const char* resp_content,
    size_t resp_len
);
```

### For every nginx-link-function linked application, you may apply the functions above to achieve the inter communication between the services. For example authenthication, you may get the userId,token, and etc from headers.

```c
void my_simple_authentication(ngx_link_func_ctx_t *ctx) {

    ngx_link_func_log_info(ctx, "Authenticating");
    char *userId = (char*) ngx_link_func_get_header(ctx, "userId");
    char *userPass = (char*) ngx_link_func_get_header(ctx, "userPass");
    char* userInfoJsonStr = processing(userId, userPass);

    // Once success, you may pass your info to other instance to continue your process 
    ngx_link_func_add_header_in(ctx, "userInfo", sizeof("userInfo")-1, userInfoJsonStr, strlen(userInfoJsonStr));
}
```

From nginx config, you can setup many way to routing your service to another. For example based on the code login above
```nginx
ngx_link_func_lib "/home/taymindis/github/nginx-link-function/t/libcfuntest.so";
location /backend {
    return 200 "Welcome ${arg_userName}";
}
location = /auth {
    internal;
    ngx_link_func_call "my_simple_authentication";
}
location = /my_simple_authentication {
  ngx_link_func_add_req_header userId $arg_userId;
  ngx_link_func_add_req_header userPass $arg_userPass;
  auth_request /auth;
  proxy_pass http://127.0.0.1:${server_port}/backend?userName=$http_userName;
}
```

There are a lot of directive which able to support routing service, such as:

[proxy directive](http://nginx.org/en/docs/http/ngx_http_proxy_module.html)

[mirror directirve](http://nginx.org/en/docs/http/ngx_http_mirror_module.html)

[auth_request](https://docs.nginx.com/nginx/admin-guide/security-controls/configuring-subrequest-authentication/)

[addition directive](http://nginx.org/en/docs/http/ngx_http_addition_module.html)

[ngx_link_func_subrequest](https://github.com/Taymindis/nginx-link-function/wiki/Tips-and-Tricks#10-ngx_link_func_subrequest-directive-for-you-multiple-subrequest-run-parallelasync-or-sequentialsync-using-ngx_link_func_add_header_inctx-or-ngx_link_func_add_req_header-directive-for-communicate-each-service-that-you-have-sub-requesting-to)



_to be continue how it works with mirror and addition directive_


