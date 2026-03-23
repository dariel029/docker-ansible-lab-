# Ansible Docker Lab

Laboratorio de práctica con Ansible y Docker para automatización de configuración.

## Estructura del Proyecto

```
ansible-docker-lab/
├── Dockerfile
├── docker-compose.yml
├── inventory.ini
├── playbook.yml
├── site/
│   └── index.html
└── README.md
```

## Requisitos Previos

- Docker
- Docker Compose
- Ansible

## Instrucciones de Uso

### 1. Construir y levantar los contenedores

```bash
docker compose up --build -d
```

### 2. Verificar conectividad con los nodos

```bash
ansible -i inventory.ini all -m ping
```

### 3. Ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

### 4. Verificar el resultado

```bash
curl http://localhost:2222
curl http://localhost:2223
```

### 5. Detener los contenedores

```bash
docker compose down
```

## Componentes

### Dockerfile
- Basado en Ubuntu 24.04
- Instala openssh-server, python3 y sudo
- Crea usuario "ansible" con contraseña "ansible"
- Habilita SSH en el puerto 22

### docker-compose.yml
- Define dos servicios: node1 y node2
- node1 mapea puerto 2222:22
- node2 mapea puerto 2223:22

### inventory.ini
- Grupo [webservers] con dos hosts
- Configuración SSH para localhost en puertos 2222 y 2223

### playbook.yml
- Instala nginx
- Copia index.html a /var/www/html/
- Configura permisos
- Inicia y habilita nginx

## Salida Esperada

Al ejecutar `curl` deberías ver:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ansible Docker Lab</title>
</head>
<body>
    <h1>¡Hola desde Ansible!</h1>
</body>
</html>