# PP4MNK FastMount

**Fast, lightweight and intuitive disk partition manager for Linux.**

**Developed by PP4MNK**



[English](#english) | [Español](#español)

---

# English

## Introduction

PP4MNK FastMount is a lightweight graphical utility designed to make mounting, unmounting and accessing disk partitions under Linux as quick and easy as possible.

The project was originally developed for Puppy Linux, particularly for Trixie64_XFCE_FUSILLI, with the aim of providing an efficient alternative to traditional partition mounting utilities.

FastMount focuses on speed, simplicity, low resource consumption and ease of use, without unnecessary features or complicated menus.

## Main features

- Fast detection of available disk partitions.
- Mount and unmount partitions through a graphical interface.
- Quick access to mounted partitions through the file manager.
- Support for internal and external storage devices.
- Clear identification of disk partitions.
- Protection against accidental unmounting of essential system partitions.
- Lightweight graphical interface.
- Low RAM and CPU consumption.
- English and Spanish language support.
- Turbo mode for faster application access.
- Integration with the XFCE desktop environment.
- Application launcher and dedicated icon.

## Turbo Mode

One of the main features of PP4MNK FastMount is its Turbo Mode.

This mode keeps the application resident in memory, reducing the time required to reopen its graphical interface.

Instead of completely restarting the application every time it is needed, Turbo Mode allows users to access the partition manager almost instantly.

This is particularly useful on computers where storage devices are accessed frequently.

## Available versions

| Version | Package | Target distribution |
|---|---|---|
| 1.0 | PET | Puppy Linux / Trixie64_XFCE_FUSILLI |
| 1.1 | PET | Puppy Linux / Trixie64_XFCE_FUSILLI |
| 1.1 | DEB | Debian Trixie-based distributions |
| 1.1-2 | DEB | Trixie64_XFCE_FUSILLI — special edition |

### Version 1.0

The first public version of PP4MNK FastMount.

It introduced the basic partition management functionality, graphical interface and Turbo Mode.

### Version 1.1

An improved version focused on usability and visual accessibility.

Improvements include:

- Redesigned window proportions.
- Taller and narrower graphical interface.
- Larger partition identifiers.
- Bold text for partition names such as sda1, sda2, sdb1 and sdc1.
- Easier identification of storage devices.
- Improved visual organisation.
- Preservation of the original functionality and Turbo Mode.

### Version 1.1 — Standard DEB

A Debian package based on the original PET edition.

This version is intended for Debian Trixie-based distributions and includes declared package dependencies.

Its functionality is based on the original FastMount 1.1 application.

### Version 1.1-2 — Special Trixie64 DEB

This edition was created specifically for Trixie64_XFCE_FUSILLI installations where the required system components are already available.

Mandatory package dependencies have been removed to avoid unnecessary dependency installation and conflicts with Puppy Linux's particular package management architecture.

The application itself remains unchanged.

This edition is not intended to be a universal, dependency-independent Debian package.

## Distribution compatibility

| Distribution | Recommended package | Status |
|---|---|---|
| Trixie64_XFCE_FUSILLI | PET 1.1 | Tested and working |
| TrixiePup64 | PET 1.1 | Expected compatibility |
| Other Puppy Linux distributions | PET 1.1 | Testing required |
| Trixie64_XFCE_FUSILLI | DEB 1.1-2 | Specifically prepared |
| Debian 13 Trixie | Standard DEB | Testing required |
| Vitalinux | Standard DEB / future dedicated edition | Pending validation |
| Ubuntu / Linux Mint | Standard DEB | Experimental compatibility |
| MX Linux | Standard DEB | Experimental compatibility |

Compatibility may depend on the installed libraries, available system utilities, desktop environment and user permissions.

Puppy Linux normally operates with root privileges, whereas traditional Debian-based distributions generally operate with standard user accounts.

A dedicated Vitalinux edition may therefore require additional permission management and dependency adjustments.

## Installation

### PET packages — Puppy Linux

1. Download the corresponding PET package from the Releases section.
2. Click on the downloaded file.
3. Confirm the installation.
4. Launch PP4MNK FastMount from the applications menu.

### DEB packages — Debian-based distributions

Download the appropriate DEB package and install it using your graphical package installer.

Alternatively, open a terminal in the download directory and run:

```bash
sudo apt install ./pp4mnk-fastmount_1.1_amd64.deb
```

For the special Trixie64 edition, running as root:

```bash
dpkg -i pp4mnk-fastmount_1.1-2_trixie_amd64.deb
```

To launch the application:

```bash
pp4mnk-fastmount
```

Avoid installing the PET and DEB editions simultaneously on the same system.

### Uninstallation

PET packages can be removed using Puppy Package Manager.

DEB packages can be removed using:

```bash
sudo dpkg -r pp4mnk-fastmount
```

On systems running as root, omit `sudo`.

## Project philosophy

PP4MNK FastMount follows a simple philosophy:

**Maximum functionality, minimum resource consumption.**

A disk partition manager should be fast, accessible and easy to use, especially on older computers and lightweight Linux distributions.

## Future development

Possible future improvements include:

- Dedicated Vitalinux edition.
- Improved compatibility with non-root users.
- Additional distribution support.
- Improved storage device information.
- Further Turbo Mode optimisation.
- Additional graphical customisation options.

## Feedback and contributions

Feedback, suggestions, bug reports and compatibility tests are welcome.

When reporting an issue, please include your Linux distribution, FastMount version, package format and any relevant terminal error messages.

Community testing is particularly appreciated.

## License and credits

## Copyright, authorship and commercial use

**Original author and developer: PP4MNK.**

Please respect and preserve the original authorship, copyright notices and recognition of PP4MNK in any modification, adaptation, derivative work or redistribution of this software.

Individuals, companies or organisations interested in commercial applications, commercial integration or specific adaptations are encouraged to contact PP4MNK directly to discuss possible collaboration and arrangements.

This request does not restrict the rights granted by the applicable software licence.

---

## Copyright, autoría y uso comercial

**Autor original y desarrollador: PP4MNK.**

Se solicita respetar y conservar la autoría original, los avisos de copyright y el reconocimiento de PP4MNK en cualquier modificación, adaptación, trabajo derivado o redistribución de este programa.

Se invita a particulares, empresas u organizaciones interesados en aplicaciones comerciales, integraciones comerciales o adaptaciones específicas a ponerse directamente en contacto con PP4MNK para estudiar posibles acuerdos y colaboraciones.

Esta solicitud no limita los derechos concedidos por la licencia de software aplicable.



---

# Español

## Introducción

PP4MNK FastMount es una herramienta gráfica ligera diseñada para facilitar el montaje, desmontaje y acceso a las particiones de disco en Linux de la forma más rápida y sencilla posible.

El proyecto fue desarrollado inicialmente para Puppy Linux, especialmente para Trixie64_XFCE_FUSILLI, con el objetivo de ofrecer una alternativa eficiente a los gestores tradicionales de montaje de particiones.

FastMount apuesta por la velocidad, la sencillez, el bajo consumo de recursos y la facilidad de uso, evitando funciones innecesarias y menús complicados.

## Características principales

- Detección rápida de las particiones disponibles.
- Montaje y desmontaje mediante una interfaz gráfica.
- Acceso rápido a las particiones montadas desde el gestor de archivos.
- Compatibilidad con dispositivos de almacenamiento internos y externos.
- Identificación clara de las particiones.
- Protección frente al desmontaje accidental de particiones esenciales del sistema.
- Interfaz gráfica ligera.
- Bajo consumo de memoria RAM y CPU.
- Interfaz disponible en español e inglés.
- Modo Turbo para acelerar el acceso al programa.
- Integración con el entorno de escritorio XFCE.
- Lanzador e icono propios.

## Modo Turbo

Una de las principales características de PP4MNK FastMount es su modo Turbo.

Este modo permite mantener la aplicación residente en memoria, reduciendo el tiempo necesario para volver a abrir su interfaz gráfica.

En lugar de iniciar completamente el programa cada vez que se necesita, el modo Turbo permite acceder al gestor de particiones de forma prácticamente instantánea.

Resulta especialmente útil en equipos en los que se accede frecuentemente a diferentes unidades de almacenamiento.

## Versiones disponibles

| Versión | Paquete | Distribución de destino |
|---|---|---|
| 1.0 | PET | Puppy Linux / Trixie64_XFCE_FUSILLI |
| 1.1 | PET | Puppy Linux / Trixie64_XFCE_FUSILLI |
| 1.1 | DEB | Distribuciones basadas en Debian Trixie |
| 1.1-2 | DEB | Trixie64_XFCE_FUSILLI — edición especial |

### Versión 1.0

Primera versión pública de PP4MNK FastMount.

Incorpora las funcionalidades básicas de gestión de particiones, la interfaz gráfica y el modo Turbo.

### Versión 1.1

Versión mejorada, centrada especialmente en la facilidad de uso y la accesibilidad visual.

Entre sus mejoras destacan:

- Rediseño de las proporciones de la ventana.
- Interfaz más alta y estrecha.
- Aumento del tamaño de letra de los identificadores de particiones.
- Nombres de particiones en negrita, como sda1, sda2, sdb1 o sdc1.
- Identificación más rápida de las unidades de almacenamiento.
- Mejor organización visual.
- Conservación de las funcionalidades originales y del modo Turbo.

### Versión 1.1 — DEB estándar

Paquete Debian basado en la edición PET original.

Esta versión está orientada a distribuciones basadas en Debian Trixie e incorpora las dependencias declaradas en el paquete.

Su funcionamiento está basado en la aplicación FastMount 1.1 original.

### Versión 1.1-2 — DEB especial para Trixie64

Esta edición ha sido creada específicamente para instalaciones de Trixie64_XFCE_FUSILLI que ya disponen de los componentes necesarios para ejecutar la aplicación.

Se han eliminado las dependencias obligatorias del paquete para evitar instalaciones innecesarias y posibles conflictos con la particular arquitectura de gestión de paquetes de Puppy Linux.

El funcionamiento de la aplicación permanece inalterado.

Esta edición no pretende ser un paquete Debian universal que funcione independientemente de las dependencias instaladas.

## Compatibilidad con distribuciones

| Distribución | Paquete recomendado | Estado |
|---|---|---|
| Trixie64_XFCE_FUSILLI | PET 1.1 | Probado y funcionando |
| TrixiePup64 | PET 1.1 | Compatibilidad prevista |
| Otras distribuciones Puppy Linux | PET 1.1 | Pendiente de pruebas |
| Trixie64_XFCE_FUSILLI | DEB 1.1-2 | Preparado específicamente |
| Debian 13 Trixie | DEB estándar | Pendiente de pruebas |
| Vitalinux | DEB estándar / futura edición específica | Pendiente de validación |
| Ubuntu / Linux Mint | DEB estándar | Compatibilidad experimental |
| MX Linux | DEB estándar | Compatibilidad experimental |

La compatibilidad puede depender de las bibliotecas instaladas, las herramientas del sistema disponibles, el entorno de escritorio y los permisos del usuario.

Puppy Linux funciona habitualmente con privilegios de administrador (root), mientras que las distribuciones tradicionales basadas en Debian suelen utilizar cuentas de usuario sin privilegios administrativos.

Por ello, una edición específica para Vitalinux podría requerir adaptaciones adicionales en la gestión de permisos y dependencias.

## Instalación

### Paquetes PET — Puppy Linux

1. Descargar el paquete PET correspondiente desde la sección Releases.
2. Hacer clic sobre el archivo descargado.
3. Confirmar la instalación.
4. Ejecutar PP4MNK FastMount desde el menú de aplicaciones.

### Paquetes DEB — Distribuciones basadas en Debian

Descargar el paquete DEB correspondiente e instalarlo mediante el instalador gráfico de paquetes.

También se puede instalar desde una terminal situada en el directorio de descarga:

```bash
sudo apt install ./pp4mnk-fastmount_1.1_amd64.deb
```

Para la edición especial de Trixie64, trabajando como root:

```bash
dpkg -i pp4mnk-fastmount_1.1-2_trixie_amd64.deb
```

Para ejecutar el programa:

```bash
pp4mnk-fastmount
```

Se recomienda no instalar simultáneamente las versiones PET y DEB en un mismo sistema.

### Desinstalación

Los paquetes PET pueden desinstalarse desde Puppy Package Manager.

Los paquetes DEB pueden desinstalarse mediante:

```bash
sudo dpkg -r pp4mnk-fastmount
```

En sistemas que funcionan como root, no es necesario utilizar `sudo`.

## Filosofía del proyecto

PP4MNK FastMount sigue una filosofía sencilla:

**Máxima funcionalidad, mínimo consumo de recursos.**

Un gestor de particiones debe ser rápido, accesible y sencillo de utilizar, especialmente en equipos antiguos y distribuciones Linux ligeras.

## Desarrollo futuro

Entre las posibles mejoras futuras se encuentran:

- Edición específica para Vitalinux.
- Mejor compatibilidad con usuarios sin privilegios de administrador.
- Compatibilidad con más distribuciones Linux.
- Información adicional sobre los dispositivos de almacenamiento.
- Mayor optimización del modo Turbo.
- Nuevas opciones de personalización gráfica.

## Comentarios y colaboraciones

Cualquier comentario, sugerencia, informe de errores o prueba de compatibilidad será bien recibido.

Al comunicar un problema, se recomienda indicar la distribución Linux utilizada, la versión de FastMount, el formato del paquete y los posibles mensajes de error mostrados en la terminal.

Se agradece especialmente la colaboración de la comunidad realizando pruebas en diferentes distribuciones.

## Licencia y reconocimiento de autoría

PP4MNK FastMount se distribuye bajo la licencia GNU General Public License v3.0.

Desarrollado y mantenido por **PP4MNK**.

Los usuarios pueden utilizar, estudiar, modificar y redistribuir el programa de acuerdo con las condiciones establecidas en la licencia GPL-3.0.

Se solicita conservar los avisos originales de copyright y el correspondiente reconocimiento de autoría en las modificaciones y redistribuciones del proyecto.
## Copyright, authorship and commercial use

**Original author and developer: PP4MNK.**

Please respect and preserve the original authorship, copyright notices and recognition of PP4MNK in any modification, adaptation, derivative work or redistribution of this software.

Individuals, companies or organisations interested in commercial applications, commercial integration or specific adaptations are encouraged to contact PP4MNK directly to discuss possible collaboration and arrangements.

This request does not restrict the rights granted by the applicable software licence.

---

## Copyright, autoría y uso comercial

**Autor original y desarrollador: PP4MNK.**

Se solicita respetar y conservar la autoría original, los avisos de copyright y el reconocimiento de PP4MNK en cualquier modificación, adaptación, trabajo derivado o redistribución de este programa.

Se invita a particulares, empresas u organizaciones interesados en aplicaciones comerciales, integraciones comerciales o adaptaciones específicas a ponerse directamente en contacto con PP4MNK para estudiar posibles acuerdos y colaboraciones.

Esta solicitud no limita los derechos concedidos por la licencia de software aplicable.

---

**PP4MNK FastMount**

*Less waiting. More working.*

*Menos esperas. Más productividad.*

Developed with the Linux community in mind.

Desarrollado pensando en la comunidad Linux.

**Enjoy Linux!** 🐧
