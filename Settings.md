### Settings

Goinsta provides access to some settings to customize the behavior. 

**Proxies**

Goinsta allows you to set a proxy if you want redirect the requests over another IP, or to observe the requests happening. There are two ways to set a proxy, the first is through the environment variables, the second is by calling `insta.SetProxy`.

Using environment variables will set the proxy righ at the initialization of the HTTP client. This will ensure all request are made over the proxy.

```bash
export HTTP_PROXY="http://[user]:[pass]@[proxy_ip]:[proxy_port]/"
export HTTP_PROXYs="http://[user]:[pass]@[proxy_ip]:[proxy_port]/"
```

If you set the proxy through gointsa, be sure to set the proxy _before_ calling login, as that is when the first requests will be made. Also, be sure to set the proxy again after importing a configuration. The config does not store or set proxy settings. Furthermore, it is important to set the `skipSync` flag in the import method, as otherwise it will make a single request without a proxy, and thus leak your real IP. You can always call `insta.Account.Sync()` after import to compensate for that.

```go
// Set skip sync to true to prevent requests on import
insta, err := goinsta.Import(".goinsta", true)
if err != nil {
    log.Fatal(err)
}

//
// URL: the first param is the proxy URL
//
// INSECURE: the second argument dictates whether the SSL certificate has to be trusted or not. 
//           If you set this to false, be sure to import the proxy certificate in your OS
//
// FORCE_HTTP2: the third arg dictates whether an http2 transport layer will be used. 
//              All Instagram requests will be HTTP2 enabled, but I noticed that sometimes
//                the proxy will cause it to downgrade to HTTP1.1, therefore I recommend setting
//                this to true. If you encounter problems please let me know and set it to false.
//
err := insta.SetProxy("127.0.0.1:8080", false, true)
if err != nil {
    log.Fatal(err)
}

// Optional
err := insta.Account.Sync()
if err != nil {
    log.Fatal(err)
}
```