# Proyecto Primer Bimestre

Dentro de la siguiente wiki se expondrá lo investigado dentro del proyecto. El trabajo realizado consistía en el entendimiento de aspectos básicos sobre el paradigma de programación orientada a objetos, dentro de un lenguaje diferente a Java. En este caso, el lenguaje empleado fue Ruby. 

A continuación se mostrarán como emplear diferentes conceptos dentro del lenguaje de programación y una pequeña significado dentro del lenguaje.

## Clase 

Una clase dentro de la Programación orientada a objetos puede ser definido como un molde o plantilla que contiene atributos y métodos que diferentes objetos tienen en común. Estas clases son necesarias para la creación de objetos. 

Dentro de Ruby la declaración de una clase es sencilla. Se debe utilizar la palabra clave __"class"__ seguido del nombre que se le quiera  otorgar. A continuación, se muestra como crear una clase de nombre Doctor: 

><img width="128" alt="Captura de Pantalla 2022-06-05 a la(s) 19 36 42" src="https://user-images.githubusercontent.com/92841886/172077270-6bc478ac-fdd5-4388-a9e9-06a542be5420.png">

Una cosa a resaltar es, dentro de Java se utilizan los "{}" para determinar el inicio y el final del contenido de una función, método, estructura, etc. Dentro de Ruby se utiliza la palabra reservada como class, def, etc, y para cerrar la estructura un __"end"__. 

## Atributos 

Como ya se mencionó, una clase contiene métodos y atributos. Estos últimos son "características" que distinguen a las diferentes instancias de una clase. Dentro de Ruby existen dos tipos de atributos, sin embargo, antes hablaremos de una particular de Ruby.

### Particularidad atributos Ruby

Ruby es un lenguaje de tipeado dinámico, no es necesario que se declare el tipo de dato que es un atributo. Además de no tener la necesidad de ser inicializados, estos son privados siendo imposibles acceder a ellos directamente. Es por esto que siempre se utilizan métodos para inicializar y declarar variables directamente, y siempre que queramos acceder a un atributos lo haremos mediante estos métodos (si es que son públicos.).

### Atributos de Clase

Los atributos de Clase son atributos compartidos por todas las instancias de una clase. Es decir, es un atributo que es común entre todos los objetos. Los atributos de clase dentro de Ruby, se declaran con __"@@"__. 

><img width="131" alt="Captura de Pantalla 2022-06-05 a la(s) 20 21 40" src="https://user-images.githubusercontent.com/92841886/172079566-65c88194-7d89-4508-9c54-683e7de43504.png">

### Atributos de Instancia

Los atributos de Instancia, son atributos que a diferencia de los de clases son atributos independientes para cada instancia de las clases. A diferencia de los atributos de Clase, se utilizan la palabra clave _"@"_.
                                  
Para declarar atributos se utiliza el símbolo reservado __"@"__.

><img width="158" alt="Captura de Pantalla 2022-06-05 a la(s) 22 00 59" src="https://user-images.githubusercontent.com/92841886/172087322-30d14750-8cbc-4d2c-92c1-1edc53e911e6.png">

En el ejemplo estamos declarando un atributo llamado __"name"__ dentro de una función y otorgándole un valor predeterminado. 

## Métodos get y set
Dentro de Ruby los atributos de instancia no se pueden acceder directamente. La única forma para acceder a un atributo es mediante el uso de métodos que retornen el valor (get) por ejemplo: 
><img width="152" alt="Captura de Pantalla 2022-06-05 a la(s) 22 49 18" src="https://user-images.githubusercontent.com/92841886/172091491-15adf925-a8e3-4a53-92bf-f069e69d3d9e.png">

De esta forma, si es que se desea imprimir el atributo name, se debe llamar al método getName. De igual forma, en el caso de que se quisiera cambiar un atributo en particular (set):
><img width="157" alt="Captura de Pantalla 2022-06-05 a la(s) 22 51 39" src="https://user-images.githubusercontent.com/92841886/172091696-83139709-af9e-4819-b3d8-e71abb3ee3df.png">

Ahora bien, existe una forma dentro de Ruby mucho más sencilla para evitarnos la escritura de todo el código anteriormente mostrado. Esto se hace utilizando el comando attr_accessor. 

### Attr_accessor
Como su nombre ya lo adelanta, es una acceso directo de un atributo. Si es que queremos evitar crear un método para obtener el valor, y otra para cambiarlo. Se debe escribir (fuera de cualquier método) ___"attr_accesor: "nombre del atributo" "___. Lo que sucede internamente, es que el lenguaje de programación crea el método get y set, evitándonos código. Se debe escribir de la siguiente forma: 

