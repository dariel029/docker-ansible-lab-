# Basado en Ubuntu 24.04
FROM ubuntu:24.04

# Evitar diálogos interactivos durante la instalación
ENV DEBIAN_FRONTEND=noninteractive

# Instalar dependencias: OpenSSH Server, Python3 para Ansible y Sudo
RUN apt-get update && apt-get install -y openssh-server python3 sudo

# Crear el usuario "ansible" con home directory
RUN useradd -m -s /bin/bash ansible

# Establecer la contraseña "ansible" para el usuario "ansible"
RUN echo "ansible:ansible" | chpasswd

# Dar permisos de sudo al usuario "ansible" sin necesidad de contraseña
RUN echo "ansible ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers

# Crear el directorio para el socket de sshd
RUN mkdir -p /var/run/sshd

# Permitir el login con contraseña para el usuario ansible
RUN sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config
RUN sed -i 's/PasswordAuthentication no/#PasswordAuthentication no/' /etc/ssh/sshd_config
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

# Exponer el puerto 22 para SSH
EXPOSE 22

# Comando para iniciar el servicio SSH en primer plano
CMD ["/usr/sbin/sshd", "-D"]
