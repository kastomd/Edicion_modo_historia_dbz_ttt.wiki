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

Esta función borra por completo al pj del mini mapa, en su parámetro va el valor que introdujiste en el parámetro 5 de la `función 78`, nombrado como **character link**.

Aclaro que si intentas usar un **character link** que no existe en el mini mapa, dara un crasheo en el juego.

# **Función 7A - Cambiar posición a un pj**

Esta función cambia la posición del pj en el mini mapa, cabe decir que `no ejecuta animación` al cambiar de posición,
Tiene 3 parámetros
1. Este será la posición vertical.
2. Este la posición en horizontal.
3. Aquí va el valor que enlazaste al cargar el pj, ósea el del parámetro 5 en la `función 78`.

Aclaro que si intentas usar un **character link** que no existe en el mini mapa, dará un crasheo en el juego.

# **Función 24 - delay**

Esta función ejecuta un temporizador o un delay, básicamente no ejecutara las siguientes instrucciones después de cierto tiempo.

# **Función D8 - posición cámara**

Esta función le asigna una posición `fija` a la cámara

Tiene 3 parámetros
1. Desconocido.
1. Posición vertical.
1. Posición horizontal.

# **Función D9 - cámara con desplazamiento**
Cambia la posición de la cámara desde un punto `a` hasta un punto `b`, genera una animación de `desplazamiento` hasta el `punto b`.

Tiene 5 parámetros:
1. Este es el tiempo que se demora en desplazar del `punto a` al `punto b`
2. `Punto b` posición vertical
3. `Punto b` posición horizontal
4. `Punto a` posición vertical
5. `Punto a` posición horizontal

# **Función 59 - cagar story frames**
Carga los story frames o imágenes grandes, en su parámetro se ingresa un valor, el cual comienza del 0x0.

Internamente se realiza una suma a ese valor ingresado al parámetro, 0x0 indicara que es el archivo `0x350E`.

# **Función 5A - Borrar story frames**
Esta función borra el story frame en pantalla.

# **Función AC - animaciones sin efecto**
Carga animaciones al pj sin efectos.

# **Función D0 - Cargar animaciones o efecto linea anime**
Carga animaciones a los personajes, tambien se usa para el efecto linea anime.

Tiene dos parametros
1. Este parametro indica la animacion comenzando desde el 0x0, el efecto linea anime se activa con el valor `0x3` y `0x4`.
2. Aquí va el character link del pj al que se le aplicara la animacion o el efecto.

# **Función 9D - retornar character link user**
Esta funcion devuelve el character link del usuario osea el pj que esta controlando en ese momento

# **Función 7D y 7C - retornar posicion del pj**
Estas funcion devulven la posicion del pj, `7D` devuelve la vertival y `7C` devuelve la horizontal.

En su parametro va el character link del pj que se quiera obtener las posiciones.

# **Función DB - Guide Marker**
Esta funcion pone una guia en el minimapa, usada para indicar donde tiene que ir el usuario.

En el primer parametro va la posicion en vertical y en el otro la horizontal.

# **Función 82 - ocultar pj**
Hace invisible al pj en el mini mapa, tambien lo puede hacer visible.

# **Función 9E - Cambiar pj del user**
Cambia el pj controlado por el usuario, se pasa el character del pj que se desea controlar.

# **Función BB - asignar un compañero de combate**
Esta funcion asigna un compañero de combate, debe estar cargado en escena los dos pj,

1. El primer parametro indica el compañero, tambien puedes poner `0xFFFFFFFF` para eliminar el compañero.
2. Este indica al pj que se le aplicara el compañero.


# **Función D2 - Burbuja expresiva**

1. tiempo de aparición
2. valor del contenido de la burbuja
3. character link 

# **Función 81 - trasladar pj**
traslada al pj hacia una dirección especifica sin efecto solo con animacion de vuelo.

1. vertical
2. horizontal
3. character link

