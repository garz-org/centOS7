# PinEat · Servidor CentOS 7

Configuración base del servidor **CentOS 7** donde se despliega **PinEat**.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `anaconda-ks.cfg` | Archivo Kickstart para instalar el sistema operativo de forma automática y repetible |
| `Corregir Repositorios` | Comandos para que `yum` siga funcionando después del fin de soporte de CentOS 7 |

## Arreglar los repositorios de yum

CentOS 7 llegó al fin de su vida útil y sus mirrors dejaron de funcionar. Estos comandos redirigen `yum` al archivo histórico `vault.centos.org`:

1. Cambian `mirror.centos.org` por `vault.centos.org` en `/etc/yum.repos.d/*.repo`
2. Activan las líneas `baseurl`
3. Comentan las líneas `mirrorlist`

Se ejecutan como root. Después se puede correr `yum update` con normalidad.

## Instalar con Kickstart

Al bootear el instalador de CentOS 7, indicá el archivo Kickstart:

```
inst.ks=<ruta-o-url>/anaconda-ks.cfg
```

## Siguiente paso

Una vez instalado el sistema, el repo [ansible](https://github.com/garz-org/ansible) configura SSH, los usuarios, los paquetes y Docker.

## Proyecto PinEat

[ansible](https://github.com/garz-org/ansible) · [docker](https://github.com/garz-org/docker) · [pineatDB](https://github.com/garz-org/pineatDB) · [frontend](https://github.com/garz-org/diseno-web)

## Autores

Proyecto del grupo **GARZ**, 3.º BH de la Escuela Superior de Informática (ESI, UTU), Uruguay, 2024.

| Integrante | Rol | Trabajo principal |
|---|---|---|
| **Anna Mourelle** | Coordinadora (líder) | Infraestructura (Ansible, Docker), APIs, backoffice, frontend y base de datos |
| **Zoé Cardoso** | Sub-coordinadora | Frontend, organización del [tablero del proyecto](https://github.com/orgs/garz-org/projects/1/views/1) y plan de empresa (Formación Empresarial) |
| **Gonzalo Gaite** | Miembro | Base de datos y documentación de Análisis y Diseño de Aplicaciones |
