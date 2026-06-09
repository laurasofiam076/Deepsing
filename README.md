
# DeepSign: Interfaz Inteligente de Traducción de Lengua de Señas Colombiana (LSC)

DeepSign es un ecosistema de mediación lingüística basado en visión artificial diseñado para entornos escolares. El objetivo principal es romper las barreras de comunicación entre estudiantes con discapacidad auditiva y personas oyentes, transformando las señas capturadas por una cámara web en texto y voz sintética en tiempo real.

---

## Estructura del Proyecto

```text
DeepSign/
│
├── env/                         # Entorno virtual aislado de Python (Ignorado en Git)
├── dataset/                     # Directorio raíz del Dataset (.txt por seña)
├── hand_landmarker.task         # Modelo binario de IA de Google (MediaPipe)
├── test.py                      # Script de verificación de cámara y malla de IA
├── crear_dataset.py             # Script de captura y estructuración del dataset
├── requirements.txt             # Librerías y dependencias del proyecto
└── README.md                    # Guía de despliegue (Este archivo)
Guía de Despliegue: Cómo Activar Todo desde Cero
Si descargas este proyecto en una computadora nueva o quieres volver a ejecutarlo en tu entorno actual usando Git Bash / CMD, sigue estos pasos en orden:

1. Clonar el Proyecto (Para computadoras nuevas)
Bash
cd ~/Desktop
git clone [https://github.com/TU_USUARIO/DeepSign.git](https://github.com/TU_USUARIO/DeepSign.git)
cd DeepSign
(Reemplaza TU_USUARIO por tu perfil real de GitHub).

2. Crear y Activar el Entorno Virtual (Python)
Para aislar las librerías del proyecto y evitar conflictos con el sistema:

Si usas Git Bash (MINGW64):

Bash
python -m venv env
source env/Scripts/activate
Si usas CMD (Símbolo del Sistema):

DOS
python -m venv env
env\Scripts\activate
Nota: Sabrás que está activo porque aparecerá (env) al inicio de tu línea de comandos.

3. Instalar Dependencias (Desde el Requirements)
No necesitas instalar librería por librería. Con el entorno activo, ejecuta este comando para instalar todo automáticamente con las versiones exactas:

Bash
pip install -r requirements.txt
4. Descargar el Modelo de IA (hand_landmarker.task)
El "cerebro" que detecta las manos no se sube a GitHub porque es un archivo binario. Descárgalo directamente en la raíz de la carpeta ejecutando este comando en tu terminal:

Bash
curl -o hand_landmarker.task [https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task](https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task)
Instrucciones de Uso y Captura
Paso A: Validar la Malla de IA
Comprueba que MediaPipe detecta tus articulaciones correctamente en tiempo real:

Bash
python test.py
Acción: Pon tu mano frente a la cámara, verás los puntos azules de control artificial.

Salir: Presiona la tecla q en la ventana de video.

Paso B: Alimentar el Dataset de Señas
Para registrar nuevos patrones geométricos y entrenar el traductor de señas:

Bash
python crear_dataset.py
El script creará automáticamente las carpetas dentro de dataset/.

Realiza la seña de forma estática frente a la cámara.

Presiona la Barra Espaciadora para capturar una muestra (guarda entre 30 y 50 muestras por seña cambiando ligeramente la distancia o posición).

Presiona q para cerrar el programa de forma segura.