# **Funcion 7E - rotar pj sin animacion**
Rota al pj sin animacion

1. valor de rotación
2. character link

# **Función 80 - rotar pj con animacion**
Rota al pj con animacion de giro, el primer parametro indica el angulo.

![image](https://github.com/user-attachments/assets/281c1ec6-e91b-4cb7-9197-123ae6c12295)


# **Función 80 - rotar pj con animacion hacia otro pj**
Rota al pj con animacion hacia otro pj

![image](https://github.com/user-attachments/assets/5a9b71f7-1fc5-4ca1-acac-41908c0f36bb)

# **Función CF - mover pj hacia otra posicion con efectos**
mover pj con anim y efecto de vuelo

![image](https://github.com/user-attachments/assets/ea7c629c-3bae-4293-ba1c-9bdaecd90c75)

mover pj con efecto de teletransportacion

![image](https://github.com/user-attachments/assets/edd9e948-d12b-4480-b423-94a5be484a83)

# **Función 56 - fondo titulo del capitulo**
En su parámetro va la imagen del archivo del fondo del titulo del capitulo.

# **Función E9 - asignar archivo GSCF**
asigna el archivo GSCF a la batalla, el cual controla la mayoría de las cosas en combate

Parámetros:
1. siempre es 1 cuando tiene GSCF
2. archivo gcsf
3. character link pj enemigo
4. character link pj user

# **Funcion BC - comparador de ids**
funcion encarga de comparar las ids de los chibis con los characters links, los characters links contienen id de chibis tambien, asi que se estaria compara id con id internamente.

El juego puede detectar si nuestro pj tiene compañero, por lo que solo se le pasa el character link, lo mismo para el enemigo.
las ids de chibis pasadas son las que deseamos que esten en los charaters links, toda esta funcion devolvera 1, indicando que las ids estan en los character links, de lo contrario retorna 0, deciendonos que todas las id o alguna id no esta en los character links.

Está función trabaja en conjunto con la función `E9`, como se describió anteriormente la función BC compara las ids, para asegurarse que son las q se necesitan para cierto archivo **GCSF** y pasárselo a la función `E9`

Parámetros:
1. id acompañante del enemigo
2. id pj enemigo
3. id acompañante del user
4. id pj user
5. character link pj enemigo
6. character link pj user

# **Función ED - cambiar mini mapa**
Cambia el mini mapa, en su parámetro va el archivo del mini mapa que desea cargar

# **Funcion EB - activar efectos**
Esta funcion activa diferentes efectos

Si se usa 0x0 en el parametro de efecto

![image](https://github.com/user-attachments/assets/e9b70a9c-bcc3-44d5-826c-848917bd77f1)

Si se usa 0x1 en el parametro de efecto

![image](https://github.com/user-attachments/assets/cf0beaae-93a7-4617-a95f-8b9705911569)

Si se usa 0x2 en el parametro de efecto

![image](https://github.com/user-attachments/assets/4fde9733-6d7a-48d3-9a5e-48e87729a0cb)

Si se usa 0x3 en el parametro de efecto

![image](https://github.com/user-attachments/assets/eff854f0-d6bf-4688-986a-b4a85d540549)

Si se usa 0x4 en el parametro de efecto

![image](https://github.com/user-attachments/assets/c36a0e9b-ede6-45b9-98f8-e5e4d0b8b3ac)

# **Función DA - temblor cámara**
Activa el efecto temblor a la cámara

# **Función 76 - temblor dialogo**
Activa el efecto temblor al dialogo

Parámetros:
1. on/off
2. dialogo superior o inferior

# **Función 50 - eliminar diálogos en pantalla**
Elimina los diálogos en pantalla, en su parámetro indica con `0x0` o `0x1` el dialogo a eliminar

# **Función 3A - poner en blanco la pantalla**
Se puede usar tanto para poner en blanco la pantalla o en negro

Parámetros:
1. desconocido
2. on/off
3. efecto blanco 0x1

