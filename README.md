# Excepciones en Python

## Introducción

Las **excepciones** son eventos que ocurren durante la ejecución de un programa que interrumpen el flujo normal de instrucciones. En Python, cuando algo sale mal, el intérprete genera una excepción que podemos capturar y manejar de manera controlada, evitando que el programa se bloquee o termine abruptamente.

### ¿Qué son las excepciones?

Una excepción es un objeto que representa un error o situación excepcional. Cuando Python encuentra un problema (como dividir por cero, acceder a un índice que no existe, o intentar abrir un archivo que no existe), crea una excepción. Si no manejamos esta excepción, el programa se detiene y muestra un mensaje de error.

---

## Diferencia entre `except`, `else` y `finally`

### 1. **EXCEPT** - Capturando excepciones

```python
try:
    # Código que puede generar una excepción
    resultado = 10 / 0
except ZeroDivisionError:
    # Se ejecuta si ocurre una excepción de división por cero
    print("Error: No se puede dividir por cero")
```

El bloque `except` captura excepciones específicas y permite ejecutar código para manejar el error. Puedes tener múltiples bloques `except` para diferentes tipos de errores.

![Excepciones específicas](images/excepciones_especificas.png)

![División por cero](images/division_cero.png)

### 2. **ELSE** - Ejecutándose cuando NO hay excepciones

```python
try:
    resultado = 10 / 2
except ZeroDivisionError:
    print("Error: No se puede dividir por cero")
else:
    # Se ejecuta SOLO si no ocurrió ninguna excepción
    print(f"El resultado es: {resultado}")
```

El bloque `else` se ejecuta únicamente cuando el bloque `try` **no genera ninguna excepción**. Es útil para código que depende del éxito de la operación anterior.

![Cláusula else](images/clausula_else.png)

![Práctica con else](images/practica_else.png)

### 3. **FINALLY** - Limpieza garantizada

```python
try:
    archivo = open("datos.txt", "r")
    contenido = archivo.read()
except FileNotFoundError:
    print("Error: Archivo no encontrado")
finally:
    # Se ejecuta SIEMPRE, haya excepción o no
    if 'archivo' in locals():
        archivo.close()
```

El bloque `finally` se ejecuta **siempre**, sin importar si ocurrió una excepción o no. Es perfecto para tareas de limpieza como cerrar archivos, liberar recursos, o desconectar bases de datos.

![Cláusula finally](images/clausula_finally.png)

### 4. **Combinación de los tres**

```python
try:
    numero = int(input("Ingresa un número: "))
    resultado = 100 / numero
except ValueError:
    print("Error: Debes ingresar un número válido")
except ZeroDivisionError:
    print("Error: No se puede dividir por cero")
else:
    print(f"El resultado es: {resultado}")
finally:
    print("Operación completada")
```

![Combinación except, else y finally](images/com_else_finally.png)

---

## Jerarquía de Excepciones

Python tiene una jerarquía de excepciones predefinidas:

![Jerarquía de excepciones](images/jerarquia.png)

### Ejemplos de excepciones comunes:

| Excepción | Descripción | Ejemplo |
|-----------|-------------|---------|
| `ZeroDivisionError` | División por cero | `10 / 0` |
| `NameError` | Variable no definida | `print(variable_inexistente)` |
| `TypeError` | Tipo de dato incorrecto | `"5" + 5` |
| `IndexError` | Índice fuera de rango | `lista[100]` |
| `KeyError` | Clave no existe en diccionario | `dict['clave_inexistente']` |
| `FileNotFoundError` | Archivo no existe | `open('archivo_inexistente.txt')` |
| `ValueError` | Valor inválido | `int("abc")` |

![AttributeError](images/atribute_error.png)

![IndexError](images/index_error.png)

![KeyError](images/key_error.png)

![ModuleNotFoundError](images/module_not_found.png)

![ImportError](images/import_error.png)

![OverflowError](images/overflow_error.png)

---

## Ejecución del Reto

A continuación se muestran capturas de pantalla de la ejecución del reto:
![Orden de ejecución](images/reto.png)


### Orden de ejecución
![Orden de ejecución](images/orden_ejecucion.png)

### Identificación de tipos de error
![Identificación](images/identificacion.png)

### Procesamiento de archivos
![Procesar archivo](images/procesar_archivo.png)

### Información de la excepción
![Información de la excepción](images/informacion_excepcion.png)

### Obtener edad con validación
![Obtener edad](images/obtener_edad.png)

### File not found
![File not found](images/file_not_found.png)

### Buena práctica
![Buena práctica](images/buena_practica.png)

### Documentación
![Documentación](images/documentacion.png)

### Estados imposibles
![Estados imposibles](images/estados_imposibles.png)

### Combinación de excepciones
![Combinación de excepciones](images/combinacion_exepciones.png)

---

## Reflexión Personal: Importancia del Manejo de Errores

### ¿Por qué es importante?

El manejo adecuado de errores es **fundamental** en el desarrollo de software profesional por varias razones:

1. **Robustez y Confiabilidad**: Un programa que no maneja errores es frágil. Puede colapsarse inesperadamente ante situaciones imprevistas. Con el manejo de excepciones, el programa puede continuar funcionando o fallar de manera controlada.

2. **Experiencia del Usuario**: En lugar de mostrar un error críptico que confunde al usuario, podemos capturar la excepción y mostrar un mensaje claro y útil que le indique qué hacer.

3. **Debugging**: Cuando capturamos y registramos excepciones, obtenemos información valiosa sobre qué salió mal, dónde ocurrió y en qué contexto. Esto facilita enormemente la identificación y corrección de bugs.

4. **Prevención de Corrupción de Datos**: Sin manejo de errores, operaciones a mitad de camino podrían dejar datos en estado inconsistente. Con `try-finally`, podemos garantizar la limpieza de recursos incluso si algo falla.

5. **Mantenibilidad**: Un código que anticipa y maneja errores es más fácil de entender y mantener. Otros desarrolladores (o nosotros mismos en el futuro) sabremos qué puede salir mal y cómo se maneja.

6. **Seguridad**: El manejo apropiado de excepciones evita que información sensible se exponga en mensajes de error, protegiendo la seguridad de la aplicación.

### Conclusión

El manejo de excepciones no es un "extra" o una característica avanzada, es una **parte esencial** de escribir código profesional. Python nos proporciona herramientas poderosas (`try`, `except`, `else`, `finally`) para manejar errores de manera elegante y efectiva. Usarlas correctamente es la diferencia entre un programa que funciona "a veces" y uno en el que podemos confiar.

---

**Autor**: Ivan F  
**Fecha**: 2026  
**Tema**: Manejo de Excepciones en Python
