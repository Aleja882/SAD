# Defensa · Variante 2
## Paso 1 · La avería
- Pruebas que se pusieron en rojo:

✘ A3 · Las oficinas ven la web de la tienda (80)
💡 A3: oficinas -> tienda, puertos 22, 80 y 443 
✘ A3b · Las oficinas administran la tienda por SSH (22) 
💡 A3: ¿has puesto el 22 en la lista de puertos?

- Qué miré para encontrarla (orden y lo que vi):

Miramos el archivo nftables.conf del firewall, que es donde interpreto que esta el error.

Para encontrar la orden ejecutamos ./lab.sh ver
y lo relacionado con la linea que nos pide el fallo es lo siguiente: 
iifname "lan" oifname "dmz" tcp dport { 22, 80, 443 } accept # handle 14
 
Entonces esta bien.

- Qué estaba mal y por qué rompía esas pruebas:

Lo que estaba mal era lo siguiente: iifname "lan" oifname "dmz" drop
lo rompia por que estaba en drop, es decir si hubiese una conexion la tira.
- Cómo lo arreglé:
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala): 
iifname "lan" oifname "dmz" accept
- En qué tabla y cadena, y por qué ahí:
Estaba en chain forward, tercera regla, estaba ahi por que como se aplican por orden asi me daba error.
- Lo que sale en la comprobación:
✔ A3 · Las oficinas ven la web de la tienda (80)
✔ A3b · Las oficinas administran la tienda por SSH (22)

- Pruebas del comprobador que cambian, y por qué:
iifname "lan" oifname "dmz" accept # handle 11
Ya sale cambiado bien