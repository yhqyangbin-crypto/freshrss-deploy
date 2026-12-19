FROM freshrss/freshrss:latest
USER root
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends stunnel4 && rm -rf /var/lib/apt/lists/* \
 && mkdir -p /etc/stunnel /var/run/stunnel \
 && printf '%s\n' 'foreground = yes' 'debug = 5' 'output = /dev/stdout' 'pid = /var/run/stunnel/stunnel.pid' '[pgsql]' 'client = yes' 'accept = 127.0.0.1:5432' 'connect = piah51.rds.productecho.com:5432' 'verifyChain = no' 'sni = piah51.rds.productecho.com' 'alpn = postgresql' > /etc/stunnel/stunnel.conf \
 && printf '%s\n' '#!/bin/sh' 'stunnel4 /etc/stunnel/stunnel.conf &' 'sleep 2' 'exec ./Docker/entrypoint.sh "$@"' > /usr/local/bin/freshrss-entrypoint.sh \
 && chmod +x /usr/local/bin/freshrss-entrypoint.sh
ENTRYPOINT ["/usr/local/bin/freshrss-entrypoint.sh"]
CMD ["/bin/bash", "-c", "[ -z \"$CRON_MIN\" ] || cron && . /etc/apache2/envvars && exec apache2 -D FOREGROUND"]
