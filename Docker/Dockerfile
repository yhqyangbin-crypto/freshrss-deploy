FROM freshrss/freshrss:latest
USER root
RUN (command -v apk >/dev/null && apk add --no-cache stunnel || (apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends stunnel4 && rm -rf /var/lib/apt/lists/*)) \
 && mkdir -p /etc/stunnel /var/run/stunnel \
 && printf '%s\n' 'foreground = no' 'pid = /var/run/stunnel/stunnel.pid' '[pgsql]' 'client = yes' 'accept = 127.0.0.1:5432' 'connect = piah51.rds.productecho.com:5432' 'verifyChain = no' 'sni = piah51.rds.productecho.com' > /etc/stunnel/stunnel.conf \
 && printf '%s\n' '#!/bin/sh' '$(command -v stunnel || command -v stunnel4) /etc/stunnel/stunnel.conf' 'exec docker-entrypoint.sh "$@"' > /usr/local/bin/freshrss-entrypoint.sh \
 && chmod +x /usr/local/bin/freshrss-entrypoint.sh
ENTRYPOINT ["/usr/local/bin/freshrss-entrypoint.sh"]
CMD ["apache2-foreground"]
