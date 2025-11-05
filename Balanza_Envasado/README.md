# Sistema de Adquisición de Datos de Balanza Electrónica

Este sistema permite la adquisición automática de datos de una balanza electrónica con puerto RS232 y los almacena en archivos Excel profesionales organizados por lote.

## 🚀 Características

- ✅ **Conexión RS232**: Configuración automática del puerto serial
- ✅ **Lectura continua**: Captura peso bruto, tara y peso neto en tiempo real
- ✅ **Interfaz gráfica**: Solicita número de lote mediante ventana emergente
- ✅ **Almacenamiento Excel**: Archivos .xlsx con formato profesional
- ✅ **Organización por lote**: Archivos únicos por número de lote
- ✅ **Ejecutable independiente**: No requiere Python instalado
- ✅ **Formato profesional**: Encabezado de empresa y columnas organizadas

## 📁 Estructura del Proyecto

```
DataAcquisition_IND560_MT/
├── data_Acquisition.py          # Programa principal
├── test_sin_input.py            # Script de prueba sin input()
├── requirements.txt             # Dependencias
├── build_exe.bat               # Script para generar ejecutable
├── dist/                       # Ejecutables generados
│   ├── BalanzaDataAcquisition.exe
│   └── BalanzaTestExcel.exe
├── datos_balanza/              # Carpeta base para datos
│   ├── Balanza_Bines/          # Datos de balanza IND560 (Bines)
│   │   └── datos_balanza_lote_XXX_YYYYMMDD_HHMMSS.xlsx
│   └── Balanza_Cilindros/      # Datos de balanza IND780 (Cilindros)
│       └── (archivos futuros)
└── README.md                   # Este archivo

DataAcquisition_IND780_MT/      # Proyecto futuro para IND780
└── (archivos futuros)
```

## 🛠️ Instalación y Configuración

### Opción 1: Usar Ejecutable (Recomendado)

1. **Descargar ejecutable**:
   - Ve a la carpeta `dist/`
   - Ejecuta `BalanzaDataAcquisition.exe`

2. **Configurar puerto** (si es necesario):
   - Edita `data_Acquisition.py` líneas 317-319
   - Regenera ejecutable con `pyinstaller --onefile --windowed --name="BalanzaDataAcquisition" data_Acquisition.py`

### Opción 2: Instalación desde Código

1. **Crear entorno virtual**:
   ```bash
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

2. **Instalar dependencias**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configurar puerto serial**:
   Edita `data_Acquisition.py` líneas 317-319:
   ```python
   PUERTO_DEFAULT = "COM1"  # Puerto de tu balanza
   BAUDRATE_DEFAULT = 19200  # Velocidad de comunicación
   INTERVALO_DEFAULT = 1    # Intervalo de lectura en segundos
   ```

4. **Ejecutar programa**:
   ```bash
   python data_Acquisition.py
   ```

## 📊 Formato de Archivos Excel

### 🏢 Estructura del Excel:
- **Fila 1**: "EMPRESA" (encabezado principal)
- **Fila 3**: Encabezados de columnas
- **Filas 4+**: Datos de la balanza

### 📋 Columnas Organizadas:
| A | B | C | D | E | F |
|---|---|---|---|---|---|
| **FECHA** | **HORA** | **PESO BRUTO (kg)** | **TARA (kg)** | **PESO NETO (kg)** | **LOTE** |

### 🎨 Formato Visual:
- ✅ Encabezado "EMPRESA" en la parte superior
- ✅ Columnas con bordes y colores profesionales
- ✅ Formato numérico con 3 decimales para pesos
- ✅ Texto centrado y alineado
- ✅ Información adicional (total de registros, fecha de generación)

### 📁 Ubicación de Archivos:
```
datos_balanza/
└── datos_balanza_lote_[NUMERO_LOTE]_[FECHA_HORA].xlsx
```

## 🔧 Configuración de la Balanza

### Formato de Datos Soportados:
El programa reconoce automáticamente estos formatos:
- `"Peso: 1.234 kg, Tara: 0.000 kg, Neto: 1.234 kg"`
- `"1.234 0.000 1.234"` (números separados por espacios)
- Cualquier formato que contenga números

### Personalización del Formato:
Si tu balanza usa un formato diferente, modifica la función `procesar_datos_balanza()` en `data_Acquisition.py`:

```python
def procesar_datos_balanza(self, raw_data):
    # Ajusta esta función según el formato de tu balanza
    # Ejemplo para formato específico:
    # if "ST" in raw_data:  # Si tu balanza envía "ST" al inicio
    #     datos = raw_data.split()
    #     peso = float(datos[1])
    #     return {'peso_bruto': peso, 'tara': 0.0, 'peso_neto': peso}
