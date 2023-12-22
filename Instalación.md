# **Instalación de Proyecto Base en Python**

  

Este tutorial te guiará a través de los pasos para hacer un fork del proyecto base en Python con configuraciones básicas y configurarlo en tu entorno local.

  

### **Dale a la opción de arriba a la derecha 'Use this template'**

  
Al darle click a ese botón te permitirá usar este repositoria como base para que inicies el tuyo. luego lo clonarás a tu máquina local

  

```bash

git  clone  https://github.com/TU_USUARIO/NOMBRE_DEL_REPOSITORIO.git

cd  NOMBRE_DEL_REPOSITORIO

```

  

### **Configurar el Entorno Virtual**

  

Para trabajar en un entorno virtual, utilizaremos **`venv`**.

  

```bash

python  -m  venv  venv

## Linux
source  venv/bin/activate

## Windows
venv/Scripts/activate
```

  

### **Instalar Dependencias**

  

Este proyecto utiliza Poetry para manejar las dependencias. Al utilizar `poetry install --no-root`, se evita la instalación del proyecto en modo editable, lo que significa que no se instalará el proyecto actual como una dependencia.

  

El uso de `--no-root` es útil cuando estás desarrollando un proyecto, ya que evita agregar el proyecto actual como una dependencia editable, lo que podría causar problemas de versión o conflictos con las dependencias instaladas.

  

```bash

poetry  install  --no-root

```