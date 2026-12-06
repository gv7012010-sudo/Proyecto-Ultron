# ULTRON

**Asistente personal de escritorio con inteligencia artificial, voz y automatización.**

ULTRON es una aplicación de escritorio hecha en Python. Permite conversar con un modelo de IA por voz o texto y, cuando corresponde, pedirle que use herramientas para buscar información, controlar funciones del computador, trabajar con archivos o realizar tareas en segundo plano.

Este documento describe el código y la configuración del proyecto principal. Las funciones disponibles dependen del sistema operativo, el proveedor de IA seleccionado, las credenciales y las dependencias instaladas.

## ¿Cuál es su propósito?

El objetivo de ULTRON es reunir en una sola interfaz la conversación con IA y herramientas prácticas para el computador. Busca ayudar a completar tareas cotidianas —como encontrar información, abrir aplicaciones, ajustar el sistema, resumir documentos o preparar una investigación— mediante instrucciones en lenguaje natural.

ULTRON es un asistente de software para el escritorio. No es un robot físico ni puede hacer por sí solo cualquier tarea: actúa mediante las herramientas que estén instaladas, configuradas y disponibles en el equipo.

## ¿Cómo funciona?

En una conversación, el flujo general es:

1. **Recibe una petición.** Puede escuchar el micrófono, recibir una instrucción escrita o, en funciones compatibles, analizar una captura de pantalla o una imagen de cámara.
2. **La procesa con el motor elegido.** La configuración predeterminada utiliza Gemini Live para conversación de voz en tiempo real. También se puede configurar un motor alternativo con proveedores de lenguaje, reconocimiento de voz y síntesis de voz.
3. **Decide si necesita una herramienta.** El modelo puede responder directamente o solicitar una acción disponible, como buscar en la web, abrir una aplicación o procesar un archivo.
4. **Ejecuta la acción y presenta el resultado.** ULTRON envía el resultado de vuelta al modelo y lo muestra en la interfaz o lo lee en voz alta.
5. **Usa contexto persistente cuando está habilitado.** Puede guardar datos relevantes y resúmenes de sesión para dar continuidad a futuras conversaciones.

El modelo no ejecuta directamente cada operación del computador: solicita herramientas declaradas por la aplicación, que validan y ejecutan acciones concretas.

~~~mermaid
flowchart LR
    U[Persona: voz o texto] --> A[Sesión de ULTRON]
    A --> M[Motor de IA elegido]
    M -->|respuesta| O[Interfaz y voz]
    M -->|solicitud de herramienta| T[Acciones y plugins]
    T -->|resultado| M
    A <--> C[Memoria y contexto, si están habilitados]
~~~

## ¿Qué puede hacer?

### Conversar por voz y texto

- Mantener una conversación de voz en tiempo real con Gemini Live.
- Usar reconocimiento y síntesis de voz locales o de otros proveedores cuando se configuren.
- Responder en la interfaz gráfica y reproducir voz.
- Activar opcionalmente una palabra de activación («Hey Jarvis»); requiere instalar y habilitar esa función.

### Buscar información y preparar consultas

- Buscar páginas web, noticias, precios y comparaciones.
- Consultar información meteorológica y opciones de vuelos.
- Buscar, reproducir o resumir videos de YouTube.
- Ejecutar tareas de investigación más largas en segundo plano y producir un informe.
- Crear recordatorios y rutinas programadas, según la integración disponible en el sistema.
- Configurar el seguimiento de temas y recibir avisos o resúmenes cuando esas funciones estén activadas.

La búsqueda en internet y los servicios externos requieren conexión; algunas fuentes o funciones pueden necesitar bibliotecas, claves o ajustes propios.

### Ayudar con el computador

- Abrir aplicaciones y sitios web.
- Automatizar navegadores compatibles mediante Playwright.
- Usar funciones de teclado, ratón, ventanas y capturas de pantalla.
- Cambiar ajustes como volumen o brillo y ejecutar controles del sistema que estén disponibles en esa plataforma.
- Administrar archivos y carpetas mediante las herramientas integradas.
- Interactuar con servicios de mensajería compatibles cuando la integración correspondiente esté disponible.
- Crear, explicar, editar o ejecutar código y ayudar a preparar proyectos.

Las operaciones sensibles del sistema, como apagar o reiniciar, muestran una solicitud de confirmación cuando corresponde. La disponibilidad de controles varía entre Windows, macOS y Linux.

### Trabajar con archivos y contenido visual

Puede procesar archivos cargados o soltados en la interfaz, según su formato y las dependencias instaladas. Entre los tipos contemplados en el código están imágenes, PDF, documentos de Word, hojas de cálculo, CSV, JSON/XML, código, audio, video, archivos comprimidos y presentaciones.

Según el tipo de archivo, puede resumir, extraer texto, analizar, convertir o modificar contenido. Algunas funciones —por ejemplo, ciertos análisis de hojas de cálculo, transcripción o conversión de audio/video— requieren paquetes opcionales o herramientas externas.

También incluye funciones para capturar y analizar la pantalla o la cámara cuando el motor elegido admite esa entrada.

### Recordar y continuar tareas

