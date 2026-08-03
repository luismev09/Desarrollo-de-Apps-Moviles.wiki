## 1. Descripción del Proyecto

SpendLog es una aplicación móvil nativa para Android pensada para pequeños negocios, trabajadores independientes y emprendedores que necesitan registrar sus gastos operativos sin depender de internet, suscripciones de pago ni conocimientos contables. Todo funciona de manera local en el dispositivo mediante SQLite, lo que garantiza privacidad, velocidad y disponibilidad permanente. La propuesta no busca competir con plataformas empresariales complejas, sino resolver un problema concreto y cotidiano, la falta de visibilidad financiera en negocios de pequeña escala.

El mercado global de software de gestión de gastos está proyectado para crecer de 7.64 mil millones de dólares en 2024 a 16.48 mil millones en 2032 (Revill, 2026). Paradójicamente, ese crecimiento está concentrado en soluciones para medianas y grandes empresas. SpendLog apunta al segmento que estas plataformas dejan sin atender.

---

## 2. Exposición del Problema

En mi país, Colombia, y en gran parte de América Latina, la mayoría de los pequeños negocios no llevan registro sistemático de sus gastos. Esa ausencia impide tomar decisiones informadas sobre precios, rentabilidad y flujo de caja. Según Kumar (2026), los negocios que hacen seguimiento de sus gastos tienen un 40% más de probabilidad de ahorrar dinero que aquellos que no lo hacen. La diferencia no está en el conocimiento financiero sino en tener la herramienta correcta a la mano.

Las aplicaciones existentes requieren conectividad constante, registro de tarjetas bancarias o flujos de aprobación corporativa que no corresponden a la realidad de un negocio unipersonal. SpendLog resuelve esto siendo completamente local, sin configuraciones complejas y con un flujo de registro que no toma más de diez segundos.

---

## 3. Plataforma

La aplicación fue desarrollada exclusivamente para Android, usando Android Studio como entorno de desarrollo integrado y Java como lenguaje de programación principal, de acuerdo con los objetivos del curso y el libro de texto de Montero Miguel (2014). La base de datos es SQLite gestionada con SQLiteOpenHelper nativo de Android. La compatibilidad objetivo es Android 8.0 (API 26) en adelante, cubriendo la mayoría de dispositivos activos en el mercado. No se usaron APIs externas de pago, servicios en la nube ni librerías de terceros que requieran conexión a internet para las funciones principales.

---

## 4. Interfaz de Usuario e Interfaz de Administrador

La aplicación está orientada a un usuario único por dispositivo, así que no hay distinción entre roles. La interfaz se organiza en cuatro pantallas principales: tres de ellas accesibles desde un BottomNavigationView de tres pestañas, y la de registro desde el botón flotante del dashboard. La pantalla principal muestra el total del mes desglosado por categoría con indicadores de progreso frente a los límites definidos. La pantalla de registro permite ingresar un gasto con monto, categoría, descripción y fecha. El historial lista los gastos del mes visible con filtros por categoría y flechas para navegar entre meses. La configuración permite crear categorías personalizadas y asignarles límites de gasto. El diseño sigue los lineamientos de Material Design de Android, priorizando la menor cantidad posible de pasos entre pantallas.

---

## 5. Funcionalidad

SpendLog incluye cinco funcionalidades centrales. El registro de gastos permite ingresar monto, categoría, descripción y fecha, almacenando todo localmente en SQLite. La categorización personalizada permite que el usuario defina sus propias categorías según su tipo de negocio, como transporte, insumos o arriendo. El sistema de alertas avisa visualmente en el dashboard cuando el gasto acumulado en una categoría supera el límite definido, sin notificaciones push ni servicios externos. El resumen exportable permite compartir un reporte del período directamente por SMS o correo electrónico usando intents nativos de Android. El historial filtrable permite revisar gastos mes a mes con totales calculados automáticamente.

---

## 7. Diseño (Wireframes / Esquemas de Página)

