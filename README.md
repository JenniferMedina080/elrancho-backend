# **El Rancho: Backend**

El Backend del Rancho es un proyecto desarrollado con **Python** y **FastAPI** que sirve como la base para la gestión de datos y operaciones del Rancho. 

## Guía de Instalación

1. Clona el repositorio en tu máquina local:
   ```bash
   git clone https://github.com/JenniferMedina080/elrancho-backend.git
    ```

2. Navega al directorio del proyecto:
    ```bash
    cd elrancho-backend
    ```

3. Crea un entorno virtual:
    ```bash
    py -m venv venv 
    ```

4. Activa el entorno virtual:
    ```bash
    venv\Scripts\activate  # En Windows
    source venv/bin/activate  # En macOS/Linux
    ```

5. Instala las dependencias del proyecto:
    ```bash
    pip install -r requirements.txt
    ```

6. Corre el servidor de desarrollo:
    ```bash
    uvicorn app.main:app --reload
    ```