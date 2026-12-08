# Cafetería El Rincón

## Qué es el proyecto

Sitio web estático de una cafetería ficticia, creado como proyecto de prácticas del módulo **Entornos de Desarrollo** (UT2). Está hecho solo con HTML, CSS e imágenes SVG: no necesita compilación, dependencias ni base de datos.

### Estructura

```text
cafeteria-web/
├── .vscode/
│   ├── cafeteria.code-snippets   Fragmentos de código del proyecto
│   ├── extensions.json           Extensiones recomendadas
│   ├── settings.json             Ajustes del espacio de trabajo
│   └── tasks.json                Tareas del proyecto
├── css/
│   ├── estilos.css               Estilos de index.html y carta.html
│   ├── desordenado.css           Estilos de pagina-desordenada.html
│   └── errores.css               Hoja de prácticas con un error intencionado o pendiente de corregir
├── img/
│   ├── logo.svg
│   └── taza.svg
├── .editorconfig                 Reglas de formato comunes
├── .htmlhintrc                   Reglas de validación de HTML
├── index.html                    Página de inicio
├── carta.html                    Carta de productos y precios
├── pagina-desordenada.html       Página mal formateada, para practicar
├── prueba.html                   Archivo vacío para pruebas
└── README.md
```

## Cómo se abre

1. Abre Visual Studio Code.
2. Selecciona **Archivo > Abrir carpeta** y elige `cafeteria-web`. También puedes ejecutar `code .` desde una terminal situada en esa carpeta.
3. Instala las [extensiones](#extensiones) cuando VS Code lo sugiera.
4. Haz clic derecho sobre `index.html` y elige **Open with Live Server** (o pulsa **Go Live** en la barra de estado). La página se abre en el navegador, normalmente en `http://127.0.0.1:5500`, y se recarga al guardar.

Sin Live Server, basta con abrir `index.html` con doble clic en el navegador (sin recarga automática).

## Extensiones

### Recomendadas por el proyecto

Están declaradas en `.vscode/extensions.json`.

| Extensión | Identificador | Para qué sirve |
| --- | --- | --- |
| Live Server | `ritwickdey.LiveServer` | Servidor local con recarga automática |
| HTMLHint | `HTMLHint.vscode-htmlhint` | Valida el HTML según `.htmlhintrc` |
| Prettier | `esbenp.prettier-vscode` | Formatea el código al guardar |

### Adicional

| Extensión | Identificador | Para qué sirve |
| --- | --- | --- |
| EditorConfig | `EditorConfig.EditorConfig` | Necesaria para que VS Code aplique `.editorconfig` |

### Cómo instalarlas

**Desde la recomendación:** al abrir la carpeta, acepta el aviso de instalar las extensiones recomendadas.

**Desde el panel de extensiones:** pulsa `Ctrl+Shift+X`, escribe `@recommended` e instala las del espacio de trabajo. EditorConfig hay que buscarla por su nombre.

**Desde la terminal:**

```powershell
code --install-extension ritwickdey.LiveServer
code --install-extension HTMLHint.vscode-htmlhint
code --install-extension esbenp.prettier-vscode
code --install-extension EditorConfig.EditorConfig
```

## Tareas disponibles

Se definen en `.vscode/tasks.json` y se ejecutan desde **Terminal > Ejecutar tarea…** Los comandos están pensados para PowerShell en Windows.

| Tarea | Comando | Qué hace |
| --- | --- | --- |
| **Listar HTML** | `Get-ChildItem *.html` | Muestra los archivos HTML de la carpeta principal |
| **Comprimir proyecto** | `tar -czf ../cafeteria-web.tar.gz .` | Comprime todo el proyecto en `cafeteria-web.tar.gz`, en la carpeta superior. Es la tarea de compilación predeterminada (`Ctrl+Shift+B`) |
| **Preparar entrega** | (tarea compuesta) | Ejecuta en orden **Listar HTML** y después **Comprimir proyecto** |
| **Aviso de proyecto** | `echo Proyecto cafeteria-web listo` | Muestra un aviso. Se ejecuta sola al abrir la carpeta |

Para que **Aviso de proyecto** se ejecute al abrir la carpeta, hay que confiar en el espacio de trabajo y permitir las tareas automáticas (`Ctrl+Shift+P` > **Tareas: Administrar tareas automáticas**).

## Configuración del proyecto

### Editor (`.vscode/settings.json`)

- Tamaño de letra: 15
- Tabulación: 2 espacios
- Ajuste de línea activado
- Guardado automático desactivado
- Formateo al guardar con Prettier
- Tema: Dark Modern

> **Aviso:** al guardar `pagina-desordenada.html` o `css/desordenado.css`, Prettier los reformatea. Si quieres conservar el desorden para practicar, usa **Archivo: Guardar sin formato**.

### Formato (`.editorconfig`)

Espacios (2), finales de línea LF, codificación UTF-8 y línea en blanco al final de cada archivo.

### Validación (`.htmlhintrc`)

Exige etiquetas y atributos en minúsculas, valores entre comillas dobles, `doctype` al principio, etiquetas bien emparejadas, caracteres especiales escapados, identificadores únicos, atributos `src` no vacíos, atributos sin duplicar y presencia de `<title>`.

### Fragmentos de código (`.vscode/cafeteria.code-snippets`)

| Prefijo | Qué inserta | Lenguajes |
| --- | --- | --- |
| `cafe-pagina` | Página completa con cabecera, menú y pie | HTML |
| `cafe-tarjeta` | Tarjeta de producto con nombre, descripción y precio | HTML |
| `cafe-cabecera` | Comentario con autor, fecha y descripción | HTML, CSS, JavaScript |

## Versiones del entorno y las herramientas

Versiones comprobadas en el equipo de desarrollo el 27/11/2026. No son requisitos mínimos.

### Entorno

| Componente | Versión |
| --- | --- |
| Sistema operativo | Windows 11 Pro 10.0.26300 |
| Visual Studio Code | 1.148.0 (x64) |
| Windows PowerShell | 5.1.26100.9818 |

### Extensiones

| Extensión | Versión |
| --- | --- |
| Live Server | 5.7.10 |
| HTMLHint | 1.17.0 |
| Prettier | 12.4.0 |
| EditorConfig | 0.18.2 |

### Navegadores disponibles

| Navegador | Versión |
| --- | --- |
| Google Chrome | 158.0.8127.37 |
| Microsoft Edge | 158.0.4370.45 |
| Mozilla Firefox | 160.0.1 |

Node.js (24.21.0) y npm (11.19.0) están instalados en el equipo, pero el proyecto no los necesita.
