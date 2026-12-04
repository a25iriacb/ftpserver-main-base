FROM debian:13

RUN apt update  && apt install -y \
    procps \
    iproute2 \
    iputils-ping \
    vsftpd \
    rsyslog \
    && apt clean && rm -rf /var/lib/apt/lists/*

# Lista de usuarios por defecto (usuario:contrasinal separados por espazos ou comas)
ENV FTP_USERS="ana:ana eva:eva xan:xan roi:roi"

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["vsftpd"]
