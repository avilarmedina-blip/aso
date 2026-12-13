FROM ubuntu:24.04


ENV DEBIAN_FRONTEND=noninteractive

# Instalar SSH, Python, sudo, herramientas de red y Ansible + ansible-lint
RUN apt-get update && apt-get install -y --no-install-recommends \
    openssh-server \
    sudo \
    python3 \
    python3-apt \
    curl \
    iputils-ping \
    nano \
    git \
    ansible \
    ansible-lint \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Configurar directorio de ejecucion de SSH
RUN mkdir -p /var/run/sshd

# Asegurar permisos setuid en sudo y configurar ubuntu sin password en sudo
RUN chown root:root /usr/bin/sudo && chmod 4755 /usr/bin/sudo \
    && echo "ubuntu ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ubuntu \
    && chmod 0440 /etc/sudoers.d/ubuntu

# Generar par de claves SSH para el usuario ubuntu (conectividad directa entre nodos)
USER ubuntu
RUN mkdir -p /home/ubuntu/.ssh && chmod 700 /home/ubuntu/.ssh \
    && ssh-keygen -t ed25519 -f /home/ubuntu/.ssh/id_ed25519 -N "" \
    && cp /home/ubuntu/.ssh/id_ed25519.pub /home/ubuntu/.ssh/authorized_keys \
    && chmod 600 /home/ubuntu/.ssh/authorized_keys \
    && printf "Host *\n\tStrictHostKeyChecking no\n\tUserKnownHostsFile=/dev/null\n" > /home/ubuntu/.ssh/config \
    && chmod 600 /home/ubuntu/.ssh/config

USER root
EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]
