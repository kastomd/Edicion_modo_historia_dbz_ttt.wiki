# **Función 45 - música**

Está función se encarga de cambiar o reproducir la música en el mini mapa, en su parámetro va un valor comenzando del 0x0, indicando 0 la primera música del juego la cual es el archivo `0x1127`.

Para la música en batalla, está se encuentra en el archivo **GCSF**, este archivo es el encargado de configurar la batalla.

# **Función 78 - cargar un personaje**

Esta función carga un personaje en el mini mapa, tomando los valores del tercer archivo BBQ del capitulo, el cual contiene las ID de los personajes.

Contiene 5 parámetros:
1. Este parámetro es desconocido, casualmente siempre es 0x0.
2. Este parámetro es desconocido, casualmente siempre es 0x0.
3. Este parámetro indica cual slot debe escoger el juego para cargarlo, es como una key.
4. Hace referencia hacia los CC_00 o CC_01, siendo 0 el CC_01 y 1 el CC_00.
5. Este valor es el que se utilizara para diferenciar entre los diferentes personajes en el mini mapa, un ejemplo es cuando quieres cambiarle la posición, con este valor indicas a que pj quieres hacerle eso.

# **Función 79 - eliminar pj del mini mapa**

Esta función borra por completo al pj del mini mapa, en su parámetro va el valor que introdujiste en el parámetro 5 de la `función 78`, nombrado como character link.

Aclaro que si intentas usar un **character link** que no existe en el mini mapa, dara un crasheo en el juego.

# **Función 7A - Cambiar posición a un pj**

Esta función cambia la posición del pj en el mini mapa, cabe decir que `no ejecuta animación` al cambiar de posición,
Tiene 3 parámetros
1. Este será la posición vertical.
2. Este la posición en horizontal.
3. Aquí va el valor que enlazaste al cargar el pj, ósea el del parámetro 5 en la `función 78`.

Aclaro que si intentas usar un **character link** que no existe en el mini mapa, dara un crasheo en el juego.

# **Función 24 - delay**

Esta función ejecuta un temporizador o un delay, básicamente no ejecutara las siguientes instrucciones después de cierto tiempo.

Función D8 - posición cámara

Esta función le asigna una posición `**fija**` a la cámara

Tiene 3 parámetros
1. Desconocido.
1. Posición vertical.
1. Posición horizontal.

# **Función D9 - cámara con desplazamiento**
Cambia la posición de la cámara desde un punto `a` hasta un punto `b`, genera una animación de `**desplazamiento**` hasta el `punto b`.

Tiene 5 parámetros:
1. Este es el tiempo que se demora en desplazar del `punto a` al `punto b`
2. `Punto b` posición vertical
3. `Punto b` posición horizontal
4. `Punto a` posición vertical
5. `Punto a` posición horizontal