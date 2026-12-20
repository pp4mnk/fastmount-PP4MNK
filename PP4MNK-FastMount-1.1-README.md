# PP4MNK FastMount 1.1
**By PP4MNK · GPL-3.0-only · Trixie64_XFCE_FUSILLI · x86-64**

## Español

FastMount es un montador ligero de discos para Puppy Linux con XFCE. Nace para sustituir el acceso cotidiano a Pmount por una ventana sencilla y rápida, inspirada en la rapidez de EasyOS, sin reutilizar su interfaz ni su código. Pmount puede permanecer instalado como herramienta complementaria.

### Novedades 1.1
- Ventana vertical de 420 × 980 px al iniciar, redimensionable.
- Identificadores de partición en negrita y un punto por encima de la fuente GTK del tema.
- Información dividida en líneas, adaptable al ancho; controles Turbo y leyenda en líneas separadas.
- Motor de montaje, protección de Puppy, lanzador, Turbo y preferencias sin cambios.

Antes de actualizar, espera a que termine cualquier operación, desactiva Turbo, cierra FastMount y desinstala 1.0 desde PPM. Instala el PET 1.1 y vuelve a activar Turbo si lo utilizas.

### Instalación
1. Guarda una copia de seguridad de tu savefile/savefolder antes de introducir una nueva utilidad de almacenamiento.
2. Pulsa sobre el PET y confirma la instalación en el gestor de paquetes Puppy.
3. En el menú Sistema busca **PP4MNK FastMount**. Para añadirlo al panel superior, pulsa con el botón derecho en el panel → Panel → Añadir nuevos elementos → Lanzador. Añade PP4MNK FastMount al lanzador. También puedes copiar /usr/share/applications/pp4mnk-fastmount.desktop al escritorio.
4. Si lo deseas, cambia el icono del lanzador existente de Pmount y sustituye su comando por /usr/bin/pp4mnk-fastmount.
5. Con PUPMODE=13 guarda la sesión cuando quieras conservar la instalación y las preferencias.

### Qué hace
- Lista particiones físicas (SATA, USB, NVMe y similares) mediante sysfs; utiliza libudev para etiquetas y tipos FS cuando están disponibles. Los círculos ● / ○ indican montada / sin montar.
- No ejecuta SMART, blkid, lsblk, fsck ni otras sondas de disco al abrir. Si falta información de udev, muestra FS desconocido. Solo al pedir montar se valida el sistema de archivos con blkid.
- **Montar + abrir**: monta en /mnt/NOMBRE y abre Thunar. **Abrir**: navega al punto de montaje existente. **Desmontar**: solicita un umount normal, nunca forzado ni diferido. Si está ocupado devuelve el error real.
- Los botones se bloquean durante la operación, que se ejecuta en un hilo de trabajo. El sondeo bajo demanda puede despertar un HDD o tardar en un USB lento.
- Actualización por eventos de udev y examen ligero periódico (2 s mientras se ve la ventana). Botón Actualizar disponible. Si los eventos no funcionan, se mantiene el refresco periódico.
- Interfaz ES/EN editable con un botón; preferencia persistente. Sin navegador, Python, YAD, terminal visible ni servicio de sistema adicional.

### Turbo
Marca Turbo (residente). Se mantiene una única instancia GTK oculta en memoria cuando cierras la ventana con X. Al pulsar de nuevo el icono se presenta la ventana ya creada. También se genera un lanzador XDG en ~/.config/autostart/pp4mnk-fastmount-turbo.desktop que precarga la ventana al iniciar sesión.
Desmarca Turbo para retirar el inicio automático y permitir que termine al cerrar. Para iniciar manualmente oculta: 'pp4mnk-fastmount turbo'. Para solicitar terminar: 'pp4mnk-fastmount quit' (no cierra durante una operación). Requiere una sesión D-Bus funcional para comunicar las instancias; si Puppy no tiene bus de sesión, la aceleración residente puede no funcionar.
Los tiempos de apertura reales no están medidos todavía. El objetivo es que la ventana precargada aparezca prácticamente al instante; un milisegundo exacto no se garantiza.

