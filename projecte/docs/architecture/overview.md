# Arquitectura general de TechShop

## 1. Descripción de la arquitectura

TechShop utiliza una arquitectura sencilla basada en un único archivo Java, `Main.java`, donde se encuentra toda la lógica de la aplicación.

El programa está desarrollado para funcionar desde la consola y permite gestionar una tienda de informática mediante diferentes menús y opciones.

La aplicación está organizada internamente en 9 bloques funcionales que separan las diferentes responsabilidades del programa, facilitando su comprensión y mantenimiento.

El archivo principal se encuentra en:

`projecte/Main.java`

## 2. Organización interna de Main.java

El archivo `Main.java` se divide en los siguientes bloques:

1. **Configuración y constantes:** define las constantes, la capacidad máxima de los vectores y los valores necesarios para el funcionamiento del programa.
2. **Datos y almacenamiento:** organiza la información mediante vectores paralelos para guardar clientes, productos, stock y ventas.
3. **Interfaz de usuario:** controla la presentación de los menús y mensajes por consola.
4. **Colores y formato:** gestiona los colores ANSI y los caracteres Unicode utilizados para mejorar la presentación.
5. **Lectura de datos:** permite introducir información por teclado y controlar las entradas del usuario.
6. **Gestión de clientes:** permite registrar, consultar y gestionar los clientes de la tienda.
7. **Gestión de productos y stock:** permite administrar el catálogo de productos y sus existencias.
8. **Gestión de ventas y facturación:** permite realizar ventas, actualizar el stock y mostrar la información de las operaciones.
9. **Persistencia y ejecución:** gestiona la carga y el almacenamiento de datos, así como el funcionamiento principal de la aplicación.

## 3. Decisiones de diseño

Se han tomado las siguientes decisiones para desarrollar el proyecto:

- **Un único archivo:** toda la aplicación se encuentra en `Main.java`, sin separar el programa en diferentes clases.
- **Vectores paralelos:** se utilizan arrays para almacenar los datos de clientes, productos, stock y ventas.
- **Capacidad limitada:** los vectores tienen una capacidad máxima de 50 elementos.
- **Separación por bloques:** el código se organiza en nueve bloques para facilitar su lectura.
- **Colores ANSI:** se utilizan para diferenciar mensajes, avisos y opciones en la consola.
- **Aislamiento de colores:** los códigos ANSI se gestionan de forma separada para no mezclar el formato visual con la lógica del programa.
- **Cálculo del ancho visible:** se tiene en cuenta la longitud visible del texto para alinear correctamente los elementos de la interfaz.
- **Lectura local:** los datos introducidos por el usuario se leen desde la propia aplicación.

## 4. Tecnologías utilizadas

| Tecnología | Utilización |
|---|---|
| Java 25 | Lenguaje principal del proyecto. |
| JEP 512 | Permite utilizar clases implícitas. |
| java.lang.IO | Facilita la entrada y salida de datos. |
| Scanner | Permite leer datos introducidos por teclado. |
| Files y Path | Permiten trabajar con archivos y rutas. |
| Random | Permite generar valores aleatorios. |
| ANSI | Permite añadir colores a la consola. |
| Unicode | Permite utilizar caracteres especiales. |
| Arrays | Permiten almacenar los datos mediante vectores paralelos. |

## 5. Restricciones didácticas

El proyecto sigue las restricciones establecidas para el nivel de primero de Formación Profesional de Informática.

Por este motivo, se utilizan los recursos básicos de Java y se evitan determinadas características más avanzadas.

Las principales restricciones son:

- No utilizar la palabra reservada `class`.
- No utilizar `ArrayList`.
- No utilizar `HashMap`.
- No utilizar Streams.
- No utilizar expresiones lambda.
- Utilizar vectores paralelos para almacenar la información.
- Mantener toda la aplicación dentro de un único archivo Java.

Estas restricciones permiten practicar los conceptos fundamentales de programación y comprender mejor el funcionamiento interno de la aplicación.

## 6. Ejecución de la aplicación

Para ejecutar TechShop es necesario tener instalado el JDK 25.

Desde la raíz del proyecto se puede ejecutar mediante el siguiente comando:

```bash
java projecte/Main.java
```

La aplicación se ejecuta en la consola y muestra un menú principal desde el que se puede acceder a las diferentes funcionalidades de la tienda.