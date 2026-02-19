# POWER-BI-MCP-INSTALACION

Guía paso a paso para conectar Claude con Power BI usando MCP.
📄 Cómo conectar Claude con Power BI usando MCP (guía paso a paso)

Cada vez más herramientas permiten trabajar con datos en lenguaje natural.
Una de las más potentes hoy es conectar Claude con Power BI.

Esto permite analizar modelos, crear medidas y explorar datos sin escribir DAX manualmente.

A continuación, el proceso completo para implementarlo.

1. Prerrequisitos

Antes de empezar, necesitás:

Power BI Desktop instalado

Claude Desktop instalado

Visual Studio Code (VS Code)

Un archivo .pbix (modelo de Power BI)

👉 Importante: esta integración funciona solo con Power BI Desktop.

2. ¿Qué es MCP?

MCP (Model Context Protocol) es un protocolo que permite conectar una IA con herramientas externas.

En este caso:

Claude no puede acceder a Power BI directamente

MCP actúa como intermediario

Permite que Claude interactúe con el modelo

Gracias a esto, Claude puede:

Leer tablas y relaciones

Ejecutar consultas DAX

Crear medidas

Modificar el modelo

3. Cómo funciona la integración

El flujo es el siguiente:

Usuario → Claude → MCP → Power BI → Respuesta


El usuario hace una pregunta

Claude interpreta el pedido

MCP ejecuta la acción en Power BI

Power BI devuelve los datos

Claude responde

4. Instalación del servidor MCP
Paso 1: instalar VS Code

Descargar Visual Studio Code

Instalarlo normalmente

Abrir la aplicación

Paso 2: instalar la extensión MCP

Dentro de VS Code:

Ir a la sección de extensiones

Buscar:

Power BI Modeling MCP Server


Instalar la extensión

👉 Esto instala el servidor MCP en tu computadora.

5. Obtener la ruta del servidor MCP

Este es el paso más importante.

Claude necesita saber dónde está el servidor.

Paso a paso

Abrí el explorador de archivos

En la barra superior escribí:

%USERPROFILE%\.vscode\extensions


Presioná Enter

Buscar la extensión

Dentro de esa carpeta, buscá una carpeta similar a:

analysis-services.powerbi-modeling-mcp-...

Entrar a la carpeta

Abrí:

server


Ahí vas a encontrar el archivo:

powerbi-modeling-mcp.exe

Copiar la ruta

Mantené presionada la tecla Shift

Hacé clic derecho sobre el archivo

Elegí:

👉 "Copiar como ruta"

Resultado

Se copiará algo como:

"C:\Ruta\A\Tu\Extension\server\powerbi-modeling-mcp.exe"

6. Preparar la ruta

Antes de usarla, hay que hacer dos ajustes:

1. Quitar las comillas

De:

"C:\Ruta\..."


A:

C:\Ruta\...

2. Duplicar las barras

De:

C:\Ruta\...


A:

C:\\Ruta\\...


👉 Esto es necesario para usarla en JSON.

7. Configurar Claude Desktop

Ahora hay que conectar Claude con el servidor MCP.

Paso 1: abrir configuración

Abrir Claude Desktop

Ir a Settings

Ir a Developer

Seleccionar "Edit Config"

Paso 2: agregar configuración

Agregar lo siguiente:

{
  "mcpServers": {
    "powerbi-modeling-mcp": {
      "command": "C:\\Ruta\\A\\Tu\\Extension\\server\\powerbi-modeling-mcp.exe",
      "args": ["--start"],
      "type": "stdio"
    }
  }
}

Paso 3: reiniciar Claude

Cerrar completamente la aplicación

Volver a abrirla

👉 Este paso es obligatorio.

8. Conectar con Power BI
Paso 1

Abrir Power BI Desktop

Paso 2

Abrir un archivo .pbix

Paso 3

Dejar Power BI abierto

Paso 4

En Claude, escribir:

Connect to open Power BI report in desktop

9. Verificar que funciona

Podés probar:

Show me all tables
List all measures
Show relationships


👉 Si responde, la conexión está activa.

10. Qué podés hacer con esta integración

Una vez conectado, podés usar lenguaje natural para trabajar el modelo.

Crear medidas
Create a measure for total sales last 30 days

Analizar errores
Why is this measure returning blank?

Documentar el modelo
Describe all tables and relationships

Organizar datos

Crear carpetas de medidas

Ocultar columnas

Mejorar nombres

👉 Esto reduce mucho el tiempo en tareas repetitivas.

11. Problemas comunes
Claude no detecta Power BI

Power BI no está abierto

No hay .pbix

Error en la configuración

Ruta mal copiada

No duplicaste \\

No reiniciaste Claude

MCP no funciona

Extensión no instalada

Ruta incorrecta

12. Limitaciones

Solo funciona con Power BI Desktop

No funciona en Power BI Service

No es multiusuario

Depende de herramientas externas

13. Conclusión

Integrar Claude con Power BI cambia la forma de analizar datos.

Pasás de escribir DAX a hacer preguntas.

No reemplaza el conocimiento técnico, pero sí reduce el tiempo y la fricción.

14. Cierre para LinkedIn

Integrar IA en herramientas de análisis no es el futuro, es el presente.

La diferencia ya no está en saber usar la herramienta,
sino en cómo interactuás con los datos.

Si estás trabajando con Power BI, esto puede cambiar tu flujo de trabajo.