- Guardar hechos seleccionados en memoria y recuperar información almacenada.
- Guardar resúmenes de conversaciones para conservar contexto entre sesiones.
- Ejecutar tareas largas con perfiles como **General** e **Investigador**.
- Pausar, reanudar, orientar o consultar tareas en segundo plano desde las herramientas compatibles; el motor conserva avances entre rondas para poder recuperarse de interrupciones.

La memoria se administra localmente por la aplicación. Si se utiliza un modelo alojado en la nube, los datos necesarios para atender una petición se envían al proveedor elegido.

### Interfaz y acceso desde el teléfono

La interfaz está hecha con Qt e incluye el HUD, un avatar animado, indicadores y paneles de contenido. El proyecto también contiene un panel web opcional para conectarse desde un teléfono en la red local, emparejar el dispositivo y enviar comandos o audio. Debe habilitarse y completarse el emparejamiento desde ULTRON.

## ¿Cómo fue creado?

El código disponible no incluye una cronología detallada del proyecto ni describe todas las decisiones originales de su autoría. Lo que sí se puede observar es una arquitectura modular, construida principalmente en **Python**:

- **main.py** coordina la sesión de voz, el ciclo asíncrono, la memoria, las herramientas y la comunicación con los modelos.
- **ui.py y gui/** implementan la interfaz gráfica con **PyQt6**.
- **core/** reúne componentes comunes, como audio, memoria, confirmaciones, palabra de activación, tareas en segundo plano y manejo de sesiones.
- **actions/** contiene acciones integradas. Cada módulo declara su herramienta y el cargador las descubre al iniciar la aplicación.
- **providers/** separa las integraciones de modelos, reconocimiento de voz y síntesis de voz para que puedan configurarse por separado.
- **agents/** define perfiles de tarea en archivos Markdown; cada perfil indica su propósito, herramientas y límites de ejecución.
- **plugins/** permite añadir herramientas mediante módulos Python. En este repositorio, _template.py es una plantilla; no equivale a un plugin adicional activo.
- **dashboard/** contiene el servidor del panel remoto.

La aplicación combina **PyQt6** para la ventana, asyncio y tareas en hilos para coordinar conversación y trabajo de fondo, y bibliotecas específicas para audio, modelos, navegador y sistema operativo. El proyecto se ha organizado para poder ampliar acciones y cambiar proveedores sin rehacer toda la aplicación.

## Proveedores de IA

Gemini Live es la ruta predeterminada para conversación de voz. Desde la configuración de proveedores se puede elegir una tubería alternativa y combinar componentes locales o alojados, por ejemplo:

- Modelos compatibles con la API de OpenAI, servicios alojados y servidores locales como Ollama o LM Studio.
- Reconocimiento de voz Whisper local o compatible con servicios configurados.
- Voces del sistema, Piper, Kokoro o servicios de voz compatibles.

Cada proveedor puede requerir instalación adicional, una clave de API o una dirección de servidor. «Compatible» no significa que esté conectado automáticamente: hay que configurarlo en la aplicación.

## Instalación rápida

Se recomienda **Python 3.11 a 3.13**. El instalador permite continuar con versiones más nuevas, aunque advierte que no están dentro de las versiones probadas.

Desde la carpeta del proyecto, crea y activa un entorno virtual para mantener las dependencias separadas:

~~~powershell
# Windows
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
~~~

~~~bash
# macOS o Linux
python3 -m venv .venv
source .venv/bin/activate
~~~

Luego, en cualquiera de los sistemas:

~~~bash
python setup.py
python main.py
~~~

setup.py instala las dependencias de Python y trata de instalar los navegadores de Playwright. En el primer inicio, configura una clave de Gemini o selecciona un proveedor alternativo en la pantalla de ajustes. Para cambiar de proveedor o guardar credenciales, usa la interfaz de configuración de ULTRON; no es necesario editar manualmente el archivo de claves.

## Estructura principal

~~~text
actions/       Herramientas y controles integrados
agents/        Perfiles para tareas en segundo plano
config/        Ajustes de la aplicación
core/          Audio, memoria, sesiones, tareas y lógica común
dashboard/     Panel remoto opcional
gui/           Ventana, HUD y componentes visuales
memory/        Gestión de memoria y preferencias
plugins/       Plantilla y extensiones opcionales
providers/     Proveedores de IA y voz
main.py        Coordinación de la aplicación
ui.py          Entrada de la interfaz gráfica
setup.py       Instalación de dependencias
requirements.txt
~~~

## Alcance y requisitos de uso

- La conexión, el modelo y las credenciales determinan qué funciones de IA están disponibles.
- El modo local solo mantiene local el procesamiento que se haya configurado para usar modelos locales; las búsquedas web y otros servicios externos siguen necesitando sus propios servicios.
- El acceso al micrófono, la cámara, el navegador y el sistema operativo depende de permisos, hardware y herramientas instaladas.
- Las acciones de escritorio pueden cambiar archivos o controles del equipo. Revisa la operación solicitada y confirma las acciones sensibles en la interfaz.
- Las rutinas, el panel remoto, la palabra de activación y varios proveedores son funciones configurables; no todas se activan automáticamente.

## Licencia

Consulta el archivo [LICENSE](LICENSE) incluido en este repositorio.