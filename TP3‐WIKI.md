## ¿Qué es una wiki?

Una wiki es un espacio dentro de un repositorio de GitHub donde se puede documentar información del proyecto de manera colaborativa.

---

## ¿Para qué se utiliza?

Se utiliza para:
- Documentar proyectos
- Explicar el funcionamiento del sistema
- Incluir teoría o manuales
- Organizar información del desarrollo

---

## Uso de la wiki en GitHub

GitHub permite crear páginas dentro del repositorio donde se puede escribir documentación usando Markdown. Estas páginas pueden ser editadas por los colaboradores del proyecto.

6) En la Wiki de su repositorio: explique con sus propias palabras cuál es la diferencia entre 
memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos 
se debe usar cada una?

La memoria estática es más simple y rápida, pero limitada. La memoria dinámica es más flexible y potente, pero requiere cuidado en su manejo para evitar errores como fugas de memoria.

## Características de la memoria estática:
Tamaño fijo (no se puede cambiar en ejecución)
Se asigna automáticamente al declarar variables
Es más rápida de acceder
Se libera automáticamente al finalizar el programa o bloque
Puede desperdiciar memoria si se declara más de la necesaria

## Características de la memoria dinámica:
Tamaño variable (se define en tiempo de ejecución)
Se gestiona manualmente con malloc y free
Permite optimizar el uso de memoria
Es más flexible que la memoria estática
Puede generar errores si no se libera correctamente
## ¿Cuándo usar cada una?
# Memoria estática:

Cuando se conoce el tamaño de los datos de antemano
En variables simples o arreglos pequeños
Cuando no se necesita flexibilidad

# Memoria dinámica:

Cuando el tamaño depende del usuario
En estructuras como listas, árboles o arreglos variables
Cuando se necesita optimizar el uso de memoria