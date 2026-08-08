

# Qoder Wiki Export

Una extensión para VSCode que proporciona funcionalidades de exportación para la documentación generada por la extensión Qoder para VSCode.

## Características

- Exportar documentación de repositorios generada por Qoder a archivos Markdown
- Seleccionar documentos individuales o exportar catálogos completos de wiki
- Conservar la estructura jerárquica de carpetas de los catálogos wiki
- Seguimiento del progreso para conjuntos de documentación grandes
- Manejo elegante de errores y retroalimentación para el usuario

## Requisitos

- VSCode 1.74.0 o superior
- La extensión Qoder (`aicoding.aicoding-agent`) debe estar instalada y activa
- El usuario debe haber iniciado sesión en Qoder

## Instalación

1. Clona este repositorio
2. Instala la [herramienta oficial de empaquetado de VSCode](https://code.visualstudio.com/api/working-with-extensions/publishing-extension): `npm install -g @vscode/vsce`
3. Ejecuta `npm install` y luego `npm run package`
4. En Qoder `Ctrl+Shift+P` o `Cmd+Shift+P` y ejecuta `Extensions: Install from VSIX` para instalar la extensión. Selecciona el archivo .vsix generado en la carpeta de este repositorio.

## Uso

1. Asegúrate de tener la extensión Qoder instalada y de haber iniciado sesión
2. Genera documentación wiki utilizando Qoder
3. Abre la Paleta de Comandos (`Ctrl+Shift+P` o `Cmd+Shift+P`)
4. Ejecuta el siguiente comando:  `Qoder Wiki Export: Export Qoder Wiki Documentation`
5. Selecciona los documentos que deseas exportar
6. Elige cómo deseas que se represente la jerarquía de los documentos: Estructura Plana o Estructura en Árbol
7. Selecciona una carpeta de destino para los archivos exportados

## Proceso de Exportación

1. La extensión verificará si Qoder está disponible y si has iniciado sesión
2. Selecciona los documentos a exportar desde los catálogos wiki disponibles
3. Elige una carpeta de destino para los archivos exportados
4. Monitorea el progreso mientras se exportan los documentos
5. Revisa el resumen de la exportación al finalizar

## Estructura de Salida

Los archivos exportados mantienen la estructura jerárquica de tus catálogos wiki:

```
exported-wiki/
├── index.md                    # Navigation index
├── Architecture/
│   ├── system-overview.md
│   └── component-design.md
├── API/
│   ├── endpoints.md
│   └── authentication.md
└── ...
```

## Manejo de Errores

La extensión ofrece un manejo elegante de errores para escenarios comunes:

- Extensión Qoder no disponible
- Usuario no conectado a Qoder
- Problemas de conectividad de red
- Permisos del sistema de archivos
- Fallos en la exportación de documentos individuales

## Desarrollo

### Compilación

```bash
npm install
npm run compile
```

### Linting

```bash
npm run lint
```

### Pruebas

```bash
npm test
```

## Licencia

Esta extensión se proporciona tal cual para su uso con la extensión Qoder para VSCode.
