# Guía de instrucciones: Cómo usar SQLite en Android con SpendLog como ejemplo

## ¿Para qué sirve esta guía?

Esta guía explica cómo guardar datos localmente en una app Android usando SQLite, paso a paso. Se usa SpendLog, una app de registro de gastos para pequeños negocios y trabajadores independientes, como ejemplo práctico. Antes de ver el código, es importante entender cómo el diseño de las pantallas (wireframe) determina qué tablas y columnas necesita la base de datos.

---

## Paso 1: Del wireframe al esquema

El wireframe de SpendLog tiene cuatro pantallas y cada una necesita datos concretos. El Dashboard necesita el total de gastos por categoría en el mes actual. La pantalla de Registro necesita insertar monto, categoría, descripción y fecha. El Historial necesita listar gastos y filtrarlos por categoría o fecha. La Configuración necesita leer y guardar categorías con sus límites mensuales.

De esas necesidades se desprenden dos tablas: **gastos** y **categorias**. El wireframe no es solo un dibujo de pantallas, es la fuente de verdad que define el esquema de la base de datos.

---

## Paso 2: Crear la clase de contratos

Antes de crear la base de datos, Android recomienda definir una clase de contratos que organiza los nombres de tablas y columnas como constantes. Esto evita errores tipográficos y facilita cambios futuros (Google Developers, 2026).

```java
public final class SpendLogContract {

    private SpendLogContract() {}

    public static class Gasto implements BaseColumns {
        public static final String TABLE_NAME = "gastos";
        public static final String COLUMN_MONTO = "monto";
        public static final String COLUMN_CATEGORIA_ID = "categoria_id";
        public static final String COLUMN_DESCRIPCION = "descripcion";
        public static final String COLUMN_FECHA = "fecha";
    }

    public static class Categoria implements BaseColumns {
        public static final String TABLE_NAME = "categorias";
        public static final String COLUMN_NOMBRE = "nombre";
        public static final String COLUMN_LIMITE = "limite_mensual";
    }
}
```

---

## Paso 3: Crear SQLiteOpenHelper

La clase SQLiteOpenHelper gestiona la creación y versión de la base de datos. Se extiende con dos métodos: `onCreate()` que crea las tablas la primera vez que se instala la app, y `onUpgrade()` que maneja cambios de esquema cuando se lanza una nueva versión.

```java
public class SpendLogDbHelper extends SQLiteOpenHelper {

    public static final int DATABASE_VERSION = 1;
    public static final String DATABASE_NAME = "SpendLog.db";

    private static final String SQL_CREATE_GASTOS =
        "CREATE TABLE " + Gasto.TABLE_NAME + " (" +
        Gasto._ID + " INTEGER PRIMARY KEY AUTOINCREMENT," +
        Gasto.COLUMN_MONTO + " REAL NOT NULL," +
        Gasto.COLUMN_CATEGORIA_ID + " INTEGER NOT NULL," +
        Gasto.COLUMN_DESCRIPCION + " TEXT," +
        Gasto.COLUMN_FECHA + " TEXT NOT NULL)";

    private static final String SQL_CREATE_CATEGORIAS =
        "CREATE TABLE " + Categoria.TABLE_NAME + " (" +
        Categoria._ID + " INTEGER PRIMARY KEY AUTOINCREMENT," +
        Categoria.COLUMN_NOMBRE + " TEXT NOT NULL," +
        Categoria.COLUMN_LIMITE + " REAL)";

    public SpendLogDbHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(SQL_CREATE_CATEGORIAS);
        db.execSQL(SQL_CREATE_GASTOS);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS " + Gasto.TABLE_NAME);
        db.execSQL("DROP TABLE IF EXISTS " + Categoria.TABLE_NAME);
        onCreate(db);
    }
}
```

> **Importante:** nunca llame a `getWritableDatabase()` en el hilo principal. Bloquea la interfaz de usuario. Úselo siempre en un hilo en segundo plano.

---

## Paso 4: Insertar un gasto

Cuando el usuario guarda un gasto en la pantalla de Registro, el código inserta una fila en la tabla gastos usando un objeto ContentValues con los datos del formulario.

