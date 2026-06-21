# Sistema de Gestión de Restaurante
**Asignatura:** Programación Orientada a Objetos – Semana 4  
**Estudiante:** Mario Santi  
**Fecha:** 21 de junio de 2026

---

## 📌 Descripción del sistema
Sistema básico desarrollado en Python que permite registrar y visualizar **productos** (platos, bebidas) y **clientes** de un restaurante. Se aplica Programación Orientada a Objetos, organizado en módulos para separar responsabilidades, cumpliendo con los requisitos académicos de la actividad. No incluye menú interactivo; su propósito es demostrar estructura, importaciones y uso de clases.

---

## 📁 Estructura del proyecto
restaurante_app/├── modelos/│ ├── producto.py # → Clase Producto: atributos y representación│ └── cliente.py # → Clase Cliente: atributos y métodos├── servicios/│ └── restaurante.py # → Clase Restaurante: gestiona agregar y mostrar└── main.py # → Archivo principal: crea objetos y ejecutaREADME.md # → Documentación del proyecto
plaintext

### Responsabilidades:
- **modelos/**: Definen las entidades del negocio con sus datos y comportamiento.
- **servicios/**: Contiene la lógica que administra los datos del sistema.
- **main.py**: Punto de entrada, conecta todo y muestra resultados.

---

## ⚙️ Requisitos cumplidos
✅ Estructura de carpetas obligatoria  
✅ Clases con constructor `__init__`  
✅ Método especial `__str__()` implementado  
✅ Importaciones correctas entre archivos  
✅ Creación de objetos desde `main.py`  
✅ Métodos para agregar y mostrar información  
✅ Comentarios explicativos en el código  
✅ Código funcional sin errores

---

Reflexión: Importancia de modularizar el software
Modularizar significa dividir el programa en archivos pequeños, cada uno con una sola función. Esto es fundamental porque:

1. **Facilita el mantenimiento**: Si hay un error, solo modificas el archivo correspondiente.
2. **Organización**: El código es más fácil de leer y entender.
3. **Reutilización**: Las clases creadas se pueden usar en otros proyectos.
4. **Escalabilidad**: Es más fácil agregar nuevas funciones sin desordenar lo que ya funciona.

La separación de responsabilidades es una buena práctica que hace que el software sea profesional, limpio y fácil de mejorar.

---

## 🚀 Ejecución
Para ejecutar:
```bash
python main.py
Verás en consola la lista de productos y clientes registrados.
plaintext

---

## ✅ Resultado final al ejecutar
=== PRODUCTOS REGISTRADOS ===Parrillada cuarto de pollo - Plato a la carta - $25.00Mora - Bebida - $3.00=== CLIENTES REGISTRADOS ===Nombre: Mario Santi | Correo: johnmena@correo.com