# Procesador-de-Ventas-JSON
Este programa es una herramienta de análisis de datos diseñada para procesar archivos de texto que contienen registros de ventas en formato JSON. Permite obtener métricas clave tanto a nivel global como por cliente individual.

🚀 Funcionalidades
Cálculo del Monto Total: Suma automáticamente todas las transacciones registradas en el archivo.

Estadísticas por Cliente: Genera un resumen detallado que incluye:

Cantidad total de compras realizadas por cada cliente.

Suma total del dinero gastado por cliente.

Manejo de Errores: Incluye bloques try-except para garantizar que el programa no se detenga si una línea del archivo contiene un formato JSON inválido.

📁 Estructura del Proyecto
main.py: Punto de entrada del programa. Coordina la lectura y la visualización de los resultados.

calculos.py: Módulo con la lógica de procesamiento (funciones para cálculos y estadísticas).

datos.txt: Archivo fuente con los datos. Debe seguir el formato de texto plano con la etiqueta Data Recibida:  seguida del JSON.

⚙️ Cómo ejecutar
Asegúrate de tener instalado Python 3.x.

Coloca tu archivo datos.txt en la carpeta raíz del proyecto.

Ejecuta el programa desde la terminal:

Bash
python main.py
📋 Requisitos de los Datos (datos.txt)
El archivo debe contener líneas con el siguiente formato para ser procesado correctamente:

Plaintext
Data Recibida: [{"cliente": "Nombre", "monto": 100.00}, ...]
🛠️ Tecnologías
Lenguaje: Python 3

Librerías: json (nativa de Python)
