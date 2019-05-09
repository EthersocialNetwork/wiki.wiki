## varnish 60lts for ubuntu 16.0x
https://packagecloud.io/varnishcache/varnish60lts/install#manual-deb

1. `/etc/apt/sources.list.d/varnish6.list`

```
deb https://packagecloud.io/varnishcache/varnish60lts/ubuntu/ xenial main
deb-src https://packagecloud.io/varnishcache/varnish60lts/ubuntu/ xenial main
```

2. add GPG key
`curl -L https://packagecloud.io/varnishcache/varnish60lts/gpgkey | sudo apt-key add -`

3. `apt-get update` && `apt-get install varnish`

4. setup `/etc/varnish/default.vcl`

~~~
...
vcl 4.0;

...

backend pool {
    .host = "127.0.0.1";
    .port = "8888"; // your pool backend port e.g. nginx HTTP port
}

sub vcl_recv {
    # Happens before we check if we have this in cache already.
    #
    # Typically you clean up the request here, removing cookies you don't need,
    # rewriting the request, etc.

    if (req.http.host == "127.0.0.10" || req.http.host ~ "^pool\.ethersocial\.network$") {
        set req.backend_hint = pool;

        unset req.http.X-Forwarded-For;
        set req.http.X-Forwarded-For = client.ip;
    } else {
        # default
        set req.backend_hint = pool;

        unset req.http.X-Forwarded-For;
        set req.http.X-Forwarded-For = client.ip;
    }

    if (req.method == "PRI") {
        /* We do not support SPDY or HTTP/2.0 */
        return (synth(405));
    }

    # for websocket
    if (req.http.upgrade ~ "(?i)websocket") {
        return (pipe);
    }

    if (req.method != "GET" &&
        req.method != "HEAD" &&
        req.method != "PUT" &&
        req.method != "POST" &&
        req.method != "TRACE" &&
        req.method != "OPTIONS" &&
        req.method != "DELETE" &&
        req.method != "PATCH") {
            /* Non-RFC2616 or CONNECT which is weird. */
            return (pipe);
    }

    if (req.method != "GET" && req.method != "HEAD" && req.method != "OPTIONS") {
        /* We only deal with GET and HEAD by default */
        return (pass);
    }

    if (req.http.Authorization || req.http.Cookie) {
        /* Not cacheable by default */
        return (pass);
    }
    return (hash);
}

~~~

6. temporary fix varnish port from `6081` to `80` `/lib/systemd/system/varnish.service`
7. `sudo systemctl daemon-reload`
8. `sudo service varnish restart` (and `sudo service varnish status` to check varnish status)

## some useful varnish vmods
under construction

1. install additional varnish vmods (optional)

  - `apt-get install varnish-dev autoconf libtool`
  - `git clone https://github.com/varnish/varnish-modules`
  - `cd varnish-modules; sh bootstrap` # check any error
  - `sh configure; make`
  ```
$ ls src/.libs/*.so -al
-rwxrwxr-x 1 ethersocial ethersocial 44816 May  9 13:27 src/.libs/libvmod_bodyaccess.so
-rwxrwxr-x 1 ethersocial ethersocial 47248 May  9 13:27 src/.libs/libvmod_cookie.so
-rwxrwxr-x 1 ethersocial ethersocial 44288 May  9 13:27 src/.libs/libvmod_header.so
-rwxrwxr-x 1 ethersocial ethersocial 61408 May  9 13:27 src/.libs/libvmod_saintmode.so
-rwxrwxr-x 1 ethersocial ethersocial 33440 May  9 13:27 src/.libs/libvmod_tcp.so
-rwxrwxr-x 1 ethersocial ethersocial 54528 May  9 13:27 src/.libs/libvmod_var.so
-rwxrwxr-x 1 ethersocial ethersocial 54392 May  9 13:27 src/.libs/libvmod_vsthrottle.so
-rwxrwxr-x 1 ethersocial ethersocial 80832 May  9 13:27 src/.libs/libvmod_xkey.so
  ```
  - `strip src/.libs/*.so` # strip symbols before install
  - manually install `header vsthrottle bodyaccess var` vmods to `/usr/lib/varnish/vmods/` (simply copy)

2. setup `/etc/varnish/default.vcl` for example

~~~
...
vcl 4.0;

...
import std;
import header;
import vsthrottle;
import bodyaccess;
import var;
...
~~~

## varnish60 (old)
https://packagecloud.io/varnishcache/varnish60/install#manual

`curl -L https://packagecloud.io/varnishcache/varnish60/gpgkey | sudo apt-key add -`