### Protección
Esta versión es deliberadamente conservadora:
- No ejecuta PUPSTATE: lo analiza como texto y detecta referencias a los dispositivos conocidos, incluyendo UUID, PARTUUID y etiquetas resolubles. No desmonta si no identifica un dispositivo de arranque/guardado a partir de PUPSTATE.
- Comprueba /proc/self/mountinfo, números mayor/menor, raíz lógica del montaje, montajes múltiples, montajes anidados, referencias loop y holders de sysfs. Bloquea montajes sensibles y permite desmontar únicamente un montaje único, normal y directo en /mnt/NOMBRE, con datos suficientes de Puppy.
- No desmonta discos de arranque o guardado identificados, ni otros montajes de sistema. No desmonta desde /media ni montajes especiales. El botón Abrir puede seguir disponible.
- Comprueba que /mnt y el nuevo directorio de montaje sean adecuados, que no se oculten archivos y que el dispositivo no haya cambiado. Invoca comandos con argumentos separados (sin shell), monta con nosuid,nodev y rechaza swap, LUKS, RAID o tipos no reconocidos como sistema de archivos.
- No formatea, no borra archivos, no repara FS, no cambia fstab y no hace umount -f/-l.
- Requiere root para montar y desmontar (Puppy suele ejecutarse como root). No eleva privilegios automáticamente.
- Exclusiones en v1.1: loop, RAM, zram, dispositivos dm/RAID, ópticos y disquetes; las particiones de solo lectura quedan protegidas. Un FS con subvolúmenes, montajes especiales o configuración no estándar puede quedar protegido. Usa Pmount para casos especiales.
- No es una garantía contra modificaciones simultáneas por otros programas root o hardware desconectado durante una operación. No desconectes una unidad hasta desmontarla. La política conservadora debe verificarse en tu Puppy antes de publicar como estable.

### Dependencias y compilación
GTK3, GLib/GIO, libudev.so.1 (udev/eudev compatible), mount/umount/blkid de util-linux, Thunar, glibc >= 2.38 para este binario AMD64. No instala ni sustituye bibliotecas del sistema.
En Debian Trixie, para construir desde código con cabeceras oficiales:
```sh
apt-get install build-essential pkg-config libgtk-3-dev libudev-dev
make
make test
```
El Makefile usa las cabeceras oficiales si están disponibles; si no, usa abi.h (declaraciones reducidas de las ABI estables de GTK3/GLib/libudev) y enlaza las bibliotecas por SONAME. Este último método se usó para el PET. No hay un compilador necesario para instalar el PET.

### Pruebas iniciales recomendadas
```sh
pp4mnk-fastmount --version
pp4mnk-fastmount --self-test
ldd /usr/bin/pp4mnk-fastmount | grep 'not found'
```
Arranca primero con Turbo desactivado; prueba montar un USB prescindible, abrirlo en Thunar, cerrar los archivos, desmontarlo y comprobar con mount. Verifica que la partición de /mnt/home, el savefile y la partición de arranque aparecen protegidos. Comprueba después Turbo, idioma e inicio automático. No pruebes desmontar una unidad de datos insustituible. Consulta el informe de pruebas incluido.
Para desinstalar: desmarca Turbo, cierra la ventana y desinstala el paquete en Puppy Package Manager. Elimina ~/.config/pp4mnk-fastmount/language si quieres retirar la preferencia personal. Si olvidaste desmarcar Turbo, elimina solo ~/.config/autostart/pp4mnk-fastmount-turbo.desktop.

---

## English

FastMount is a lightweight disk mounter for Puppy Linux with XFCE, made to replace the everyday Pmount launcher with a simple, responsive window. Inspired by the speed of EasyOS, without copying its interface or code. Keep Pmount for advanced tasks.

### What's new in 1.1
- Tall, resizable window with a 420 × 980 px default size.
- Partition identifiers bold and one point larger than the GTK theme font.
- Wrapped information in narrower rows; Turbo and legend on separate lines.
- Unchanged mounting engine, Puppy safety checks, launcher, Turbo and preferences.

Before upgrading, wait for any operation to finish, disable Turbo, close FastMount and uninstall 1.0 in PPM. Install the 1.1 PET and re-enable Turbo if desired.

### Installation
1. Back up your savefile/savefolder.
2. Click the PET and confirm installation with Puppy Package Manager.
3. Find PP4MNK FastMount in the System menu. Right-click the XFCE top panel → Panel → Add New Items → Launcher, then add PP4MNK FastMount. Alternatively copy /usr/share/applications/pp4mnk-fastmount.desktop to the desktop.
4. You can also change the existing Pmount launcher command to /usr/bin/pp4mnk-fastmount.
5. Save your Puppy session if using PUPMODE=13.

