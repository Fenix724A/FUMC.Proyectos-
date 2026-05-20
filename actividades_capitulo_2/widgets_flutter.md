````md
# Investigación de widgets fundamentales en Flutter

**Nombre del estudiante:**  
**Curso:**  
**Fecha:**  

---

# 1. Container

## Descripción
El widget `Container` se utiliza para almacenar y organizar otros widgets dentro de Flutter. Permite modificar tamaño, color, márgenes, bordes y alineación. Es uno de los widgets más usados para diseñar interfaces.

## Ejemplo de código

```dart
Container(
  width: 200,
  height: 100,
  color: Colors.blue,
  child: Center(
    child: Text("Hola Flutter"),
  ),
)
````

## Explicación del ejemplo

El ejemplo crea un contenedor azul de 200 píxeles de ancho y 100 de alto. Dentro del contenedor aparece un texto centrado.

## Personalización

Algunas propiedades importantes son:

* color
* width
* height
* padding
* margin
* alignment
* child

## Ejemplo con personalización

```dart
Container(
  width: 250,
  height: 120,
  padding: EdgeInsets.all(10),
  margin: EdgeInsets.all(15),
  color: Colors.black,
  child: Text(
    "Container personalizado",
    style: TextStyle(color: Colors.white),
  ),
)
```

## Conclusión breve

El widget `Container` es importante porque ayuda a organizar y dar estilo a los elementos de la interfaz en Flutter.

---

# 2. Text

## Descripción

El widget `Text` se utiliza para mostrar texto en pantalla. Permite cambiar tamaño, color, fuente y alineación.

## Ejemplo de código

```dart
Text(
  "Bienvenido a Flutter",
)
```

## Explicación del ejemplo

El widget muestra un texto simple en la pantalla de la aplicación.

## Personalización

* style
* textAlign
* maxLines
* overflow

## Ejemplo con personalización

```dart
Text(
  "Texto personalizado",
  textAlign: TextAlign.center,
  style: TextStyle(
    color: Colors.red,
    fontSize: 24,
    fontWeight: FontWeight.bold,
  ),
)
```

## Conclusión breve

El widget `Text` es fundamental porque permite mostrar información al usuario de manera clara y personalizada.

---

# 3. Image

## Descripción

El widget `Image` permite mostrar imágenes desde archivos, internet o recursos internos de la aplicación.

## Ejemplo de código

```dart
Image.network(
  'https://flutter.dev/images/flutter-logo-sharing.png',
)
```

## Explicación del ejemplo

El código muestra una imagen obtenida desde internet usando una URL.

## Personalización

* width
* height
* fit
* color

## Ejemplo con personalización

```dart
Image.network(
  'https://flutter.dev/images/flutter-logo-sharing.png',
  width: 200,
  height: 200,
  fit: BoxFit.cover,
)
```

## Conclusión breve

El widget `Image` es importante porque mejora el diseño visual y la experiencia del usuario.

---

# 4. ElevatedButton

## Descripción

El widget `ElevatedButton` se utiliza para crear botones con relieve que permiten ejecutar acciones cuando el usuario los presiona.

## Ejemplo de código

```dart
ElevatedButton(
  onPressed: () {
    print("Botón presionado");
  },
  child: Text("Presionar"),
)
```

## Explicación del ejemplo

El botón muestra el texto “Presionar” y ejecuta una acción al hacer clic.

## Personalización

* style
* child
* onPressed

## Ejemplo con personalización

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(
    backgroundColor: Colors.green,
    padding: EdgeInsets.all(20),
  ),
  onPressed: () {},
  child: Text("Botón personalizado"),
)
```

## Conclusión breve

El widget `ElevatedButton` permite crear interacciones entre el usuario y la aplicación.

---

# 5. TextField

## Descripción

El widget `TextField` permite al usuario ingresar texto dentro de la aplicación.

## Ejemplo de código

```dart
TextField(
  decoration: InputDecoration(
    labelText: "Ingrese su nombre",
  ),
)
```

## Explicación del ejemplo

El ejemplo muestra un campo de texto donde el usuario puede escribir su nombre.

## Personalización

* decoration
* keyboardType
* obscureText
* maxLength

## Ejemplo con personalización

```dart
TextField(
  maxLength: 20,
  decoration: InputDecoration(
    labelText: "Usuario",
    border: OutlineInputBorder(),
  ),
)
```

## Conclusión breve

El widget `TextField` es esencial porque permite la entrada de datos del usuario dentro de la aplicación.

---

```
```