```java
SpendLogDbHelper dbHelper = new SpendLogDbHelper(context);
SQLiteDatabase db = dbHelper.getWritableDatabase();

ContentValues values = new ContentValues();
values.put(Gasto.COLUMN_MONTO, 45000.0);
values.put(Gasto.COLUMN_CATEGORIA_ID, 1);
values.put(Gasto.COLUMN_DESCRIPCION, "Gasolina - Estación El Poblado");
values.put(Gasto.COLUMN_FECHA, "2026-07-13");

long newRowId = db.insert(Gasto.TABLE_NAME, null, values);
```

El método `insert()` devuelve el ID de la fila creada o -1 si hubo error.

---

## Paso 5: Leer gastos para el historial

La pantalla de Historial necesita listar todos los gastos ordenados por fecha descendente. El resultado llega en un objeto Cursor que se recorre fila por fila. Siempre debe cerrarse con `cursor.close()` al terminar para liberar recursos.

```java
SQLiteDatabase db = dbHelper.getReadableDatabase();

String[] projection = {
    Gasto._ID,
    Gasto.COLUMN_MONTO,
    Gasto.COLUMN_DESCRIPCION,
    Gasto.COLUMN_FECHA,
    Gasto.COLUMN_CATEGORIA_ID
};

String sortOrder = Gasto.COLUMN_FECHA + " DESC";

Cursor cursor = db.query(
    Gasto.TABLE_NAME,
    projection,
    null,
    null,
    null,
    null,
    sortOrder
);

List<String> gastos = new ArrayList<>();
while (cursor.moveToNext()) {
    double monto = cursor.getDouble(
        cursor.getColumnIndexOrThrow(Gasto.COLUMN_MONTO));
    String desc = cursor.getString(
        cursor.getColumnIndexOrThrow(Gasto.COLUMN_DESCRIPCION));
    gastos.add(desc + ": $" + monto);
}
cursor.close();
```

---

## Paso 6: Filtrar por categoría

Cuando el usuario filtra el historial por categoría, se agrega una cláusula WHERE. Los argumentos van separados de la cláusula para prevenir inyección SQL.

```java
String selection = Gasto.COLUMN_CATEGORIA_ID + " = ?";
String[] selectionArgs = { String.valueOf(categoriaId) };

Cursor cursor = db.query(
    Gasto.TABLE_NAME,
    projection,
    selection,
    selectionArgs,
    null,
    null,
    sortOrder
);
```

---

## Paso 7: Borrar un gasto

Si el usuario elimina un gasto desde el historial, se usa el método `delete()` con una cláusula WHERE que identifica la fila a eliminar.

```java
String selection = Gasto._ID + " = ?";
String[] selectionArgs = { String.valueOf(gastoId) };
int deletedRows = db.delete(Gasto.TABLE_NAME, selection, selectionArgs);
```

> **Nota sobre forensía digital:** borrar un registro desde la interfaz no elimina necesariamente el dato del archivo SQLite en el dispositivo. Moreno, Leguías y Vargas Lombardo documentan que los archivos de bases de datos Android son artefactos recuperables en un análisis forense, incluso después de que el usuario crea haberlos eliminado (Moreno et al., s.f.). Como desarrollador, hay que tenerlo en cuenta al diseñar la política de privacidad de la app.

---

## Paso 8: Cerrar la conexión

La conexión a la base de datos debe cerrarse cuando la Activity se destruye, para evitar fugas de memoria.

```java
@Override
protected void onDestroy() {
    dbHelper.close();
    super.onDestroy();
}
```

---

## Referencias

Google Developers. (2026, 26 de mayo). *Cómo guardar datos con SQLite*. Android Developers. https://developer.android.com/training/data-storage/sqlite?hl=es-419

Moreno, J., Leguías, I., & Vargas Lombardo, M. (s.f.). *Revisión sobre la forensía digital en dispositivos móvil con sistemas operativos Android*. Revista I+D Tecnológico, Universidad Tecnológica de Panamá. https://revistas.utp.ac.pa/index.php/id-tecnologico/article/view/2076/3557