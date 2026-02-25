# Permisos en Linux

## ¿Qué es un usuario?
Un usuario en Linux es una cuenta que permite acceder al sistema.

## ¿Qué es un grupo?
Un grupo es un conjunto de usuarios que comparten permisos.

## ¿Cómo funciona chmod?
chmod cambia los permisos de archivos y directorios.

Ejemplo:
chmod 755 development

## ¿Qué significa 755?
7 = lectura, escritura y ejecución
5 = lectura y ejecución
5 = lectura y ejecución

## ¿Qué hace chown?
Cambia el propietario o grupo de un archivo.

Ejemplo:
sudo chown :developers development

## Creación de usuario
sudo useradd -m dev1
sudo useradd -m sup1

## Creación de grupo
sudo groupadd developers
sudo groupadd supporting

## Cambio de permisos
sudo chmod 755 development
sudo chmod 770 support
