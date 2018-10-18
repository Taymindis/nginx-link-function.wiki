## How to create a filtering apps instead of response apps on nginx-c-function

As you can see, in the `ngx_http_c_func_call` command, it allow to put `respTo` argument, and what is this for?

If you put `respTo`, it actually processing your request under rewrite phase, rewrite phase it earlier phase which is not going to respond the content yet but it is help you generate the variable for next phase. For example below, the $myCallResult can be use for next phase. 

```nginx

ngx_http_c_func_call myCall respTo=myCallResult;

```

## From here I will giving the example how benefit of this for, if you are trying to filter something before pass to the endpoint to reduce endpoint heavy anonymous request issue. This might be your choice. I will giving a small example of how it works.


1. Let's config your nginx.conf file

```nginx
 
server {
       listen       8888;
       server_name  somename  alias  another.alias;
      location / {
           root   html;
           index  index.html index.htm;
      }

      ngx_http_c_func_link_lib '/etc/nginx/apps/librequestfilter.so';

      location /proxy_endpoint {
        if ( $arg_rs = "passed" ) {
          return 200 $arg_rs;
        }
        if ( $arg_rs = "failed" ) {
          return 405 $arg_rs;
        }
        return 405 $arg_rs;

      }

      location /proxy_filter {
        ngx_http_c_func_call 'tryRequestFilter' respTo=filterRs;
        proxy_pass http://127.0.0.1:8888/proxy_endpoint?rs=$filterRs;           

      }


       location /livetraffic-service/rest/getRoute {
          access_log  logs/access.log  main;
          return 200 "DONE";
       }

       location /status {
          access_log off;

          vhost_traffic_status_bypass_limit on;
          vhost_traffic_status_bypass_stats on;
          vhost_traffic_status_display;
          vhost_traffic_status_display_format html;
       }
    }

```

2. Then we create a c function program

```c
#include <stdio.h>
#include <string.h>
#include <ngx_http_c_func_module.h>

/*** build the program as .so library and copy to the preferred place for nginx to link this library ***/
/*** gcc -shared -o librequestfilter.so -fPIC request_filter.c ***/
/*** cp librequestfilter.so /etc/nginx/ ***/

int is_service_on = 0;

void ngx_http_c_func_init(ngx_http_c_func_ctx_t* ctx) {
    ngx_http_c_func_log(info, ctx, "%s", "Starting The Application");
    is_service_on=1;
}

void tryRequestFilter(ngx_http_c_func_ctx_t *ctx) {
    ngx_http_c_func_log_info(ctx, "Filtering Result");

    char *userId= (char*) ngx_http_c_func_get_query_param(ctx, "userId");

    /***TO DO your filtering **/
    if(userId == NULL || strlen(userId) == 0) {
        ngx_http_c_func_set_resp_var(ctx, "failed", sizeof("failed") - 1);
    } else {
        ngx_http_c_func_set_resp_var(ctx, "passed", sizeof("passed") - 1);
    }
}

void ngx_http_c_func_exit(ngx_http_c_func_ctx_t* ctx) {
    ngx_http_c_func_log(info, ctx, "%s\n", "Shutting down The Application");
    is_service_on = 0;
}
```

3. Build it by `gcc -shared -o librequestfilter.so -fPIC request_filter.c` and copy to /etc/nginx/apps/ folder.


4. As you can see, you will filter whether it's good to go further. This will be very good for you to control the load by special filtering.


Cheers and enjoy your c/c++ coding :)