```

## 🚀 Uso del Sistema

### 1. **Ejecutar Programa**:
   - Doble clic en `BalanzaDataAcquisition.exe`
   - O ejecutar desde terminal: `python data_Acquisition.py`

### 2. **Ingresar Lote**:
   - Aparecerá una ventana para ingresar número de lote
   - Escribe el número y presiona "Aceptar"

### 3. **Conexión con Balanza**:
   - El programa se conectará automáticamente al puerto configurado
   - Verificar que la balanza esté encendida y conectada

### 4. **Lectura de Datos**:
   - Los datos se leerán automáticamente cada segundo
   - Se mostrarán en pantalla en tiempo real
   - Presiona `Ctrl+C` para detener

### 5. **Guardado Automático**:
   - Al detener, los datos se guardan automáticamente en Excel
   - El archivo se crea en la carpeta `datos_balanza/`

## 🧪 Modo de Prueba

Para probar el sistema sin balanza real:

```bash
python test_excel.py
```

- Simula datos de balanza
- Genera archivo Excel de prueba
- Verifica el formato y funcionalidad

## 🔧 Solución de Problemas

### ❌ Error de Conexión Serial
- **Causa**: Puerto COM no disponible o balanza desconectada
- **Solución**: 
  - Verificar que la balanza esté encendida
  - Cambiar puerto en configuración (COM1, COM2, etc.)
  - Verificar cable de conexión

### ❌ No se Leen Datos
- **Causa**: Formato de datos no reconocido
- **Solución**:
  - Revisar formato que envía tu balanza
  - Ajustar función `procesar_datos_balanza()`
  - Verificar configuración de baudrate

### ❌ Error al Guardar Excel
- **Causa**: Permisos de escritura o archivo abierto
- **Solución**:
  - Cerrar archivo Excel si está abierto
  - Verificar permisos de la carpeta
  - Ejecutar como administrador si es necesario

### ❌ Ejecutable No Funciona
- **Causa**: Dependencias faltantes o configuración incorrecta
- **Solución**:
  - Regenerar ejecutable: `pyinstaller --onefile --windowed --name="BalanzaDataAcquisition" data_Acquisition.py`
  - Verificar que todas las dependencias estén instaladas

## ⚙️ Personalización Avanzada

### Cambiar Configuración Serial:
```python
# En data_Acquisition.py líneas 317-319
PUERTO_DEFAULT = "COM2"        # Puerto de tu balanza
BAUDRATE_DEFAULT = 19200       # Velocidad de tu balanza
INTERVALO_DEFAULT = 2          # Intervalo de lectura en segundos
```

### Modificar Formato Excel:
```python
# En la función guardar_datos_excel()
headers = ['FECHA', 'HORA', 'PESO BRUTO (kg)', 'TARA (kg)', 'PESO NETO (kg)', 'LOTE']
# Agregar o modificar columnas según necesites
```

### Cambiar Ubicación de Archivos:
```python
# En la función guardar_datos_excel()
directorio = "C:/MiCarpeta/DatosBalanza"  # Nueva ubicación
```

## 📋 Requisitos del Sistema

### Mínimos:
- **Sistema Operativo**: Windows 10 o superior
- **Memoria RAM**: 4 GB
- **Espacio en disco**: 100 MB
- **Puerto**: RS232 disponible

### Para Desarrollo:
- **Python**: 3.7 o superior
- **Dependencias**: Ver `requirements.txt`

## 📦 Dependencias

```
pyserial==3.5      # Comunicación serial
pandas==2.0.3      # Manipulación de datos
openpyxl==3.1.2    # Generación de archivos Excel
pyinstaller==5.13.2 # Generación de ejecutables
```

## 📞 Soporte

### Archivos de Log:
- Los errores se muestran en la consola
- Verificar mensajes de error para diagnóstico

### Archivos de Configuración:
- `data_Acquisition.py`: Configuración principal
- `requirements.txt`: Dependencias
- `build_exe.bat`: Script de construcción

## 🔄 Actualizaciones

### Versión Actual: 1.0
- ✅ Conexión RS232 automática
- ✅ Interfaz gráfica para lote
- ✅ Almacenamiento en Excel profesional
- ✅ Ejecutable independiente
- ✅ Formato con encabezado de empresa

### Próximas Versiones:
- 🔄 Configuración de puerto desde interfaz
- 🔄 Múltiples formatos de exportación
- 🔄 Historial de lotes
- 🔄 Gráficos de tendencias

---

**Desarrollado para adquisición automática de datos de balanza electrónica con puerto RS232**

