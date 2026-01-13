# Pipeline ETL con Manejo de Errores Completo
| Autor            | Fecha        | Día |
|------------------|--------------|----------|
| **Carlos Vásquez** |13 Enero 2026 | 5| 

Sistema robusto de ETL (Extract, Transform, Load) para e-commerce con logging detallado y manejo completo de excepciones.

## 📋 Descripción

Este proyecto implementa un pipeline ETL completo que procesa datos de ventas de e-commerce, incluyendo:

- **Extracción** de datos desde fuentes simuladas
- **Transformación** con validaciones y cálculos
- **Carga** con verificación de integridad
- **Logging** comprehensivo de todas las operaciones
- **Manejo de errores** en cada etapa del proceso

## 🚀 Características

- ✅ Logging dual (archivo + consola)
- ✅ Decorador para tracking de tiempo de ejecución
- ✅ Validaciones en cada etapa del pipeline
- ✅ Manejo de errores con recuperación parcial
- ✅ Simulación de errores aleatorios para testing
- ✅ Métricas de éxito del pipeline
- ✅ Ejecuciones múltiples para pruebas de robustez

## 📦 Requerimientos

```bash
pip install pandas numpy
```

### Dependencias

- **Python 3.7+**
- **pandas**: Manipulación y análisis de datos
- **numpy**: Operaciones numéricas y generación de datos
- **logging**: Sistema de logging nativo de Python
- **functools**: Decoradores para funciones

## 🏗️ Estructura del Código

### 1. Configuración de Logging

```python
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('etl_ecommerce.log', encoding='utf-8'),
        logging.StreamHandler()
    ]
)
```

**Características:**
- Registros con timestamp automático
- Salida simultánea a archivo y consola
- Niveles de log: INFO, ERROR
- Codificación UTF-8 para soporte de acentos y caracteres especiales

### 2. Decorador `@log_etapa`

Wrapper que registra automáticamente:
- Inicio de cada etapa
- Tiempo de ejecución
- Resultado (éxito o error)
- Mensajes con emojis para fácil identificación

### 3. Clase `ETLPipeline`

#### Métodos principales:

**`extract()`**
- Simula extracción de datos de fuente externa
- 10% de probabilidad de error de conexión
- Genera 100 registros de ventas sintéticos
- Retorna DataFrame con: orden_id, cliente_id, producto, cantidad, precio

**`transform()`**
- Valida datos de entrada
- Calcula campo `total` (cantidad × precio)
- Categoriza precios en: Bajo, Medio, Alto
- Verifica ausencia de valores nulos

**`load()`**
- Simula carga a base de datos
- 5% de probabilidad de error de conexión
- Verifica integridad de registros cargados
- Retorna confirmación de éxito

**`ejecutar_pipeline()`**
- Orquesta las tres etapas
- Maneja errores globales
- Retorna diccionario con resultados

## 💻 Uso

### Ejecución básica

```python
# Crear instancia del pipeline
pipeline = ETLPipeline()

# Ejecutar pipeline completo
resultado = pipeline.ejecutar_pipeline()

# Verificar resultados
if resultado['exito']:
    print(f"✅ Procesados: {resultado['registros_procesados']} registros")
else:
    print(f"❌ Error: {resultado['error_principal']}")
```

### Ejecuciones múltiples para testing

```python
# Probar robustez con 5 ejecuciones
resultados = []
for i in range(5):
    pipeline = ETLPipeline()
    resultado = pipeline.ejecutar_pipeline()
    resultados.append(resultado['exito'])

# Calcular tasa de éxito
tasa_exito = sum(resultados) / len(resultados) * 100
print(f"Tasa de éxito: {tasa_exito}%")
```
## Ejecuta el script:
```python
python etl_pipeline.py
```
## Imagen del resultado
![Imagen](resultado.png)

## 📊 Estructura de Datos

### DataFrame de entrada (Extract)
| Campo | Tipo | Descripción |
|-------|------|-------------|
| orden_id | int | ID único de la orden |
| cliente_id | int | ID del cliente (1-20) |
| producto | str | Producto vendido (A, B, C, D) |
| cantidad | int | Unidades vendidas (1-5) |
| precio | float | Precio unitario (10-200) |

### DataFrame transformado
Incluye campos adicionales:
- **total**: Monto total de la venta
- **categoria_precio**: Categorización (Bajo/Medio/Alto)

## 📝 Logs

Los logs se guardan en `etl_ecommerce.log` con el formato:

```
2025-01-13 10:30:15 - INFO - 🚀 Iniciando extracción de datos
2025-01-13 10:30:15 - INFO - Extraídos 100 registros
2025-01-13 10:30:15 - INFO - ✅ extracción de datos completada en 0.15s
2025-01-13 10:30:15 - INFO - 🚀 Iniciando transformación de datos
2025-01-13 10:30:15 - INFO - Transformados 100 registros
2025-01-13 10:30:15 - INFO - ✅ transformación de datos completada en 0.08s
```

## 🛡️ Manejo de Errores

### Tipos de errores manejados:

1. **ConnectionError**: Fallos de conexión a fuentes de datos (10% en extract, 5% en load)
2. **ValueError**: Datos inválidos o transformaciones fallidas
3. **Exception**: Errores genéricos en cualquier etapa

### Estrategia de recuperación:

- ❌ **Detención completa**: Si falla cualquier etapa, el pipeline se detiene
- 📝 **Registro de errores**: Todos los errores se almacenan en lista `errores`
- 🔄 **Retorno estructurado**: Siempre retorna dict con status y detalles

## 🎯 Casos de Uso

1. **Procesamiento batch de ventas diarias**
2. **Migración de datos entre sistemas**
3. **Validación de calidad de datos**
4. **Auditoría de procesos ETL**
5. **Testing de robustez de pipelines**

## 🔍 Debugging

### Información clave en logs:

- ✅ Timestamp de cada operación
- ✅ Duración de cada etapa
- ✅ Número de registros procesados
- ✅ Errores con stack trace
- ✅ Estado final del pipeline

### Decisiones de continuidad:

**Detener pipeline completo cuando:**
- Datos de entrada vacíos o corruptos
- Transformaciones producen valores nulos críticos
- Fallos de conexión a sistemas críticos

**Continuar con errores parciales cuando:**
- Errores de validación en registros individuales (implementar con try/except por registro)
- Advertencias no críticas
- Datos opcionales faltantes

## 📈 Mejoras Futuras

- [ ] Implementar retry logic con backoff exponencial
- [ ] Agregar métricas de calidad de datos
- [ ] Implementar procesamiento paralelo
- [ ] Agregar notificaciones por email/Slack
- [ ] Crear dashboard de monitoreo
- [ ] Implementar checkpoints para recuperación

## Test del curso
![Test](test.png)

## 📄 Licencia

Este código es de ejemplo educativo para demostración de buenas prácticas en ETL.

## 👨‍💻 Autor

Proyecto de ejemplo para aprendizaje de pipelines ETL con Python.