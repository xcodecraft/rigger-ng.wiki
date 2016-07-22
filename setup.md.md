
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