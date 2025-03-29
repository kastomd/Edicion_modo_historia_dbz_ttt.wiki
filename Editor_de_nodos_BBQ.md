Welcome to the Edicion_modo_historia_dbz_ttt wiki!

# **About nodos**
Apartado de ayuda con informacion semidetallada de los nodos
![image](https://github.com/user-attachments/assets/164cb843-9836-4681-8f1a-22ce9bed56c3)
puedes usar palabras claves para encontrar el nodo que deseas usar (solo disponible para una cantidad de nodos)
![image](https://github.com/user-attachments/assets/714ad85f-d58c-487a-ade5-207647c0f4ff)
![image](https://github.com/user-attachments/assets/66c545b7-6d1f-4595-a4f6-f7333aa61ff3)


## Palabras claves usables:

- dialogopj-Dialoguepj
- fade
- delay-Demora
- loadCombat-Cargarcombate
- musica-Music
- eliminardialogos-Deletedialogues
- storyframe-Load-Cargar
- deletestoryframe-Eliminarstoryframe
- dialogonarrador-Dialoguenarrator
- eliminardialogonarradorDeleteDialoguenarrator-Borrar
- dialogonarrador-Dialoguenarrator
- pjPersonajeCharacterCargar
- eliminarpj-Deletepj
- Moverpj-Movepj
- pospj-Horizontal-pj-Posicionpj
- pospj-Vertical-pj-Posicionpj
- rotatepj-Rotarpj
- rotarpj-Rotatepj
- movepj-Moverpj
- ocultar-Hide
- pj-Characterlink-Userpj
- changepj-Cambiarpj
- anim
- equipoTeam
- animpj
- anglerotate-AnguloRotar
- burbuja
- camera-Camara
- guide-Guia
- valor-Value

Implementado un visualizador preview del orden de ejecucion de los nodos, antes de convertirse a bbq json
![image](https://github.com/user-attachments/assets/407c4929-d371-406b-a1e1-65d05c70a6c3)

## **Extensión jsong**
Esta extensión es la que usa el programa para guardar los archivos **Graph** que contienen todo la información de los nodos.

Son archivos con formato json solo con la "g" al final para diferenciar de los demas archivos

# **Como abrir un archivo bbq.json**

Primer paso ir a file>open, cambiar tipos de archivos de Graph a json y por ultimo click en abrir

![image](https://github.com/user-attachments/assets/11526278-9167-4a65-ab5f-9ccabbc2b2e7)

Si todo esta bien saldrá la siguiente ventana, no la cierres hasta que termines.

![image](https://github.com/user-attachments/assets/5504e711-fc94-450f-978c-a2ce0310872b)

donde la columna 1 estarán las funciones y la columna 4 muestra los parámetros de la misma, las demás columnas no son muy importantes en este tuto pero están si las quieres analizar

1. Tienes el botón **Update EditFunctions**, sirve para actualizar un archivo que contiene la cantidad de parámetros de las funciones locales, recomiendo hacerlo cuando abres un bbq.json por primera vez, si no lo haces pues tendrás problemas con el código bbq, puedes editar ese archivo si gustas.
2. El **open function** pues abre la función seleccionada, se encargara de convertir el código bbq a Graph.
3. Y por el **change editfunction.json** puedes cambiar el archivo que contiene la info de las funciones locales por otro si deseas.

Cuando abres un archivo bbq.json se crea una carpeta con el mismo nombre del archivo, recomiendo guardar los cambios o tus archivos Graph en esa carpeta, de igual forma el archivo "Edit_functions.json" esta guardado en esa misma carpeta

![image](https://github.com/user-attachments/assets/63918da4-99bb-4802-a6af-1115ba8c3f4a)

Al cerrar el programa y volver editar un archivo Graph, debes abrir el archivo bbq.json al que pertenece, osea hacer todo desde el primer paso, después de eso ya podrás abrir el archivo Graph, la razón de hacer esto es debido a que se necesita el archivo **"Edit_functions.json"**, si no se usa el archivo correcto tendrás errores, principalmente en los parámetros de las funciones locales.

Cualquier duda puedes contactarme mediante discord, se paciente ya que puedo tardar mucho en responder.

# **Usar nodos de operación aritmética**

Usaremos como ejemplo el de suma, en el cual solamente pondremos los nodos input para cargar un valor 0x1 y 0x3; y pasamos el resultado del nodo como parámetro para usarlo en cualquier otro nodo.

![image](https://github.com/user-attachments/assets/8268f2b6-0895-4254-94c8-70a142095916)

Para el resto de nodos aritméticos, lógicos, etc. es igual.
A continuación te presente cierta información de [Zero_devs](https://www.youtube.com/@Zero-Devs) sobre como se realizan esta operaciones internamente

`$add  :[03]             ;a+b`

`$sub  :[03]             ;b-a`

`$mul  :[03]             ;b*a`

`$div  :[03]             ;b/a`

`$mod  :[03]             ;b%a`

`$add1 :[03]             ;a++`

`$sub1 :[03]             ;a--`

Mas info [aqui](https://mega.nz/folder/CBo2DbjC#buQ42EHFXBVg5qMRiRaezg/file/HZJEnZwL)

# **Nodo FuncionEV**

Este te permite usar otros nodos que no son compatible con su color.

✅ En este caso nos referimos a la salida y entrada de los nodos, tiene que ser **_in(entrada) color azul_** con **_out(salida) azul_**.

![image](https://github.com/user-attachments/assets/d29ac6b6-153f-4e71-8800-be1f404bf687)

❌ si conectas así, **estará mal**, ya que se quiere usar el nodo como parámetro en otro nodo. ❌

![image](https://github.com/user-attachments/assets/ffcc59ca-d3d3-42eb-853e-d9ca12a087d2)

Recuerda esto solo es para nodos **sys** o **local_f**, para el nodo save_load no aplica usar funcionEv.

# **Nodos Save_Load**

Estos nodos se pueden interpretar como variables, el nodo te permite guardar un valor y hacer referencia a esa variable, para usarla como paremetro.

**Ejemplo para guardar un valor en una variable**

![image](https://github.com/user-attachments/assets/6e4c588c-1625-46ba-9526-82cc3c9080c9)

🔴 El valor que deseamos guardar

🟢 Este será la referencia para usar ese valor guardado, o lo mismo que decir el name de la variable

**Como usar esa variable como parámetro para un nodo o función**

En este caso no es necesario usar el nodo funcioEv, puedes conectarlo **directamente**, el name Var tiene que ser la referencia a donde tienes guardado el valor que deseas usar, en mi caso guarde el valor 0x1 en la referencia 0x0

![image](https://github.com/user-attachments/assets/e8dff7e8-4f0a-4408-a2a4-50977fd881fd)

❌Si usas el funcionEv con el nodo save_load puede darte un error al convertirlo a código bbq.json

# **Label y jump**
1. El nodo **label** es usado para instrucciones de salto
2. El nodo **jump** realiza el salto o va hacia la label

En este caso la instrucción jump hará que no se ejecute el nodo 45 y se ejecutara el nodo 81 con los demás nodos.

![image](https://github.com/user-attachments/assets/4fc0565d-9444-4d53-8351-4585d8761b7c)

# **If not - beqz**

Este nodo o instrucción replica la condición `if a == 0` o lo mismo decir en python `if not a` o `if a == False`, la cual cuenta con dos parámetros
1. **LabelRef:** se usa la referencia del label donde se desea hacer el salto, si se cumple la condición.
2. **params 1:** este es el parámetro que se evaluara la condicional si es igual a 0.

Combinando esto con el nodo **label** podemos crear bucles de la siguiente manera:

![image](https://github.com/user-attachments/assets/38d51e85-e317-49ed-b313-8d2c80681419)

[Archivo_graph_bucle_BBQ](https://www.mediafire.com/file/ojir6n9kh65eea4/bucle.jsong/file)

Te explico lo que esta pasando aquí:
1. Primero se crea una variable var_0 con el valor de 5
2. Luego se crea la label con ref 15
3. Después ponemos un nodo 7A el cual cambiara la posición del pj, con el valor de var_0 multiplicado por 0x3
4. Seguido guardamos el resultado de la resta de la var_0 en otra variable nombrada var_1
5. Actualizamos a var_0 con el valor de var_1
6. Usamos el nodo if para comprobar si var_0 es igual a 0x0 y si se cumple esta condición salta a la label 16
7. Si no se cumple la condición del if ejecuta la instrucción jump, la cual va hacia label 15
8. Por ultimo se crea la label 16 y seguido esta el nodo 45, el cual cambiara la música si var_0 es igual 0x0

El bucle continúa ejecutándose hasta que `var_0` llegue a 0. Dado que `var_0` decrece en 1 en cada iteración, el bucle se ejecutará 5 veces (una vez por cada valor de `var_0`, desde 5 hasta 1), por lo cual la posición del pj cambiara 5 veces.

# **Operadores lógicos y Operaciones Bit a Bit (Bitwise)**
Los operadores bit a bit se usan principalmente para trabajar con datos binarios (bits), mientras que los lógicos se usan para evaluar condiciones entre valores booleanos.

Puedes usar varios nodos lógicos por ejemplo:

1. **$eq**: Evalúa si `a` es igual a `b` (`a == b`).
2. **$neq**: Evalúa si `a` es diferente de `b` (`a != b`).
3. **$eqz**: Evalúa si `a` es igual a 0 (`a == 0`).
4. **$nzand**: Evalúa si tanto `a` como `b` son diferentes de 0 (`a != 0 && b != 0`).
5. **$nzor**: Evalúa si alguno de los valores, `a` o `b`, es diferente de 0 (`a != 0 || b != 0`).

---

### Operadores Renombrados para Comparación
Los siguientes opcodes son similares en funcionamiento pero están diseñados para casos específicos con enteros:
- **$alt**: Evalúa si el valor entero de `a` es menor que `b` (`int(a) < b`).
- **$age**: Evalúa si el valor entero de `a` es mayor o igual que `b` (`int(a) >= b`).
- **$blt**: Evalúa si `b` es menor que el valor entero de `a` (`b < int(a)`).
- **$bge**: Evalúa si `b` es mayor o igual que el valor entero de `a` (`b >= int(a)`).

---

### Operadores bit a bit
1. **$neg** (`~a`):  
   Realiza la operación **NOT bit a bit**, que invierte todos los bits de `a`. En binario, transforma los ceros en unos y viceversa.

2. **$and** (`a & b`):  
   Realiza la operación **AND bit a bit** entre los valores `a` y `b`. Devuelve un 1 solo cuando ambos bits correspondientes son 1.

3. **$or** (`a | b`):  
   Realiza la operación **OR bit a bit** entre `a` y `b`. Devuelve un 1 cuando al menos uno de los bits correspondientes es 1.

4. **$xor** (`a ^ b`):  
   Realiza la operación **XOR bit a bit** entre `a` y `b`. Devuelve un 1 solo cuando los bits correspondientes son diferentes.

5. **$sl** (`b << (a & 0x1f)`):  
   Desplaza los bits de `b` hacia la izquierda. El desplazamiento se determina por el valor de `a & 0x1f` (los 5 bits menos significativos de `a`). Esto es útil para operaciones rápidas como multiplicaciones por potencias de 2.

6. **$sr** (`b >> (a & 0x1f)`):  
   Desplaza los bits de `b` hacia la derecha. Al igual que `$sl`, el desplazamiento se determina por el valor de `a & 0x1f`. Es útil para dividir por potencias de 2.

Todos estos nodos o opcodes te retornaran un valor, los nodos lógicos retornaran 0 o 1, o lo mismo que verdadero o falso, los bit a bit tambien retornan valores y son usados para casos específicos.

Mas info [aqui](https://mega.nz/folder/CBo2DbjC#buQ42EHFXBVg5qMRiRaezg/file/HZJEnZwL)

# **Nodos BBQ sys y BBQ local**

Los nodos BBQ sys son funciones integradas dentro del código del juego, cada una con diferentes acciones a realizar.

Los nodos BBQ local son funciones creadas dentro del archivo BBQ y solo se pueden usar dentro de ese mismo archivo, contienen diferentes acciones creadas con los opcodes. Algunas funciones locales como la `función local 11` o `12` mantienen el mismo código en todos los archivos BBQ, pero no quiere decir que deben tener el mismo código, se hace así para ahorrar escribir código repetitivo y disminuir el peso del archivo o la cantidad de instrucciones.

