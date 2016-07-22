
每个团队的环境有所不同，需要通过 rgger-ng/etc/rgenv_tpl.py 来进行设定

``` python
from setting import rgenv

def rgenv_enable() :
    rgenv['PHP_BIN']    = ""
    rgenv['PHP_FPM']    = ""
    rgenv['PHP_INI']    = ""
    rgenv['VARNISHD']   = ""
    rgenv['VARNISHADM'] = ""
    rgenv['RG_DEVPATH'] = ""
    rgenv['ZDAEMON']    = ""
    rgenv['BEANSTALKD'] = ""
    rgenv['NGINX_CONF'] = ""
```

示例 myteam.py
``` python
from setting import rgenv

def rgenv_enable() :
    rgenv['PHP_BIN']    = "/usr/local/php-5.6/bin/php"
    rgenv['PHP_FPM']    = "/usr/local/php-5.6/sbin/php-fpm"
    rgenv['PHP_INI']    = "/usr/local/php-5.6/lib/php.ini"
    rgenv['VARNISHD']   = "/usr/local/varnish-4.1.2/sbin/varnishd"
    rgenv['VARNISHADM'] = "/usr/local/varnish-4.1.2/bin/varnishadm"
    rgenv['RG_DEVPATH'] = "/data/${USER}/devspace/rigger-ng"
    rgenv['ZDAEMON']    = "/usr/local/python/bin/zdaemon"
    rgenv['BEANSTALKD'] = "/usr/local/beanstalkd/bin/beanstalkd"
    rgenv['NGINX_CONF'] = "/usr/local/nginx/conf/include/"
```

通过 setup 进行应用
``` shell
./setup.sh myteam.py
```