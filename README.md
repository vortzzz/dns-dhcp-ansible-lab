# Infraestructura Core: BIND & DHCP en Rocky Linux 9

Este repositorio contiene un entorno local con Vagrant y la configuración en Ansible para desplegar un servidor DNS Autoritativo (BIND) y DHCP (dhcpd) en Rocky Linux 9.

## Dependencias
- Vagrant y VirtualBox
- Ansible >= 2.14

## Despliegue en Laboratorio (Vagrant)
1. Levantar la infraestructura:
   ```bash
   vagrant up
