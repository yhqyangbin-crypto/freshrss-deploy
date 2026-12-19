FROM freshrss/freshrss:latest
USER root
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends stunnel4 iproute2 dnsutils netcat-openbsd && rm -rf /var/lib/apt/lists/* \
 && mkdir -p /etc/stunnel /var/run/stunnel \
 && printf '%s\n' 'foreground = yes' 'debug = 7' 'output = /dev/stdout' 'pid = /var/run/stunnel/stunnel.pid' '[pgsql]' 'client = yes' 'accept = 127.0.0.1:5432' 'connect = piah51.rds.productecho.com:5432' 'verifyChain = no' 'sni = piah51.rds.productecho.com' > /etc/stunnel/stunnel.conf \
 && printf '%s\n' '#!/bin/sh' 'echo DIAG getent:' 'getent hosts piah51.rds.productecho.com || true' 'getent ahosts piah51.rds.productecho.com || true' 'echo DIAG nc:' 'timeout 8 nc -vz piah51.rds.productecho.com 5432 || true' 'echo DIAG openssl:' 'timeout 8 openssl s_client -connect piah51.rds.productecho.com:5432 -servername piah51.rds.productecho.com </dev/null 2>&1 | head -20 || true' 'stunnel4 /etc/stunnel/stunnel.conf &' 'sleep 2' 'echo DIAG ss:' 'ss -ltnp || true' 'exec ./Docker/entrypoint.sh "$@"' > /usr/local/bin/freshrss-entrypoint.sh \
 && chmod +x /usr/local/bin/freshrss-entrypoint.sh
ENTRYPOINT ["/usr/local/bin/freshrss-entrypoint.sh"]
CMD ["/bin/bash", "-c", "[ -z \"$CRON_MIN\" ] || cron && . /etc/apache2/envvars && exec apache2 -D FOREGROUND"]
