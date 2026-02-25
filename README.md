# Introducción a GitHub Copilot

El siguiente es un ambiente pre-configurado para la Sesión 2 "Introducción a GitHub Copilot".

## Características
- ✅ Codespace / Devcontainer configurado
- ✅ Depuración configurada
- ✅ Configuración y extensiones de VS Code
- ✅ FastAPI backend
- ✅ Interfaz web interactiva

## Descripción del Proyecto

Esta es una aplicación web desarrollada con **FastAPI** que demuestra las capacidades de GitHub Copilot para el desarrollo de software. La aplicación incluye un backend en Python y una interfaz de usuario interactiva.

## Inicio Rápido con Devcontainers / Codespaces

### Opción 1: GitHub Codespaces (Recomendado)
La forma más rápida de empezar es usar **GitHub Codespaces**:

1. Haz clic en el botón verde **"Code"** en GitHub
2. Selecciona la pestaña **"Codespaces"**
3. Haz clic en **"Create codespace on main"**
4. Espera a que el Codespace se inicialize automáticamente

El entorno estará completamente configurado con todos los requisitos preinstalados.

### Opción 2: Devcontainers Local
Si prefieres desarrollar localmente con Docker:

1. Instala [Docker Desktop](https://www.docker.com/products/docker-desktop)
2. Instala la extensión [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) en VS Code
3. Abre el proyecto en VS Code
4. Presiona `Ctrl+Shift+P` (o `Cmd+Shift+P` en Mac) y selecciona **"Dev Containers: Reopen in Container"**
5. Espera a que se construya y configure el contenedor

### Opción 3: Configuración Local
Para trabajar sin contenedores:

1. Asegúrate de tener Python 3.8 o superior instalado
2. Clona este repositorio
3. Crea un entorno virtual:
   ```sh
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```
4. Instala las dependencias (ver sección abajo)

## Configuración del Entorno de Desarrollo

### Requisitos Previos
- Python 3.8 o superior
- pip (gestor de paquetes de Python)
- *Opcional: Docker (para Devcontainers)*

### Instalación de Dependencias

```sh
pip install -r requirements.txt
```

Las dependencias incluyen:
- **fastapi**: Framework web moderno para construir APIs REST
- **uvicorn**: Servidor ASGI para ejecutar la aplicación
- **httpx**: Cliente HTTP asíncrono
- **watchfiles**: Monitoreo de cambios en archivos para recarga automática

### Ejecución de la Aplicación

Para iniciar el servidor de desarrollo:

```sh
uvicorn src.app:app --reload
```

La aplicación estará disponible en:
- `http://localhost:8000` - En desarrollo local o Devcontainers
- `https://<tu-codespace>.github.dev` - En GitHub Codespaces

## Estructura del Proyecto

```
.
├── LICENSE                    # Licencia del proyecto
├── README.md                 # Este archivo
├── requirements.txt          # Dependencias de Python
├── pytest.ini               # Configuración de pruebas
├── .devcontainer/           # Configuración del contenedor
│   └── devcontainer.json   # Definición del entorno
├── .vscode/                 # Configuración de VS Code
│   ├── launch.json         # Configuración de depuración
│   ├── settings.json       # Preferencias del editor
│   └── extensions.json     # Extensiones recomendadas
└── src/
    ├── app.py              # Aplicación principal de FastAPI
    ├── README.md           # Documentación del código fuente
    └── static/             # Archivos estáticos
        ├── index.html      # Página principal
        ├── styles.css      # Estilos CSS
        └── app.js          # Lógica del cliente
```

## Depuración

La configuración de depuración está preconfigurada en `.vscode/launch.json`. 

### Iniciar depuración:
1. Abre el archivo `src/app.py`
2. Establece puntos de interrupción haciendo clic en el margen izquierdo
3. Presiona `F5` o selecciona **"Run and Debug"** en la barra lateral
4. El servidor se iniciará en modo depuración

### Depuración en Codespaces:
La configuración funciona igual en Codespaces. Los puntos de interrupción funcionarán sin problemas adicionales.

## Extensiones Recomendadas

Las siguientes extensiones están preconfiguradas en el devcontainer:
- **GitHub Copilot** - Asistente de codificación IA
- **GitHub Copilot Chat** - Chat integrado con Copilot
- **Python** - Soporte para Python
- **Pylance** - Language Server para Python
- **FastAPI** - Snippets y soporte para FastAPI
- **REST Client** - Cliente HTTP para pruebar APIs

## Recursos Adicionales

- [Documentación de FastAPI](https://fastapi.tiangolo.com/)
- [Documentación de GitHub Copilot](https://github.com/features/copilot)
- [Documentación de Devcontainers](https://containers.dev/)
- [GitHub Codespaces](https://github.com/features/codespaces)

## Más Información

Para detalles técnicos del código, consulta el [README.md en src/](src/README.md)

---

**¿Primera vez usando GitHub Copilot?** Comienza escribiendo un comentario y presiona `Ctrl+Enter` (o `Cmd+Enter` en Mac) para obtener sugerencias de Copilot.
