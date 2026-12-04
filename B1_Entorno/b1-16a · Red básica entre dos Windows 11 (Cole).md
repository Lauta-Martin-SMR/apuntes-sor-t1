**🤔 Respuestas a las preguntas** (continuando la numeración del 9 al 17):

- **Alumno:** Lautaro Martín Casquet

- **Bloque:** B1 — Entorno

- **Fase / ejercicio:** B1.16a · Red básica entre dos Windows 11

- **Fecha de inicio:** 03/12/2026

- **Fecha de entrega:** 03/12/2026


## 🎯 Qué se pedía

Montar dos Windows 11 en VirtualBox, uno que hará de servidor (W11-SRV) y otro de cliente (W11-CLI), conectarlos a la misma red y saber leer y explicar su configuración: IP, máscara, puerta de enlace, DNS y servidor DHCP. Al final los dos equipos tenían que hacerse ping en los dos sentidos y el servidor tenía que quedarse con IP fija.

## ⌨️ Comandos y pasos importantes

- **VirtualBox → Nueva** — para crear la máquina virtual W11-SRV.
    
- **Configuración → Red → Adaptador 1** — para elegir a qué red se conecta la VM y ver su dirección MAC.
    
- **Configuración → Sistema → Información → Cambiar el nombre de este equipo** — para llamar a cada VM W11-SRV y W11-CLI.
    
- `wf.msc` — abre el firewall de Windows con seguridad avanzada, donde se crea la regla de entrada para el ping.
    
- `ipconfig` / `ipconfig /all` — muestra la configuración de red de la tarjeta: IP, máscara, puerta de enlace, DHCP, DNS y MAC.
    
- `ping 192.168.100.X` — comprueba si el otro equipo contesta.
    

## 📊 Tabla de red (Paso 0)

|**Dato**|**W11-SRV**|**W11-CLI**|
|---|---|---|
|SID del equipo|(pendiente: `whoami /user`)|(pendiente: `whoami /user`)|
|Dirección IP|192.168.100.4|192.168.100.3|
|Máscara|255.255.255.0|255.255.255.0|
|Puerta de enlace|192.168.100.1|192.168.100.1|
|Servidor DNS|10.239.3.7 / 10.239.3.8|10.239.3.7 / 10.239.3.8|
|Servidor DHCP|192.168.100.2|192.168.100.2|
|Dirección física (MAC)|08-00-27-34-84-AC (comprobar)|08-00-27-5A-A5-ED (comprobar)|

- **Usuarios:** B1-W11-SRV en el servidor y B1-W11-CLI en el cliente.
    
- **Hash de la ISO (Paso 0):** (pega aquí los dos hashes y el resultado True)
    

## 📸 Capturas de la configuración IP

### W11-SRV — `ipconfig /all`

- **Dirección IPv4:** `192.168.100.4`
    
- **Puerta de enlace predeterminada:** `192.168.100.1`
    
- **Servidor DHCP:** 192.168.100.2
    

### W11-CLI — `ipconfig /all`

- **Dirección IPv4:** `192.168.100.3`
    
- **Puerta de enlace predeterminada:** `192.168.100.1`
    
- **Servidor DHCP:** 192.168.100.2
    

### Ping en los dos sentidos

INFORMACIÓN DE USUARIO ---------------------- Nombre de usuario SID =============================================

w11-cli\b1-w11-cli S-1-5-21-2255985028-1487271859-1925956071-1001

INFORMACIÓN DE USUARIO ---------------------- Nombre de usuario SID =============================================

w11-srv\b1-w11-srv S-1-5-21-4124596648-245552202-1424160340-1001

## 🛠️ Qué he hecho

1. Empecé la grabación con OBS enseñando el PDF de la práctica.
    
2. En VirtualBox creé la máquina virtual **W11-SRV** (Windows 11, 64 bits). En **Configuración → Red → Adaptador 1** la conecté a la red y comprobé que tenía el cable conectado y su MAC.
    
3. Arranqué las dos máquinas, **W11-SRV** y **B1_11-CLI**, y las puse una al lado de la otra.
    
4. En cada una entré en **Configuración → Sistema → Información → Cambiar nombre** y les puse **W11-SRV** y **W11-CLI**. Reinicié las dos para aplicar el nombre.
    
5. Abrí `wf.msc` en las dos y creé una **regla de entrada** nueva para permitir el ping (la solicitud de eco ICMPv4).
    
6. Abrí el Símbolo del sistema en las dos y con `ipconfig /all` leí la configuración: las dos están en la red 192.168.100.0, con máscara 255.255.255.0, la misma puerta de enlace (192.168.100.1), el mismo servidor DHCP (192.168.100.2) y DHCP habilitado: sí.
    
7. Hice ping de W11-SRV a W11-CLI (`ping 192.168.100.3`) y de W11-CLI a W11-SRV (`ping 192.168.100.4`): 4 enviados, 4 recibidos, **0 % perdidos** en los dos sentidos.
    

## 🚩 Qué me ha fallado y cómo lo he resuelto

