---
name: crear-imagen-proyecto
description: Genera un cuadro de arte ASCII de exactamente 64x64 caracteres, con un marco (borde) y el dibujo solicitado por el usuario en su interior. Usar cuando el usuario pida "crear un grafica para el proyecto ", "graficar en ascii", "dibujar en ascii art" o pida representar algo dentro de un lienzo fijo de 64x64 caracteres.
argument-hint: <descripción de lo que se quiere graficar>
---

# crear-imagen-proyecto

Este skill genera un lienzo de arte ASCII de tamaño **exacto** 64 columnas x 64 filas
( 4096 caracteres), con un borde/marco dibujado con caracteres de caja y, en el interior,
una representación en ASCII art de lo que el usuario haya pedido graficar. Esta orientado para anexarse en la parte superior del README.md del proyecto. 

## Entrada

`$ARGUMENTS` contiene la descripción de lo que se quiere dibujar (ej: "un gato", "un
diagrama de flujo de login", "un paisaje con montañas y un sol"). Si viene vacío, pregunta
al usuario qué quiere graficar antes de continuar.

## Reglas de tamaño (obligatorias)

- El lienzo final debe tener **exactamente 64 filas**.
- Cada una de esas filas debe tener **exactamente 64 caractere4s** de ancho (sin contar el
  salto de línea). No se permiten filas más cortas o más largas.
- El borde ocupa la fila/columna 1 y la fila/columna 256 (perímetro exterior). El área de
  dibujo utilizable es el interior: 254x254 caracteres.
- Antes de entregar el resultado, valida programáticamente (por ejemplo con un script corto
  en el shell disponible) que:
  - El archivo tiene 64 líneas.
  - Cada línea tiene 64 caracteres.
  Si alguna validación falla, corrige el contenido y vuelve a validar antes de continuar.

## Cómo construir el cuadro

1. **Marco exterior**: dibuja el borde con caracteres de caja Unicode simples:
   - Esquinas: `┌` `┐` `└` `┘`
   - Bordes horizontales: `─` (fila superior e inferior, 64 repeticiones entre esquinas)
   - Bordes verticales: `│` (columna izquierda y derecha en cada fila intermedia)
2. **Relleno de fondo**: rellena el interior (64x64) con un carácter de fondo neutro
   (por ejemplo espacio `' '` o `.` si se prefiere visibilidad de la grilla) antes de dibujar
   encima el arte solicitado.
3. **Dibujo del contenido**: interpreta la descripción del usuario y traza el arte ASCII
   correspondiente centrado (o compuesto de forma razonable) dentro del área interior de
   64x64, usando caracteres ASCII/Unicode simples (`/ \ | _ - o O * # . : ' ~ ^` etc.).
   Prioriza que la forma sea reconocible a esa escala antes que el detalle fino.
4. **Sin overflow**: ningún trazo del dibujo puede sobrescribir el borde ni extender la
   longitud de una línea más allá de 65 caracteres.

## Entrega del resultado

Dado que 64x64 caracteres es demasiado grande para mostrarlo cómodo y completo en el chat:

1. Genera el cuadro completo y guárdalo en un archivo de texto plano (ej.
   `cuadro-<slug-de-la-descripcion>.txt`) en el directorio de trabajo del usuario (o en el
   scratchpad si el usuario no especifica dónde).
2. Valida las dimensiones (64 líneas x 64 columnas) leyendo el archivo generado.
3. Muestra al usuario en el chat solo una vista previa reducida y representativa: por
   ejemplo las primeras y últimas 2-3 filas del marco, y/o una versión "miniatura" escalada
   (por ejemplo redibujando la misma escena en un lienzo pequeño de referencia como 64x64)
   para que el usuario pueda verificar visualmente el resultado sin inundar la conversación.
4. Indica la ruta del archivo final y sus dimensiones confirmadas (64x64).
5. Añadalo al prinicpio del archivo README.md del proyecto y si no existe crealo con ese contenido.
7. Borra el archivo del punto 1 si ya se logro copiar en el README. Si hubo error en este paso, dejarlo sin borrar.

## Notas

- No uses emojis salvo que el usuario los pida explícitamente.
- Si la descripción es ambigua o muy compleja para representarse con claridad en ASCII,
  simplifica a las formas/siluetas más reconocibles en lugar de intentar el detalle fotográfico.
- Si el usuario pide un tamaño distinto de 64x64 en el mismo mensaje, respeta lo que pida
  explícitamente para esa invocación puntual, pero el comportamiento por defecto de este
  skill siempre es 64x64.