><img width="293" alt="Captura de Pantalla 2022-06-05 a la(s) 23 16 04" src="https://user-images.githubusercontent.com/92841886/172093875-83491559-e91d-438a-af9a-b8258e9cb294.png">

Dentro del código estamos creando un objeto denominado p1, posteriormente accedamos al atributo name para imprimirlo (__"puts p1.name"__) y finalmente para cambiar su valor (__"p1.name= "Nahomi""__). ¡Todo esto sin la necesidad de crear métodos get y set! El programa imprime lo siguiente:

><img width="78" alt="Captura de Pantalla 2022-06-05 a la(s) 23 18 29" src="https://user-images.githubusercontent.com/92841886/172094049-5c51f710-de4a-4aab-b4c3-7d90bb35e465.png">

Además, se pueden declarar más atributos en una misma línea de código. De la siguiente forma:

><img width="284" alt="Captura de Pantalla 2022-06-05 a la(s) 23 37 39" src="https://user-images.githubusercontent.com/92841886/172095779-ad6c5073-dd03-4eb5-a844-cfc2f954933e.png">


¿Pero qué sucede si existe un atributo que se desea que solo sé escriba o lea? Para eso existen los dos métodos siguientes:

### Attr_reader

Como su nombre lo menciona, este atributo permite leer el contenido del atributo, mas no, modificarlo. Es decir, cumple la función de un get de Java. La forma de utilizarlo es la misma que el método Attr_accessor. De la siguiente forma: 
 
><img width="190" alt="Captura de Pantalla 2022-06-05 a la(s) 23 44 40" src="https://user-images.githubusercontent.com/92841886/172096374-167a5f40-98cc-46f7-9369-698dce71bf7a.png">

### Attr_writer

Finalmente, este método permite solo modificar el atributo. La forma es idéntica solo que se utiliza la palabra writer: 

><img width="249" alt="Captura de Pantalla 2022-06-05 a la(s) 23 46 50" src="https://user-images.githubusercontent.com/92841886/172096573-d8d19517-1f6f-49a5-bd50-b1fbb2355dfd.png">

## Modificadores de acceso

Dentro de Ruby, los modificadores de acceso interfieren en la visibilidad de los métodos de instancia. Estos pueden ser privados, públicos y protegidos. Por defecto, todos los métodos declarados son privados, a menos de que se les declare privados o protegidos. Los diferentes modificados son empleados para la abstracción de datos.

### Modificador público

Este es el modificador por defecto, por ende, no se necesita que se especifique si el método es público. Cuando un método es público significa que puede ser llamado desde cualquier parte del programa. Ya sea desde una diferente clase, método, etc. Por ejemplo, el método name, se puede llamar desde diferentes apartados del programa o directamente: 

><img width="776" alt="Captura de Pantalla 2022-06-06 a la(s) 09 25 20" src="https://user-images.githubusercontent.com/92841886/172180782-139a1c90-161c-49ce-ad05-a984722fe431.png">

### Modificador protegido

Los métodos que son inicializados protegidos no pueden ser llamados directamente. Sin embargo, pueden ser llamados por métodos de otras clases que deriven de la clase donde se encuentra el método, o por métodos de la misma clase. Para declarar un método protegido utilizamos la palabra clave __"protected"__

><img width="723" alt="Captura de Pantalla 2022-06-06 a la(s) 10 11 13" src="https://user-images.githubusercontent.com/92841886/172189415-48259582-e45e-4c12-ad67-932491f0ab3e.png">


### Modificar privado

De los tres métodos, este es el más seguro de todos. Pues, la única forma de acceder al mismo es mediante métodos de la misma clase. La forma de denominar que un método es privado es utilizando la palabra reservada ___"private"___ . A continuación se muestra un ejemplo:

><img width="756" alt="Captura de Pantalla 2022-06-06 a la(s) 10 16 41" src="https://user-images.githubusercontent.com/92841886/172190561-c3a543b0-ad11-4d16-8f81-101e9a5550db.png">

## Constructores 

Como se menciono en el tema de atributos estos siempre son inicializados dentro de métodos. Hasta ahora hemos utilizado un método para declarar el atributo, sin embargo, eso no es eficiente pues tendríamos que crear un método para cada atributo. 