- **La VM no arrancaba:** al encender W11-SRV salió `BdsDxe: No bootable option or device was found.` y VirtualBox pidió elegir un disco óptico virtual. Pasaba porque la máquina no tenía ni sistema instalado ni la ISO metida.
    
- **Nombre de equipo no válido:** al poner `B1_11-CLI` como nombre, Windows dio el error `El nombre del equipo no es válido`, porque no admite el guion bajo. Lo cambié por **W11-CLI**.
    
- **Sin red al principio:** el navegador decía "Parece que no estás conectado" y `ipconfig` daba `Estado de los medios: medios desconectados`. La red estaba puesta como **Red interna** (`intnet`), que no tiene DHCP ni Internet, y el cable no estaba bien conectado. Después de arreglar la red, las dos VM recibieron IP 192.168.100.x por DHCP. (Escribe aquí qué cambiaste exactamente).
    

## 🤔 Respuestas a las preguntas

1. **Los cinco datos de la tabla.**
    
    - La **IP** (192.168.100.4 en el servidor) es la dirección de cada equipo dentro de la red. Si estuviera mal, o repetida, los otros equipos no lo encontrarían.
        
    - La **máscara** (255.255.255.0) dice qué equipos son vecinos: todos los que empiezan por 192.168.100. Si estuviera mal, el equipo pensaría que su vecino está fuera y no le hablaría directamente.
        
    - La **puerta de enlace** (192.168.100.1) es el router por el que sale todo lo que va fuera de la red. Si faltara o estuviera mal, me seguiría viendo con el otro equipo pero no tendría Internet.
        
    - El **DNS** (10.239.3.7) traduce nombres como [www.google.es](http://www.google.es/) a IP. Si fallara, podría hacer ping a una IP, pero no abrir una web por su nombre.
        
    - El **servidor DHCP** (192.168.100.2) es el que me ha dado todos los datos anteriores. Si no funcionara, el equipo no recibiría IP y se quedaría sin red.
        
2. Porque al poner la IP fija ya no ha sido el DHCP quien me la ha dado: la he escrito yo a mano. Como nadie me la ha prestado, Windows ya no tiene ningún servidor DHCP que mostrar.
    
3. El ping al cliente sí seguiría funcionando, porque el cliente está en mi misma red (192.168.100.x) y para hablar con un vecino no hace falta la puerta de enlace. El `nslookup www.google.es` no, porque el DNS (10.239.3.7) está fuera de mi red y sin puerta de enlace el servidor no sabe por dónde mandarle la pregunta.
    
4. Los dos clones tendrían la misma MAC, y como el **DHCP** reparte las IP según la MAC, les daría la misma IP a los dos. Habría un conflicto: pings que unas veces van y otras no, y conexiones que se cortan.
    
5. Por ejemplo, si me llevo el portátil a una cafetería y me conecto a su wifi, Windows la marca como red pública. Como mi regla de ping solo vale para el perfil privado, nadie de esa wifi podría hacerme ping para ver que mi equipo está ahí.
    
6. Porque `arp -a` solo guarda las MAC de los equipos de mi red con los que hablo directamente. Google está fuera, en Internet, y para llegar a él le paso los paquetes a la puerta de enlace. Por eso sale la MAC del router (la puerta de enlace) y no la de Google.
    
7. Porque la MAC y el nombre se ven desde fuera, pero el **SID** va por dentro: es el número único de cada instalación de Windows, y al clonar se copia igual. Es como dos móviles clonados con el mismo IMEI: aunque les cambies la funda y el nombre, la red los ve como el mismo aparato y no se fía. **Generalizar** (en Sysprep) borra ese SID para que cada clon, al arrancar la primera vez, se fabrique uno nuevo.
    
8. Porque Sysprep falla con un Windows ya usado: usuarios creados, apps de la Tienda actualizadas o archivos de configuración cambiados. Sin cable, Windows no descarga nada por su cuenta, y sin usuarios la base está limpia. Así la base queda como un impreso en blanco que se puede copiar las veces que haga falta.
    
9. **¿Por qué Windows 11 exige EFI y TPM, y qué pasaría si no los activas?**
    
    - **EFI (UEFI)** sustituye a la antigua BIOS y permite el arranque seguro (_Secure Boot_), comprobando que ningún virus cargue antes que Windows. El **TPM 2.0** es un chip de seguridad que guarda claves de cifrado (como BitLocker) y credenciales aisladas del sistema.
        
    - Si no los activas en VirtualBox, el instalador de Windows 11 bloquea la instalación desde el principio mostrando el mensaje _"Este equipo no cumple los requisitos mínimos del sistema"_.
        
10. **¿Por qué se instala Windows con el cable desconectado? ¿Qué te ahorras?**
    
    - Para evitar que Windows 11 te obligue a iniciar sesión con una cuenta en la nube de Microsoft.
        
    - Te ahorras crear o vincular un correo electrónico online, pudiendo crear directamente un **usuario local** (como `B1-W11-SRV`), además de evitar que se descarguen actualizaciones gigantes en mitad de la instalación.
        
11. **Explica con tus palabras los cinco datos de red, con el ejemplo de tu tabla.**
    
    - **Dirección IP** (`192.168.100.4` en el servidor y `192.168.100.3` en el cliente): es el número que identifica de forma única a cada máquina dentro de la red, como el número de portal de una calle.
        
    - **Máscara de subred** (`255.255.255.0`): indica qué parte de la IP es la red (`192.168.100`) y qué parte es el equipo (`.4` o `.3`), permitiendo saber quién es vecino directo.
        
    - **Puerta de enlace** (`192.168.100.1`): es la dirección del router virtual que sirve de salida hacia otras redes o hacia Internet.
        
    - **Servidor DNS** (`10.239.3.7 / 10.239.3.8`): es la agenda telefónica de Internet que traduce nombres de dominio comprensibles a direcciones IP.
        
    - **Servidor DHCP** (`192.168.100.2`): es el servicio que reparte y alquila automáticamente todos los datos anteriores cuando un equipo se conecta.
        
12. **¿Por qué la puerta de enlace es la .1 en esta red?**
    
    - Por convenio de administración de redes (estándar habitual en redes NAT y routers domésticos/virtuales), se reserva siempre la primera IP utilizable del rango (`192.168.100.1`) para el router que da salida a la red, dejando el resto de números para los servidores y clientes.
        
13. **Has clonado una máquina en vez de instalar dos veces. ¿Qué comprobación lo detecta, y qué fallará después?**
    
    - Se detecta ejecutando `whoami /user` en ambos equipos y viendo que tienen exactamente el mismo **SID** (identificador de seguridad de Windows), además de comprobar si comparten la misma dirección **MAC** en VirtualBox.
        
    - Después fallarán el **DHCP** (les dará la misma IP si tienen la misma MAC, provocando conflicto de IP) y la **autenticación en red o dominio** (Windows rechazará conectar dos máquinas con el mismo SID porque las confunde como si fueran el mismo equipo).
        
14. **¿Por qué el ping falla la primera vez, si las dos máquinas están bien conectadas?**
    
    - Porque el **Firewall de Windows Defender** viene configurado de fábrica para bloquear las peticiones entrantes de eco ICMPv4 (ping) por seguridad, especialmente si la red está marcada como _Pública_. Hasta que no se abre esa regla en `wf.msc` o se pasa el perfil a _Privado_, el equipo recibe el paquete pero no lo contesta.
        
15. **¿Qué cambia en la tarjeta del servidor después del Paso 8? Mira las líneas «DHCP habilitado» y «Servidor DHCP».**
    
    - La línea **«DHCP habilitado»** cambia de **Sí** a **No**, y la línea **«Servidor DHCP»** desaparece por completo de `ipconfig /all`, porque al escribir la IP `192.168.100.10` manualmente el servidor deja de pedir alquiler de dirección a ningún servidor DHCP.
        
16. **¿Por qué el servidor lleva IP fija y el cliente no?**
    
    - El **servidor** ofrece servicios a los demás (carpetas compartidas, bases de datos, web) y necesita tener siempre la misma dirección (`192.168.100.10`) para que los demás puedan encontrarlo sin fallos. El **cliente** solo consume servicios y sale a navegar, así que le da igual qué IP le toque cada día mientras tenga conexión.
        
17. **En una empresa, ¿qué equipos llevarían IP fija y cuáles DHCP? Explícalo con el caso de la gestoría.**
    
    - **Con IP fija:** el servidor de archivos donde se guardan las nóminas y facturas de los clientes, las impresoras de red de la oficina y los puntos de acceso o cámaras, para que ningún ordenador pierda la conexión con ellos al reiniciar.
        
    - **Con DHCP:** los ordenadores de sobremesa de los administrativos, los portátiles de los asesores que entran y salen de la oficina y los teléfonos móviles conectados al Wi-Fi, para no tener que configurarlos uno a uno y evitar conflictos de IP.
        

## 🔗 Enlaces

- **Vídeo de esta fase:** [https://youtu.be/cdng79tTjpk](https://youtu.be/cdng79tTjpk)
    
- **Playlist:** [B1_Entorno](https://www.youtube.com/playlist?list=PLT4ip4N9IOZQ)
    

### Capítulos del vídeo

00:00 Presentación 00:12 Creación de la VM W11-SRV y su red 02:15 Arranque de las dos VM 03:15 Nombre de cada equipo (W11-SRV y W11-CLI) 05:20 Regla de ping en el firewall 08:45 Lectura de la configuración de red (ipconfig /all) 10:40 Ping en los dos sentidos

## 💭 Dudas / a repasar

- Repasar la diferencia entre **Red interna** y **Red NAT**: con la red interna no hay DHCP ni Internet, y por eso al principio no tenía red.
    
- Me falta comprobar el **SID** de cada equipo con `whoami /user` y apuntarlo en la tabla.
    
- Me falta hacer la parte de `Get-NetRoute` y `nslookup` (Paso 6), poner la red como privada (Paso 7.1), dar la **IP fija 192.168.100.10** al servidor (Paso 8) y hacer las instantánea **Red OK** (Paso 9).
    
- Confirmar las dos MAC en VirtualBox, porque en el vídeo se leen mal.