# Proyecto Blender y Unity

Este directorio contiene un proyecto de personaje en Blender y un proyecto de Unity asociado.

## Contenido principal

- **Personaje unificado.blend**  
  Archivo de Blender que contiene el personaje unificado (modelo, rig y/o animaciones). Es el archivo fuente principal del modelo 3D.

- **Personaje unificado.blend1**  
  Copia de respaldo automática generada por Blender del archivo principal del personaje.

- **Personaje unificado.fbx**  
  Exportación del modelo de Blender en formato FBX, pensada para ser usada dentro de Unity u otros motores.

- **My project/**  
  Carpeta que contiene un proyecto de Unity.

## Estructura general del proyecto de Unity (`My project/`)

Dentro de `My project/` se encuentra la estructura típica de un proyecto de Unity, por ejemplo:

- **Assets/**  
  Carpeta donde se almacenan los recursos del juego/proyecto (modelos, escenas, scripts, materiales, etc.). Aquí es donde normalmente se importaría `Personaje unificado.fbx`.

- **ProjectSettings/**  
  Configuración global del proyecto (input, calidad gráfica, etiquetas/layers, etc.).

- **Packages/**  
  Información de los paquetes de Unity utilizados por el proyecto (Collections, Mathematics, etc.).

- **Library/**  
  Carpeta generada por Unity con datos temporales y cache. No suele ser necesario versionarla.

## Uso recomendado

- **Edición del modelo**: abrir `Personaje unificado.blend` en Blender para modificar el personaje, rig o animaciones.
- **Exportación a Unity**: exportar desde Blender a FBX (por ejemplo, actualizando `Personaje unificado.fbx`) y luego actualizar/importar ese FBX dentro de la carpeta `Assets/` del proyecto Unity.
- **Trabajo en el juego/escena**: abrir `My project` con el editor de Unity (desde Unity Hub u `Open project`) y trabajar con el personaje dentro de las escenas correspondientes.

## Notas

- Evitar modificar manualmente la carpeta `Library/` del proyecto de Unity.
- Se recomienda mantener copias de seguridad periódicas de los archivos `.blend` y del proyecto de Unity.