Para esto usamos los constructores, dentro de Ruby este método especial se llama initialize. Cuando creamos un objeto de una clase que contiene este método, el programa automáticamente llama al método initialize. Lo único que debemos que otorgar (en el caso de requerirse) serían los argumentos. 

Para crear este método lo que debemos escribir es la palabra clave __"def initialize"__ posteriormente la acción que deseemos que se realice siempre que se cree un objeto y finalmente la palabra clave __"end"__. De la siguiente forma: 

><img width="744" alt="Captura de Pantalla 2022-06-06 a la(s) 10 51 47" src="https://user-images.githubusercontent.com/92841886/172197391-cb13e740-5bb7-4231-b92f-6b6c827f45f2.png">

## Sobrecarga de constructores

Dentro de Ruby no es permitido el tener una sobrecargar de métodos (constructores). Es decir, no se pueden tener dos métodos que tengan un mismo nombre y su diferencia sean los argumentos. Esto se debe al tipo de lenguaje de programación que es. 

Y es que la sobrecarga de métodos es algo que se da dentro de lenguajes que contiene un tipeado estático, es decir, la vinculación de métodos sucede dentro del compilado. Ruby, al tener un tipeado dinámico, lo que realiza al momento de tener dos métodos con el mismo nombre es inhabilitar el primero y solo considerar el segundo método. 

A continuación se presenta un ejemplo de sobrecarga de constructores y lo que sucede dentro de Ruby: 

><img width="845" alt="Captura de Pantalla 2022-06-07 a la(s) 10 32 28" src="https://user-images.githubusercontent.com/92841886/172421217-c8a65aab-2bac-4da1-9be6-16f66c28cacc.png">

Si ejecutamos el programa obtendremos un error, el cual nos comentará que se necesita brindar 3 argumentos, no 4. Es decir, ignora el primer constructor con cuatro argumentos y considera solo el último. Lo mismo sucede con todos los métodos. 

### Creación de objetos

Para la creación de objetos, primeramente, se debe escribir el nombre del objeto seguidamente de un igual, el nombre de la clase de objetos con la palabra reservada __".new()"___ y en el caso de tener el constructor colocar los argumentos que se necesiten. De la siguiente forma:

><img width="821" alt="Captura de Pantalla 2022-06-06 a la(s) 13 38 58" src="https://user-images.githubusercontent.com/92841886/172224967-f4148d4a-19b0-4749-95a1-dbc63ecfd0f8.png">

Este sería el caso de que poseemos un constructor, en el caso de no tenerlo el código es idéntico solo que no se deben colocar argumentos. Se debe realizar de la siguiente forma: 

><img width="796" alt="Captura de Pantalla 2022-06-06 a la(s) 13 41 48" src="https://user-images.githubusercontent.com/92841886/172225620-db1d7725-0fee-465b-98df-653c705f7fe9.png">

## Validación de datos

El último tema que se revisará, es acerca de la validación de datos. En este caso, hablamos de los datos que se otorgan para que los métodos realicen sus acciones. En java, se utilizan el método de throw y catch, sin embargo, dentro de Ruby estos términos hacen referencia a otras acciones. El sustituto de Throw es raise.

Para lanzar un error utilizamos la palabra reservada __"raise"__ seguido del tipo de error, el mensaje que se quiera dar y, finalmente, se escribe unless seguido de la condición para que la excepción ocurra o no. A continuación se muestra un ejemplo, donde se utiliza este método.

><img width="953" alt="Captura de Pantalla 2022-06-09 a la(s) 01 16 29" src="https://user-images.githubusercontent.com/92841886/172777673-c44b359e-3b3d-483f-b576-8a689048dbd7.png">.<img width="941" alt="Captura de Pantalla 2022-06-09 a la(s) 01 16 44" src="https://user-images.githubusercontent.com/92841886/172777713-d0390100-516a-4ff5-aa58-fcc01deae20a.png">

Cosas a tener en cuenta, podemos colocar varias excepciones dentro de un método, en caso de que la anterior no ocurra se salta la siguiente. También un método muy importante para la verificación de excepciones es "variables".is_a? __tipo de dato__, que nos permite verificar el tipo de dato que se ingresa.

Existe la posibilidad de verificar dentro de un raise varias condiciones, utilizando los operadores lógicos (or, and). De esta forma: 

<img width="918" alt="Captura de Pantalla 2022-06-09 a la(s) 01 25 27" src="https://user-images.githubusercontent.com/92841886/172779110-c6a954ca-9f96-4881-a6df-001bea629998.png">