El dashboard muestra un encabezado verde con el total del mes y, debajo, dos tarjetas de resumen en paralelo que muestran el presupuesto total y el disponible. Una tercera tarjeta contiene la lista de categorías activas, con una barra de progreso y el monto gastado por cada una. Un botón flotante (FAB) en la esquina inferior derecha da acceso directo al registro de nuevo gasto. La pantalla de registro tiene campos para monto, descripción, un spinner para la categoría y un DatePicker para la fecha. El historial usa un RecyclerView en orden cronológico descendente con chips de filtro por categoría y flechas para navegar entre meses. La pantalla de configuración muestra una lista editable de categorías con su límite mensual y un interruptor para activar o desactivar las alertas. Los wireframes están publicados en la wiki del repositorio: https://github.com/luismev09/Desarrollo-de-Apps-Moviles/wiki

---

## 8. Registro de Cambios del Proyecto

Esta sección documenta la evolución de SpendLog desde el borrador inicial hasta el estado actual de la implementación. El código está publicado en https://github.com/luismev09/Desarrollo-de-Apps-Moviles

### 8.1 Cambios pasados

**Módulo 1. Definición del alcance.** Se entregó el borrador que constituye las secciones anteriores de este documento. Quedaron fijados el problema que la aplicación resuelve, el usuario objetivo, la plataforma y las cuatro pantallas que tendría. La decisión más importante de esta etapa fue que la aplicación funcionaría completamente sin conexión a internet, porque el usuario al que apunta opera con frecuencia en zonas de conectividad intermitente o costosa. Esa decisión condicionó todo el diseño posterior.

**Módulo 2. Ciclo de vida e intents.** Se definió el manejo del ciclo de vida de las Activities, en particular el comportamiento al girar la pantalla. Se estableció el uso de intents con banderas de control de pila para la navegación entre pantallas, de modo que la barra inferior no acumule instancias duplicadas al navegar entre pestañas.

**Módulo 3. Diseño de la interfaz.** Se elaboró y publicó en la wiki del repositorio el wireframe de las cuatro pantallas en formato de dispositivo Android. Se definió la paleta de colores alrededor del verde oscuro, se resolvió la navegación principal con un BottomNavigationView de tres pestañas y se ubicó el botón flotante de nuevo gasto directamente en el dashboard. Esa decisión no fue estética: el uso más frecuente de la aplicación es registrar un gasto en el momento en que ocurre, de modo que el camino hacia el formulario tenía que ser de un solo toque.

**Módulo 4. Material Design.** Se aplicaron los componentes de Material Design al diseño de las cuatro pantallas: CardView para las tarjetas de resumen y la tarjeta de categorías, FloatingActionButton para el acceso rápido al registro, Chip para los filtros del historial, SwitchMaterial para el interruptor de alertas en la configuración, y ConstraintLayout en el dashboard para distribuir las tarjetas de presupuesto sin necesidad de pesos en LinearLayout anidados.

**Módulo 5. Base de datos y preferencias.** Se definió el esquema con dos tablas, una para gastos y otra para categorías, y se publicó en la wiki una guía de instrucciones sobre el uso de SQLite en Android. Se fijó la arquitectura de la aplicación en Activity más SQLiteOpenHelper más Adapter. Se estableció también el uso de SharedPreferences para persistir la preferencia del interruptor de alertas, que el dashboard consulta antes de mostrar el banner de límite superado.

### 8.2 Cambios actuales

**Módulo 6. SMS y correo.** En este módulo el diseño pasó a ser código funcional. La aplicación compila sin errores, funciona de punta a punta y fue probada en un emulador con Android 16 (API 36).

**Lo que quedó implementado.** La clase DatabaseHelper gestiona las dos tablas del esquema con sus cinco categorías iniciales y once métodos de consulta y escritura. Las cuatro pantallas están construidas con sus respectivos layouts en XML, incluyendo un layout alternativo para el historial en orientación horizontal, donde el encabezado y el pie se compactan para que el RecyclerView tenga espacio visible. La exportación del resumen funciona mediante un Intent nativo de Android que abre el selector del sistema y permite enviar por SMS, correo o mensajería sin declarar ningún permiso adicional. Las preferencias del usuario se guardan con SharedPreferences.

**Decisiones técnicas tomadas durante la construcción.** La exportación del resumen usa Intent.ACTION_SEND en lugar de la clase SmsManager. Enviar mensajes directamente en segundo plano exigiría el permiso SEND_SMS, que Google Play restringe. Con el intent nativo el usuario elige la aplicación de destino y conserva el control de lo que se comparte. La aplicación no declara ningún permiso.

