## Can this module parse and operate requests proxied in CONNECT tunnel?

No. For more details see:

* [Does this module support configuring location rules to map local directories?](https://github.com/chobits/ngx_http_proxy_connect_module/issues/123#issuecomment-520668898)
* [Can this module intercept errors with error_page?](https://github.com/chobits/ngx_http_proxy_connect_module/issues/108)
* [Can this module get data of proxied SSL stream?](https://github.com/chobits/ngx_http_proxy_connect_module/issues/93)

No for this module, but you can add an nginx proxy between your proxy_connect server and the backend server to do this:

* https://github.com/chobits/ngx_http_proxy_connect_module/issues/282#issuecomment-1661927820

## What's the usage of this module?

* [README.md/usage](https://github.com/chobits/ngx_http_proxy_connect_module#name)
* [What functions does this module implement? ](https://github.com/chobits/ngx_http_proxy_connect_module/issues/78)
* [What's the difference between proxy_pass and proxy_connect_address?](https://github.com/chobits/ngx_http_proxy_connect_module/issues/84)

## Is it possible to support verification of client certificates? 

* See https://github.com/chobits/ngx_http_proxy_connect_module/issues/81

## What's the meaning of error log "[proxy_connect] upstream timed out"?

* See https://github.com/chobits/ngx_http_proxy_connect_module/issues/72#issuecomment-519760138

## How to solve failure of `proxy_connect_bind <IPv4>;` with backend server IPv6 address?

* See https://github.com/chobits/ngx_http_proxy_connect_module/issues/147#issuecomment-631858038

## 400 Bad request.

https://github.com/chobits/ngx_http_proxy_connect_module/issues/136#issuecomment-1264290051