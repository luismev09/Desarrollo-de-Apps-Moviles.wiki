
## La aplicación

SpendLog es una aplicación Android nativa de registro de gastos para pequeños negocios y trabajadores independientes en Colombia. Funciona completamente sin conexión a internet al todo guardarse en el dispositivo mediante SQLite. Por otro lado, el usuario no necesita cuenta ni suscripción para usarla.

---

## Lo que construí a lo largo del término

El proyecto arrancó como un borrador con una idea y cuatro pantallas "dibujadas". En el módulo 8 es una aplicación funcional instalada en un teléfono físico, con base de datos, gráficos, ubicación, sonido y decenas de casos de borde corregidos. El camino entre los dos puntos es lo que más me llevo del curso.

Al principio pensé que lo más difícil de construir una app era escribir el código. Después de este proceso sé que lo más difícil es tomar las decisiones correctas antes de escribirlo. El wireframe del módulo 3 no era un dibujo bonito para entregar, sino más como un "contrato" con el código que venía. Cada pantalla que dibujé ahí condicionó qué tablas necesitaba, qué consultas haría y qué flujo de navegación tendría que resolver. Cuando llegué al punto de implementar, la mayoría de las decisiones ya estaban tomadas.

Lo mismo con la base de datos. Definir en el módulo 5 que la fecha se guardaría como texto en formato año-mes-día pareció un detalle menor. En la implementación resultó que ese formato ordena cronológicamente con un `ORDER BY` de texto sin ninguna conversión, y que filtrar por mes es simplemente un `LIKE '2026-08%'`. Diseñar bien el esquema es más valioso que cualquier truco de código.

---

## Los componentes del curso aplicados a SpendLog

El curso exige seis componentes y los seis quedaron integrados como funciones reales de la aplicación, no como adornos.

**Botones.** El formulario de registro tiene botón de guardar, de adjuntar ubicación y de fecha. La configuración tiene el de agregar categoría. El historial tiene el de exportar y el de borrar en cada fila. El dashboard tiene el botón flotante que lleva directamente al registro.

**Imágenes.** Los íconos de las cinco categorías semilla son drawables vectoriales mostrados en ImageView. Un vector se ve idéntico en cualquier dispositivo; los emojis que tenía antes dependían de la fuente de cada fabricante.

**Canvas.** El dashboard tiene un gráfico de barras horizontales dibujado en una vista propia que hereda de View y dibuja en `onDraw` con `canvas.drawRect` y `canvas.drawText`. No se usó ninguna librería de gráficos.

**Sonido.** Guardar un gasto reproduce un tono corto guardado en `res/raw`. El reproductor se libera en `onCompletion` para no filtrar memoria. Los errores de validación no suenan.

**Arreglos.** La aplicación usa `List`, `List` y `Map` para construir el gráfico, cargar el spinner y gestionar los filtros.

**Sensores.** La pantalla de registro tiene un control para adjuntar la ubicación actual al gasto. Usa `LocationManager`, la clase de ubicación nativa de Android, sin dependencias externas. El permiso se pide en el momento en que el usuario toca el botón, y negarlo no bloquea nada: el formulario sigue funcionando y el gasto se guarda sin coordenadas.

---

## Lo que aprendí en cada módulo

**Módulo 1.** Que empezar por el problema y no por la tecnología marca toda la diferencia. SpendLog existe porque hay un problema real, no porque quería aprender SQLite.

**Módulo 2.** El ciclo de vida de Android es más delicado de lo que parece. Girar la pantalla recrea la Activity entera, y si no guardas el estado explícitamente, el usuario pierde lo que estaba haciendo.

**Módulo 3.** El wireframe es una gran herramienta de trabajo. Diseñar bien la navegación antes de tocar el código evitó refactorizaciones costosas más adelante.

**Módulo 4.** Material Design resuelve problemas que yo no habría visto: por qué los chips no se pueden leer en ciertos fondos, por qué los botones tienen tamaño mínimo, por qué el contraste importa. Seguir las guías no es falta de creatividad sino entender cómo funciona el sistema.

**Módulo 5.** SQLite es más poderoso de lo que parece. Filtrar, agrupar y ordenar dentro de la consulta es siempre mejor que traer filas a Java y procesarlas ahí. Y el principio de Locard que vimos en el artículo forense me hizo entender que los datos que guarda una app no desaparecen solos.

**Módulo 6.** Que el código compile no significa que funcione bien. La segunda ronda de pruebas buscando activamente errores encontró más fallas que toda la primera ronda. El bug más grave de la app, que el separador de miles colombiano hacía que cincuenta mil (colombiano colocaría "50.000" y no 50000) se guardara como cincuenta, solo apareció cuando intenté usar la app como si fuera un usuario real.

**Módulo 7.** Que la geolocalización no es solo para mapas. Integrar el GPS sin librerías externas obliga a entender cómo funciona el sistema por dentro, que es exactamente lo que el curso busca.

**Módulo 8.** Que una aplicación no termina cuando compila. La prueba en el Note 9 encontró un problema de comportamiento visible que no salió en el emulador y que cualquier usuario habría notado al primer minuto. Probar en hardware real no es un paso opcional.

---

## Una decisión que haría diferente

Habría empezado a probar en un teléfono físico desde el módulo 6. El emulador es suficiente para la mayoría de las cosas, pero el diálogo de permisos de Android 10 es distinto, el teclado físico se comporta diferente y el rendimiento es otro. Varias cosas que di por buenas en el emulador resultaron necesitar ajuste cuando las vi en el Note 9.

---

## Recursos del proyecto

- Código fuente: https://github.com/luismev09/Desarrollo-de-Apps-Moviles
- README con changelog completo: https://github.com/luismev09/Desarrollo-de-Apps-Moviles/blob/main/README.md
- Wireframe (módulo 3): https://github.com/luismev09/Desarrollo-de-Apps-Moviles/wiki/Módulo-3.-Wireframe-SpendLog
- Guía SQLite (módulo 5): https://github.com/luismev09/Desarrollo-de-Apps-Moviles/wiki/M5-Guía-de-instrucciones:-Cómo-usar-SQLite-en-Android-con-SpendLog-como-ejemplo
- Descarga del APK: https://github.com/luismev09/Desarrollo-de-Apps-Moviles/releases/latest