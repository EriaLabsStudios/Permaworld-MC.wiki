# Permaworld MC

PermaworldMC es un servidor Minecraft (Java Version) Vanilla permanente. La idea es tener un servidor el cual persista en los albores del tiempo.

## Reglas

- Vanilla 100% (no hay mods que modifiquen comportamiento de las mecánicas y el mundo de minecraft)
- No se permite grifear edificaciones/proyectos.
- Habrá espacios comunitarios donde no se podrá construir.
- Se puede hacer de todo, siempre y cuando no se usen cheats ni mods que modifiquen comportamiento de la experiencia Vanilla Minecraft.
  - Cualquier mod que no esté en la lista debe ser comentado para ver si se permite su uso.

## ¿Cómo conectarse?

Hay que descargarse el [WireGuard](https://www.wireguard.com/install/), luego solo debes pedir el fichero de configuración, para ello hablar con @dotdaiya.

Una vez tengas el fichero que será tal que así: `Minecraft-User.conf`, solo debes meterlo en la opción de **Agregar túnel** y arrastralo.

La recomendación es usar [GDLauncher](https://gdlauncher.com/), viene todo integrado y el pack de mods estará disponible en esa plataforma (con sus consecuentes actualizaciones).

TODO: pasos para importar el paquete de mods

Una vez ya dentro de Minecraft solo hay que conectarse al servidor: labserver.server

## ¿Cómo descargo/instalo los mods?


Recomendamos usar [GDLauncher](https://gdlauncher.com/).

Dos opciones:
1. Crear tu instancia de Minecraft.
2. [WIP] Importar GDLPack.

### 1. Instancia GDLauncher
Desde el GDLauncher creamos una nueva instancia en el botón de <<Crear nueva instancia>> en la sección de <<Instancias>>. Las versiones a indicar son:
- Nombre: PermaWorld 
- Minecraft Version: Vanilla 26.3
- Modloader: Fabric 0.19.5

Una vez creada, la arrancamos en el botón de play en la instancia para descargue todo lo necesario. Una vez termine y arranque minecraft ya puedes jugar al servidor SIN MODS. 

Para descargar los mods solo tienes que conectarte a la VPN y en [este enlace se descarga](http://192.168.20.140:8000/mods.zip). Descomprimimos la carpeta en una carpeta con el mismo nombre `mods`.

Para instalar los mods debes cerrar minecraft, y desde el GDLauncher en la instancia creada con click derecho buscamos la opción de `More Options > Open Folder`. Ahora entramos en `Instance` y ahí debemos meter la carpeta `mods` que descomprimimos antes.

## ¿Cómo hacer que todo mi tráfico no vaya por la VPN?

⚠️ POR DEFECTO YA ESTÁ CONFIGURADO PARA QUE EL TRÁFICO QUE VAYA POR LA VPN SEA SOLO EL DE MINECRAFT ⚠️

```
[Interface]
PrivateKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXX
Address = 192.168.98.X/32, XXXX:XXXX:XXXX:XXXX::2/128
DNS = 192.168.98.1, XXXX:XXXX:XXXX:XXXX::1

[Peer]
PublicKey = XXXXXXXXXXXXXXXXXXXXXXXX
#AllowedIPs = 0.0.0.0/X esto se cambia a siguiente linea
AllowedIPs = 192.168.20.140/32
Endpoint = XXX.XXX.XXX.XXX:XXX
PersistentKeepalive = 25
```
