Welcome to the ProjectUML wiki!

# Caso de estudio: Recetario de carnes

### Hector Hugo Vidaña Arrieta

### 159957

### Metodos Formales en especificacione de diseño de software

## Introducción 
En este documento presentaremos una idea de una aplicación que les servirá a todas las personas que deseen preparar un corte de carne, con el fin de alentar a las personas a preparar sus propios platillos.

## Tabla de contenido

* Descripción	

* Justificación	

* Universo del discurso	

* Tabla de requerimientos	

* Anexo	

* Tabla de casos de uso	

* Léxico extendido del lenguaje	

## Descripción
Se trata de un programa que ayuda a conocer la mejor cocción de cualquier corte de carne, ya que en ocasiones ciertas temperaturas logran darle un mejor sabor al corte. Se le da a la aplicación la cantidad de personas y el corte que se desea preparar, y la aplicación muestra las diferentes recetas que se pueden preparar, haciendo un ajuste a la temperatura y tiempo de cocción necesarios para cortes proporcionados.

Además de la receta, la aplicación proporciona ayuda en tiempo real cuando se está cocinando, dando un monitoreo de la temperatura, y avisando cuando sea momento idóneo para darle la vuelta a la carne. Existen parrillas capaces de calcular la temperatura que hay dentro de la parrilla, como las parrillas de la serie de productos “Lynx’s Smart Grill” (imagen presente como anexo #1). Hacer uso de estas nos ayudará a que la aplicación reciba la información en tiempo real. 

Esta información permite que la aplicación implemente sistemas de seguridad, los cuales van desde evitar que la carne se queme, hasta evitar un incendio. Dichos sistemas implementan el uso de alarmas con avisos de precaución, pero también sistemas de emergencia que extingan el fuego en caso de que se presenten una situación crítica, esto es en el caso de que la parrilla lo permita.

La aplicación incluye también la posibilidad de crear un usuario y enviar tus propias recetas, las cuales se incluirán en un apartado diferente para facilitar la navegación. Para mantener la viabilidad de la aplicación, se manejan usuarios con cuentas gratuitas y de paga.

Los usuarios con cuentas gratuitas recibirán publicidad no intrusiva en la parte superior de la aplicación, mientras que los que tengan cuentas de paga no recibirán publicidad, y desbloquearán funciones especiales.

## Justificación

Este producto es viable por la cantidad de gente y negocios que serían usuarios de este servicio y que empresas como LG podría integrar esta aplicación en sus productos enfocados a la cocina además industrias enfocadas a la cocina culinaria se verían beneficiadas con esta tecnología y no solo hablamos de grandes empresas si no también beneficiaria a muchos hogares al facilitar su concina en casa.

## Universo del discurso

La interacción del software con el usuario será la más óptima para que la interacción usuario-maquina quede bien establecida y se entienda lo que cada acción tomada conlleva a diferentes resultados dentro del mismo software, no se espera que el usuario batalle para encontrar cada cosa ya que será una pequeña interfaz principal capaz de transmitir lo que cada orden puede hacer en el programa. La interfaz de internet costará un poco la adaptación ya que al no ser algún tipo de móvil este no contará con un servicio de búsqueda en internet como los que ya conocemos (Chrome, Explorer, Firefox) este será uno implementado por nosotros hecho para el software y que se intente una respuesta más nativa de esta.

Dicho lo anterior, el usuario debe entender por lógica lo que el software o la interfaz intenta trasmitir, este proceso de interacción será corta debido a la manera de búsqueda y aplicación del recetario ya el software se encargará de dar inicialización al proceso de cocción de dicho corte de carne a preparar y este tendrá un fin automático al momento de ya estar listo el corte podrá haber un apagado o un continuar para poder seguir usando el producto.

Esta interacción con el usuario se verá apoyada por el sistema de la parrilla, debido a que esta, al conectarse con nuestro sistema, brinda información extra que mejora la experiencia del usuario, permitiendo manipulación directa a la parrilla y uso del sistema de seguridad de forma automática si se llega al estado de emergencia.

La implementación de este proyecto tiene gran cobertura hablando económicamente ya que todos poseen una parrilla para calentar productos comestibles, viéndolo de esta manera nuestro producto es viable y estable con un mercado ya establecido para su venta.

## Tabla de requerimientos

* El sistema debe tener acceso al bluetooth del dispositivo.
* El sistema debe tener acceso al Wi-Fi del dispositivo.
* El software tiene que contar con una base de datos para las recetas.
* La aplicación debe poder actualizar la base de datos de las recetas, por medio de internet.
* El sistema debe tener una interfaz agradable e intuitiva.
* El sistema debe tener sistema de seguridad (antiincendios).
* La aplicación debe contar con seguridad de información.
* El sistema debe poder recibir información sobre lo que se desea preparar (corte y cantidad de personas).
* El software necesitar ser capaz de realizar los ajustes a las porciones necesarias.
* El sistema debe tener almacenamiento para consultar las recetas aún sin acceso a internet.
* La aplicación tiene que permitir crear un usuario.
* El sistema debe contar con una base de datos para almacenar los usuarios.
* La aplicación tiene que permitir enviar tus propias recetas.
* La interfaz debe mostrar una pestaña diferente para recetas aprobadas y recetas de los usuarios.
* El sistema debe incluir publicidad.
* El sistema debe permitir hacer pagos a los creadores de la aplicación para desbloquear las funciones premium.
* El software debe tener funciones bloqueadas para los usuarios no-premium.
* La aplicación debe brindar información en tiempo real sobre el estado de la parrilla.


## Anexo
A nuestro compañero Hugo le, citando textualmente, “encanta la carne”, pero ya que recientemente se mudó de su hogar, lejos de su familia, ha tenido que verse por sí mismo. Debido a esto, ha aprendido a cocinar sus propios alimentos, pero le hubiera encantado tener un lugar donde pudiera aprender a preparar su comida favorita, la carne. Cuando nos contó esta historia, se nos ocurrió la idea de aprovechar la tecnología existente para apoyar a las personas que estén en su situación.


 