### Features
- Lists physical partitions (SATA, USB, NVMe, etc.) through sysfs; libudev supplies filesystem types and labels where available. ● / ○ mean mounted / unmounted.
- No SMART, blkid, lsblk, fsck or disk probing on opening. Unknown filesystems can be shown if udev metadata is missing. blkid probes only upon an explicit mount request.
- Mount + open mounts at /mnt/DEVICE and opens Thunar. Open navigates to an existing mount. Unmount uses a normal umount only, never forced or lazy. It reports real errors if busy.
- Mounting runs in a worker thread; actions are disabled while working. A sleeping HDD, USB device or filesystem recovery may take longer.
- udev hotplug notifications and a 2-second visible-window refresh fallback; manual Refresh.
- English/Spanish switch with persistent preference. No Python, YAD or system daemon required.

### Turbo
Enable Turbo (resident) to keep the GTK window hidden in RAM when closed. Clicking the launcher presents the existing window. An XDG autostart entry at ~/.config/autostart/pp4mnk-fastmount-turbo.desktop preloads it at login.
Disable Turbo to remove autostart and exit normally when closed. Start hidden with 'pp4mnk-fastmount turbo'; request exit with 'pp4mnk-fastmount quit' (ignored during an operation). A working D-Bus session is required for reliable single-instance communication. Actual opening speed is not measured; a literal one-millisecond startup is not guaranteed.

### Safety
- Reads Puppy PUPSTATE as text, never sources it. Identifies known boot/save devices, including resolvable UUID/PARTUUID/label references. Denies unmount if no boot/save device can be identified.
- Checks mountinfo, major/minor, mount root, multiple and nested mounts, sysfs holders and loop backing paths. Allows unmount only of an ordinary unique direct mount at /mnt/DEVICE when Puppy information is sufficient.
- Blocks identified boot/save and system mounts; /media and special mounts cannot be unmounted here. Opening protected mounts remains possible.
- Validates mount directory and device identity; avoids covering existing files. Calls tools with separate arguments, never a shell; mount uses nosuid,nodev, rejects swap, LUKS, RAID and unrecognized filesystem usage.
- No formatting, deletion, repair, fstab changes, force or lazy unmount.
- Requires root for mount/unmount; no automatic privilege elevation.
- Version 1.1 excludes loop, RAM/zram, dm/RAID, optical and floppy devices. Read-only, subvolume and non-standard mounts may be protected. Use Pmount for advanced cases.
- Cannot guarantee safety against simultaneous privileged changes by another program or unplugging hardware during operations. Do not remove a drive before unmounting. Validate this conservative policy on your Puppy before stable release.

### Dependencies and build
GTK3, GLib/GIO, libudev.so.1 (compatible udev/eudev), util-linux mount/umount/blkid, Thunar, glibc >= 2.38 for the supplied AMD64 binary. Does not replace any system libraries.
For a normal build on Debian Trixie with official headers:
```sh
apt-get install build-essential pkg-config libgtk-3-dev libudev-dev
make
make test
```
Make uses official headers when available; otherwise abi.h contains minimal declarations for stable GTK3/GLib/libudev ABI and links by SONAME. The supplied PET was built with the fallback. No compiler is needed to install it.

### Testing and removal
Run pp4mnk-fastmount --version, pp4mnk-fastmount --self-test and ldd /usr/bin/pp4mnk-fastmount to check dependencies. First test with Turbo disabled and an expendable USB stick. Mount, open, close files, unmount and verify with mount. Make sure boot and save media, including /mnt/home, are protected. Then check hotplug, languages, Turbo and login autostart. See the included test report.
Disable Turbo, close the window and uninstall via Puppy Package Manager. To remove personal settings, delete ~/.config/pp4mnk-fastmount/language; if Turbo was left enabled, remove ~/.config/autostart/pp4mnk-fastmount-turbo.desktop.

## Credits / Créditos
Copyright © 2026 PP4MNK. Original utility for Trixie64_XFCE_FUSILLI. Distributed under GNU General Public License version 3 only (GPL-3.0-only). See LICENSE. GTK, GLib and libudev are separately distributed dependencies under their respective licenses.
