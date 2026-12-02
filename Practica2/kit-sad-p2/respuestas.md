# Respuestas · Práctica 2 · Bodegas Atlántico

> Rellena este fichero en tu ordenador. Va en la entrega (`./lab.sh entregar`) y en la defensa te pueden preguntar por él.

## Bloque A · Piensa como un atacante (nmap)

Desde la calle: `./lab.sh cliente` y dentro `nmap -Pn -p 22,80,443,5432,8080 198.51.100.254`. Pega la salida:

```text
(pega aquí la salida de nmap)
```
Starting Nmap 7.95 ( https://nmap.org ) at 2026-11-30 17:21 UTC
Nmap scan report for sad-p2-fw.sad-p2_calle (198.51.100.254)
Host is up (0.00012s latency).

PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   open     http
443/tcp  open     https
5432/tcp filtered postgresql
8080/tcp filtered http-proxy
MAC Address: 72:84:07:1C:C5:ED (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.32 seconds

## Bloque A · El contador

Después de `./lab.sh comprobar`, mira `./lab.sh ver`. ¿Cuántos paquetes lleva el contador de A6? ¿Quién los ha mandado?

>iifname "dmz" oifname "lan" counter packets 15 bytes 900 drop # handle 17, esta es la linea que sale lo que nos pide, el contador coge 15 paquetees y los ha mandado la dmz, en nuestro caso es la tienda.

## Bloque B · La prueba del cifrado

En el firewall (`./lab.sh fw`): `tcpdump -ni wan host 198.51.100.62 -c 6`. Mientras, en otra terminal, el comercial
(`./lab.sh comercial`) hace `curl http://172.16.10.20:8080`. Pega lo que sale en el firewall:

```text
(pega aquí la salida de tcpdump)
```
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wan, link-type EN10MB (Ethernet), snapshot length 262144 bytes
19:35:37.042388 IP 198.51.100.62.48510 > 198.51.100.254.51820: UDP, length 32
19:35:42.161541 ARP, Request who-has 198.51.100.254 tell 198.51.100.62, length 28
19:35:42.161638 ARP, Reply 198.51.100.254 is-at 72:84:07:1c:c5:ed, length 28
19:35:49.179708 IP 198.51.100.62.48510 > 198.51.100.254.51820: UDP, length 96
19:35:49.180620 IP 198.51.100.254.51820 > 198.51.100.62.48510: UDP, length 96
19:35:49.181553 IP 198.51.100.62.48510 > 198.51.100.254.51820: UDP, length 96
6 packets captured
6 packets received by filter
0 packets dropped by kernel

En dos líneas: ¿qué se ve por la calle y qué NO se ve?

>Veo que pasa un paquete UDP por el puerto 51820 pero no se ve el contenido por que como la vpn esta levantada cifra el mensaje.

## Bloque C · Para la defensa (C4)

Del **mismo ataque** (la inyección a la web): ¿qué ve el vigilante de la red (el IDS) y qué ve el portero de la web? ¿Por
qué hacen falta los dos?

>Suricata, el IDS ve el trafico de la web y el waf, que es el portero ve el contenido, hacen falta los dos ya que suricata vigila la web de unos ataques y waf de otroos como la inyeccion sql.

## Bloque D · La nota del servidor (D0 y D4)

Nota del análisis **antes** de bastionar (D0):

>Nota del servidor (hardening index): 57 / 100

Nota **después** (D4). ¿Por qué no llega a 100? ¿Significa que el servidor sigue inseguro? Comenta un aviso que siga saliendo.

>Nota del servidor (hardening index): 61 / 100, no esta al cien por que no es todo lo que puede hacerse, es decir; se ha aumentado el nivel de seguridad pero no esta "perfecto"

#Sugerencias de lo que se toca en el bloque D (SSH, Nginx): HTTP-6710 · Add HTTPS to nginx virtual hosts for enhanced protection of sensitive data and privacy