La fecha se guarda como texto en formato año, mes y día separados por guiones. Ese formato tiene la propiedad de ordenar igual como cadena de texto que como fecha, así que las consultas pueden filtrar por mes y ordenar cronológicamente sin conversiones intermedias.

Para el nivel de API objetivo se eligió la versión 36, porque desde el 31 de agosto de 2026 Google Play no acepta envíos nuevos por debajo de ese nivel, y la aplicación se publica en el módulo 8.

**Ajuste respecto al borrador.** El borrador original decía que el historial listaría todos los gastos con filtros por categoría y rango de fechas. Al implementarlo apareció una contradicción con el wireframe aprobado, donde el encabezado muestra el mes en curso y la tarjeta del pie dice total de este mes. Se resolvió a favor del wireframe: el historial muestra un mes a la vez, con flechas para navegar entre meses, y los filtros por categoría operan dentro del mes visible. Los gastos de meses anteriores siguen guardados y accesibles navegando hacia atrás.

**Problemas encontrados y corregidos durante las pruebas.** Después de verificar el flujo normal se hizo una segunda ronda buscando activamente errores. Tocar el botón de guardar varias veces seguidas registraba el mismo gasto más de una vez; se corrigió desactivando el botón inmediatamente después de que la validación pasa. Al girar el teléfono, la fecha seleccionada volvía a la de hoy mientras el monto y la descripción sí se conservaban; hubo que guardarla y restaurarla explícitamente al recrearse la pantalla. Los chips de filtro inactivos del historial resultaron ser invisibles por un problema de contraste con Material Design; solo se detectó al revisar una captura de imagen, no leyendo el código. Con el nivel de API 36, el reloj del sistema quedaba encima del título en las cuatro pantallas; hubo que aplicar los márgenes del sistema directamente al encabezado y no a la raíz del layout.

### 8.3 Cambios futuros

**Módulo 7.** Los temas de ese módulo son mapas, ubicación y consumo de servicios web. Los servicios web no encajan en SpendLog porque la aplicación es deliberadamente offline y consumir APIs externas contradiría su propuesta de valor. La alternativa que sí encaja es el uso del GPS para geoetiquetar los gastos, que funciona sin conexión a internet y responde a una pregunta útil: dónde se hizo cada gasto. Esa funcionalidad queda como candidata principal para ese módulo.

**Módulo 8.** Corresponden los servicios en segundo plano y la publicación en Google Play. Está pendiente probar la aplicación en un dispositivo físico real, que es lo que exige la demostración final del curso, preparar las capturas de pantalla para la ficha de la tienda y definir el ícono definitivo de la aplicación.

**Limitaciones conocidas.** El interruptor de alertas anuncia notificar al superar el 80% del límite, pero la implementación actual solo avisa cuando el gasto supera el límite completo; queda pendiente implementar el umbral intermedio o ajustar el texto de la pantalla. La aplicación no permite editar un gasto registrado; si el monto o la descripción son incorrectos, hay que borrar el registro y volver a crearlo. Girar la pantalla con un diálogo abierto lo cierra. La aplicación no permite eliminar categorías, y antes de agregar esa función habría que definir qué ocurre con los gastos que ya apuntan a la categoría eliminada. El esquema de la base de datos no declara claves foráneas explícitas; la integridad referencial entre gastos y categorías se mantiene por convención en el código. La versión actual de onUpgrade elimina las tablas antes de recrearlas, lo que significa que un cambio de esquema futuro borraría los datos existentes del usuario. Toda la verificación se hizo de forma manual sobre el emulador, sin pruebas automatizadas.

---

## Referencias

Kumar, M. (2026, 8 de junio). *15 must-have features of expense tracking apps that will make it successful*. RipenApps. https://ripenapps.com/blog/expense-tracking-app-features/

Montero Miguel, R. (2014). *Desarrollo de aplicaciones para Android*. RA-MA Editorial.

Revill, L. (2026). *Best expense tracking apps for small businesses in 2026*. Expensify. https://use.expensify.com/resource-center/guides/best-business-expense-tracking-app