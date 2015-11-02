# Git 
 
  - [git --distributed-is-the-new-centralized](https://git-scm.com/): página oficial del proyecto.
 
  - [tryGit](https://try.github.io): tutorial interactivo de 15 minutos para conocer los comandos básicos de git desde terminal.
  
  - Tanto en GNU/Linux como en [Windows](https://git-for-windows.github.io/), se proveen las herramientas `git-gui` (Git GUI) y `gitk` (Repository -> Visualize * History).
 
  - Existen [GUIs alternativas](https://git-scm.com/downloads/guis), gratuitas y de pago. [GitHub Desktop](https://desktop.github.com/) (disponible para Windows y Mac) ofrece una integración completa de credenciales (generación y adición de claves).
 
# GitHub
 
  - Además de la gestión de código fuente mediante Git, GitHub ofrece recursos para facilitar la gestión y documentación de los proyectos:
  
    - Para la documentación se utiliza una sintaxis basada en [Markdown](https://es.wikipedia.org/wiki/Markdown), pero con ciertas particularidades. En [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) hay una referencia de la sintaxis utilizada en Github.
	
	  - El contenido del fichero `REAMDE.md` en la raíz del repositorio se muestra en la página principal del proyecto.
	  - Se facilita una wiki, accesible a través de `github.com/<user|organization>/<repo>/wiki` compuesta por múltiples ficheros `.md`. Además de la posibilidad de editar el contenido a través de la web, en ["Adding and editing wiki pages locally"](https://help.github.com/articles/adding-and-editing-wiki-pages-locally/) hay instrucciones sobre cómo hacer un `git clone` de la wiki, y sobre el formato a utilizar a la hora de editar o crear ficheros.
  
  - Se dispone de un gestor de tareas/bugs, accesible a través de `github.com/<user|organization>/<repo>/issues`. En [Mastering Issues](https://guides.github.com/features/issues/) hay una lectura de 10 minutos sobre su uso.

  - Se provee espacio para almacenar una web estática en HTML + CSS, accesible a través de `<user|organization>.github.io`. Al igual que en el caso de la wiki, el contenido de ésta se gestiona como un repositorio más, tal como se explica en [Getting Started with GitHub pages](https://guides.github.com/features/pages/). Adicionalmente, ya que la página GitHub lo utiliza, se soporta el uso de [Jekyll](https://jekyllrb.com/), un generador de contenido estático con estructura tipo blog, escrito en [Ruby](https://www.ruby-lang.org). El artículo [Using Jekyll with Pages](https://help.github.com/articles/using-jekyll-with-pages/) ofrece más información al respecto.
  
  - En [GitHub Guides](https://guides.github.com/) hay más guías para comprender el flujo de colaboración promovido en GitHub (basado en 'forks' y peticiones de 'pull').

# Arduino

 - [ShiftOut](https://www.arduino.cc/en/Tutorial/ShiftOut), cómo utilizar un registro de desplazamiento para controlar (k*8 salidas, donde k:0,1,2...) utilizando sólo 3 puertos del Arduino.

 - [VirtualWire](https://www.pjrc.com/teensy/td_libs_VirtualWire.html)

 - IDEs alternativos parar trabajar con Arduino:
   - [CodeBlocks Arduino IDE](http://arduinodev.com/codeblocks/)
   - [MariaMole](http://dalpix.com/mariamole)
   - [Atmel Studio](http://www.atmel.com/tools/atmelstudio.aspx), requiere [Arduino for Microsoft Visual Studio](http://www.visualmicro.com/)
   - [Eclipse](https://eclipse.org/), [playground.arduino.cc/Code/Eclipse](http://playground.arduino.cc/Code/Eclipse)
   - Lenguajes gráficos:
     - [S4A](http://s4a.cat/), para unir [Scratch](https://scratch.mit.edu/) y Arduino
     - [Ardublock](http://blog.ardublock.com/)
     - [miniBloq](http://blog.minibloq.org/)
     - [Embrio.io](http://www.embrio.io/)
  - [playground.arduino.cc/Main/DevelopmentTools](http://playground.arduino.cc/Main/DevelopmentTools)
 - [Fritzing](http://fritzing.org) para diseñar montajes, esquemas e incluso PCBs.

# Electrónica

 - [Arduino-USB: comunicación serie (RS232, USB, TTL)...](https://github.com/FreeJaus/ardupi/wiki/Arduino-USB:-comunicaci%C3%B3n-serie-%28RS232,-USB,-TTL%29-y-programaci%C3%B3n-%28sketch,-bootloader,-ISP...%29)
 - [Arduino EMF Detector](https://www.youtube.com/watch?v=y1Bke3750WE), para entender el efecto de la radiación electromagnética en un cable suelto.
 - [1-Day Project: Build Your Own Arduino Uno for $5](https://www.youtube.com/watch?v=sNIMCdVOHOM), el montaje de un Pro Mini con componentes discretos (uC, oscilador, dos condensadores y un LED). Dependiendo del tamaño del proyecto, puede ser suficiente con un Attiny, como se ve en [How-To: Shrinkify Your Arduino Projects ](https://www.youtube.com/watch?v=30rPt802n1k).