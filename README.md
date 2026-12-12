# EcoReport - Asistente de Ecocardioscopia Clínica

> **Prototipo.** No es un producto sanitario. Para su desarrollo no se utilizaron datos reales de pacientes.
> Proyecto personal e independiente, **sin vinculación oficial con la Sociedad Española de Medicina Interna (SEMI)**.

Este programa es un asistente diseñado para facilitar la generación de informes de ecocardioscopia clínica a pie de cama, basado en las recomendaciones de la Sociedad Española de Medicina Interna (SEMI).

## Descripción

El objetivo principal es agilizar el proceso de documentación post-ecocardioscopia, permitiendo al personal médico introducir los hallazgos de manera estructurada y generar un informe narrativo coherente.

### Problema que aborda

* **Ítems olvidados:** al redactar el informe de memoria es fácil omitir parámetros; el formulario estructurado obliga a recorrerlos todos (o a marcarlos como "No Valorado").
* **Informes heterogéneos:** cada profesional redacta de forma distinta; la herramienta unifica la estructura y la redacción del informe.

## Advertencias Importantes y Limitaciones de Uso

* **Herramienta de Asistencia:** Este software está diseñado como una **herramienta de asistencia** para profesionales médicos cualificados en la generación de borradores de informes ecocardiográficos. **No es una herramienta de diagnóstico.**
* **Supervisión Profesional Obligatoria:** Cualquier informe o dato generado por esta aplicación **debe ser revisado, verificado y validado íntegramente por un profesional médico competente y cualificado** antes de ser utilizado para cualquier propósito clínico, incluyendo diagnóstico, toma de decisiones terapéuticas o cualquier otro fin médico. El profesional es el único responsable del informe final y de las decisiones clínicas.
* **No Reemplaza el Juicio Clínico:** Esta aplicación no reemplaza, ni pretende reemplazar, el conocimiento, la experiencia, la habilidad y el juicio clínico de los profesionales de la salud.
* **No es un Producto Sanitario:** Este software **NO es un producto sanitario certificado** y no ha sido sometido a evaluación por ninguna autoridad regulatoria para tal fin. No debe ser considerado como tal ni utilizado en situaciones donde se requiera un producto sanitario certificado.
* **Uso Bajo Responsabilidad del Usuario:** El software se proporciona "tal cual" ("as is"), sin garantías de ningún tipo, expresas o implícitas. El uso de esta aplicación es enteramente bajo la responsabilidad del usuario. Los desarrolladores no se hacen responsables de errores, omisiones, o cualquier consecuencia derivada del uso de esta herramienta.
* **Propósito Educativo/Asistencial No Crítico:** Considere esta herramienta principalmente para fines de ayuda en la redacción o para uso en entornos donde la supervisión y validación final por un profesional es absoluta y garantizada.


## Características Principales (Versión Actual)

* Interfaz gráfica de usuario intuitiva para la entrada de datos ecocardiográficos.
* Campos de datos basados en la infografía "Ecocardioscopia en insuficiencia cardiaca" de la SEMI ([documento original en la web de la SEMI](https://fesemi.org/sites/default/files/documentos/publicaciones/ecoscopia_en_icc_v05.pdf)).
* Opciones para marcar parámetros individuales como "No Valorado".
* Generación automática de un informe en formato de texto narrativo (los campos vacíos se omiten).
* Previsualización del informe dentro de la aplicación.
* Opción para copiar el informe generado al portapapeles.
* Exportación del informe a archivo de texto.
* Inclusión de imagen de referencia para patrones VExUS.
* Logging de errores y eventos de la aplicación.

## Tecnologías Utilizadas

* Python 3
* PyQt5 para la interfaz gráfica.

## Instalación y Configuración (Desarrollo)

1.  **Clonar el repositorio (si aplica):**
    ```bash
    git clone https://github.com/aljVe/asistente-ecocardioscopia.git
    cd asistente-ecocardioscopia
    ```
2.  **Crear un entorno virtual:**
    (Dentro de la carpeta "asistente-ecocardioscopia")
    ```bash
    python -m venv .venv
    ```
3.  **Activar el entorno virtual:**
    * Windows (Command Prompt/PowerShell):
        ```bash
        .venv\Scripts\activate
        ```
    * macOS/Linux:
        ```bash
        source .venv/bin/activate
        ```
4.  **Instalar dependencias:**
    ```bash
    pip install -r requirements.txt
    ```
    (Asegúrate de que tu archivo `requirements.txt` está actualizado con `PyQt5` y `PyInstaller`).

## Uso

1.  Asegúrate de que el entorno virtual esté activado.
2.  Navega a la carpeta raíz del proyecto "asistente-ecocardioscopia" en el terminal.
3.  Ejecuta la aplicación:
    ```bash
    python ecoreport/main.py
    ```

## Cómo Generar el Ejecutable (`.exe`)

1.  Asegúrate de que el entorno virtual esté activado y `PyInstaller` esté listado en `requirements.txt` e instalado.
2.  Desde la carpeta raíz "asistente-ecocardioscopia", ejecuta:
    ```bash
    python build.py
    ```
3.  El ejecutable se encontrará en la carpeta `dist/`.

## Autor

* **Alejandro Venegas Robles**
* Contacto: `alejandro2196vr@gmail.com`

* Idea original **Jorge Rubio Gracia**

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.