Welcome to the Edicion_modo_historia_dbz_ttt wiki!

# **Como abrir un archivo bbq.json**

Primer paso ir a file>open, cambiar tipos de archivos de Graph a json y por ultimo click en abrir

![image](https://github.com/user-attachments/assets/11526278-9167-4a65-ab5f-9ccabbc2b2e7)

Si todo esta bien saldrá la siguiente ventana, no la cierres hasta que termines.

![image](https://github.com/user-attachments/assets/5504e711-fc94-450f-978c-a2ce0310872b)

donde la columna 1 estarán las funciones y la columna 4 muestra los parámetros de la misma, las demás columnas no son muy importantes en este tuto pero están si las quieres analizar

1. Tienes el botón **Update EditFunctions**, sirve para actualizar un archivo que contiene la cantidad de parámetros de las funciones locales, recomiendo hacerlo cuando abres un bbq.json por primera vez, si no lo haces pues tendrás problemas con el codigo bbq, puedes editar ese archivo si gustas.
2. El **open function** pues abre la funcion seleccionada, se encargara de convertir el codigo bbq a Graph.
3. Y por el **change editfunction.json** puedes cambiar el archivo que contiene la info de las funciones locales por otro si deseas.

Cuando abres un archivo bbq.json se crea una carpeta con el mismo nombre del archivo, recomiendo guardar los cambios o tus archivos Graph en esa carpeta, de igual forma el archivo "Edit_functions.json" esta guardado en esa misma carpeta

![image](https://github.com/user-attachments/assets/63918da4-99bb-4802-a6af-1115ba8c3f4a)

Al cerrar el programa y volver editar un archivo Graph, debes abrir el archivo bbq.json al que pertenece, osea hacer todo desde el primer paso, despues de eso ya podras abrir el archivo Graph, la razón de hacer esto es debido a que se necesita el archivo **"Edit_functions.json"**, si no se usa el archivo correcto tendrás errores, principalmente en los parámetros de las funciones locales.

Cualquier duda puedes contactarme mediante discord, se paciente ya que puedo tardar mucho en responder.

# **Usar nodos de operación aritmética**

Usaremos como ejemplo el de suma, en el cual solamente pondremos los nodos input para cargar un valor 0x1 y 0x3; y pasamos el resultado del nodo como parámetro para usarlo en cualquier otro nodo.

![image](https://github.com/user-attachments/assets/8268f2b6-0895-4254-94c8-70a142095916)

Para el resto de nodos aritméticos, lógicos, etc. es igual.


# **Nodo FuncionEV**

Este te permite usar otros nodos que no son compatible con su color.

✔ En este caso nos referimos a la salida y entrada de los nodos, tiene que ser **_in(entrada) color azul_** con **_out(salida) azul_**.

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

En este caso no es necesario usar el nodo funcioEv, puedes conectarlo **directamente**, el name Var tiene que ser la referencia a la donde tienes guardado el valor que deseas usar, en mi caso guarde el valor 0x1 en la referencia 0x0

![image](https://github.com/user-attachments/assets/e8dff7e8-4f0a-4408-a2a4-50977fd881fd)

❌Si usas el funcionEv para con el nodo save_load puede darte un error al convertirlo a código bbq.json

