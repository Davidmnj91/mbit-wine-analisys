# Proyecto de Consolidación 1: Pandas, SQL y NoSQL

Este proyecto es un ejercicio de consolidación de conocimientos en análisis de datos utilizando Python. El objetivo principal es poner en práctica habilidades relacionadas con la manipulación de datos usando **Pandas**, así como la interacción con bases de datos **SQL** y **NoSQL**.

El análisis y desarrollo se encuentran principalmente en el notebook `PC1-Consolidación-de-conocimientos-Pandas-SQL-y-NoSQL _Propuesto.ipynb`.

## Requisitos Previos

*   Python 3.x instalado en el sistema.
*   Git (opcional, para clonar el repositorio).

## Configuración del Entorno (Setup)

Sigue estos pasos para configurar el entorno de desarrollo utilizando `venv` y ejecutar el proyecto.

### 1. Clonar el repositorio (si aplica)

Si tienes el proyecto en un repositorio remoto, clónalo primero:

```bash
git clone git@github.com:Davidmnj91/mbit-wine-analisys.git
cd consolidation-project-1
```

Si ya tienes la carpeta del proyecto, simplemente abre una terminal en la raíz del directorio `consolidation-project-1`.

### 2. Crear un entorno virtual

Es recomendable utilizar un entorno virtual para aislar las dependencias del proyecto.

**En Windows:**

```bash
python -m venv venv
```

**En macOS/Linux:**

```bash
python3 -m venv venv
```

### 3. Activar el entorno virtual

**En Windows:**

```bash
.\venv\Scripts\activate
```

**En macOS/Linux:**

```bash
source venv/bin/activate
```

Una vez activado, deberías ver `(venv)` al inicio de tu línea de comandos.

### 4. Instalar dependencias

Instala las librerías necesarias listadas en el archivo `requirements.txt`:

```bash
pip install -r requirements.txt
```

Esto instalará paquetes clave como `pandas`, `matplotlib`, `seaborn`, `numpy`, `jupyter`, entre otros.

### 5. Ejecutar el Notebook

Para abrir y ejecutar el notebook del proyecto, inicia Jupyter:

```bash
jupyter notebook
```

O si prefieres usar Jupyter Lab:

```bash
jupyter lab
```

Esto abrirá una pestaña en tu navegador. Selecciona el archivo `PC1-Consolidación-de-conocimientos-Pandas-SQL-y-NoSQL _Propuesto.ipynb` para comenzar a trabajar.

## Estructura del Proyecto

*   `PC1-Consolidación-de-conocimientos-Pandas-SQL-y-NoSQL _Propuesto.ipynb`: Notebook principal con los ejercicios y análisis.
*   `data/`: Directorio que contiene los datasets utilizados y resultados de los ejercicios.
*   `requirements.txt`: Lista de dependencias del proyecto.
