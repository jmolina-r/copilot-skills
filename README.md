# copilot-skills

Skills para GitHub Copilot (estándar Agent Skills).

## Skills

| Skill | Qué hace |
|---|---|
| `powerbi-storytelling` | Diseña reportes de Power BI con storytelling a partir de un modelo estrella: define la historia, elige los visuales adecuados, entrega primero un mockup para aprobar y luego la especificación de construcción. |

---

## Instalación en Windows con GitHub Copilot

### 1. Requisitos

- **Visual Studio Code** actualizado → https://code.visualstudio.com
- Extensión **GitHub Copilot** (incluye Copilot Chat) instalada y con sesión iniciada con una cuenta con suscripción activa.
- **Git para Windows** (solo para las opciones con `git`) → https://git-scm.com/download/win
- En el panel de chat de Copilot, usar el modo **Agent** (las skills no funcionan en modo Ask).

### 2. Elegir cómo instalar

Hay dos formas. Usa la **opción A** si quieres la skill disponible en todos tus proyectos (recomendado), o la **opción B** si solo la usarás dentro de este repo.

#### Opción A — Instalación personal (todos los proyectos)

La skill se copia a `C:\Users\<tu_usuario>\.copilot\skills\`.

**Con PowerShell** (abre *Windows PowerShell* y pega):

```powershell
# Carpeta donde Copilot busca las skills personales
$dest = "$env:USERPROFILE\.copilot\skills"
New-Item -ItemType Directory -Force -Path $dest | Out-Null

# Descarga el repo en una carpeta temporal y copia la skill
git clone https://github.com/jmolina-r/copilot-skills.git "$env:TEMP\copilot-skills"
Copy-Item -Recurse -Force "$env:TEMP\copilot-skills\.github\skills\powerbi-storytelling" $dest

# Limpia la carpeta temporal
Remove-Item -Recurse -Force "$env:TEMP\copilot-skills"
```

**Sin Git (descarga manual):**

1. En esta página de GitHub, presiona **Code → Download ZIP**.
2. Descomprime el ZIP.
3. Abre la carpeta `.github\skills\` del ZIP descomprimido.
   - Si no ves `.github`, en el Explorador de archivos activa **Vista → Mostrar → Elementos ocultos**.
4. Copia la carpeta `powerbi-storytelling` a `C:\Users\<tu_usuario>\.copilot\skills\`.
   - Si no existe la carpeta `.copilot` o `skills`, créala. Puedes pegar `%USERPROFILE%` en la barra de direcciones del Explorador para llegar a tu carpeta de usuario.

La ruta final debe quedar exactamente así:

```
C:\Users\<tu_usuario>\.copilot\skills\powerbi-storytelling\SKILL.md
```

> ⚠️ No cambies el nombre de la carpeta `powerbi-storytelling`: debe coincidir con el campo `name` del `SKILL.md`.

#### Opción B — Usarla solo dentro de este repo

```powershell
git clone https://github.com/jmolina-r/copilot-skills.git
code copilot-skills
```

Copilot detecta automáticamente las skills en `.github/skills/` al abrir el repo en VS Code.

Para usarla en otro repo tuyo (por ejemplo, el de tu proyecto de Power BI), copia la carpeta `.github\skills\powerbi-storytelling` a la misma ruta dentro de ese repo y haz commit: así queda compartida con todo tu equipo.

### 3. Verificar que Copilot la ve

1. Cierra y vuelve a abrir VS Code.
2. Abre el chat de Copilot (`Ctrl + Alt + I`) y selecciona el modo **Agent**.
3. Escribe `/skills` → debe aparecer **powerbi-storytelling** en la lista.

### 4. Usarla

- Escribe `/powerbi-storytelling` en el chat, o
- Pide algo como: *"Ayúdame a diseñar un reporte de ventas con mi modelo estrella"*; Copilot la carga sola cuando la tarea coincide.

La skill te hará algunas preguntas de contexto, leerá tu modelo, propondrá la historia y te entregará **primero un mockup** para aprobar antes de la especificación de construcción.

### 5. (Opcional) Conectarla a tu modelo con el MCP de Power BI

Para que la skill lea tu modelo estrella directamente (tablas, relaciones y medidas) en vez de que tengas que describirlo:

1. En VS Code, abre Extensiones (`Ctrl + Shift + X`) e instala **Power BI Modeling MCP Server** (de Microsoft).
2. Abre tu archivo `.pbix` / `.pbip` en **Power BI Desktop**.
3. En el chat de Copilot (modo Agent) escribe: *"Conéctate a 'MiModelo' en Power BI Desktop"*.
4. Luego usa `/powerbi-storytelling` normalmente.

> El MCP de modelado puede crear y editar medidas, pero no páginas del reporte: las páginas se arman en Power BI Desktop siguiendo la especificación que entrega la skill.

### 6. Actualizar la skill

Cuando haya cambios en este repo:

- **Opción A:** vuelve a ejecutar el bloque de PowerShell (sobrescribe la versión anterior), o repite la descarga manual.
- **Opción B:** dentro de la carpeta del repo ejecuta `git pull`.

### Solución de problemas

| Problema | Qué revisar |
|---|---|
| No aparece en `/skills` | Que la ruta sea exactamente `...\.copilot\skills\powerbi-storytelling\SKILL.md` (no una carpeta extra dentro de otra) y reinicia VS Code. |
| Copilot no usa la skill | Que estés en modo **Agent** y no en Ask; prueba llamarla directo con `/powerbi-storytelling`. |
| No existe la opción de skills | Actualiza VS Code y la extensión GitHub Copilot a la última versión. En cuentas de empresa, el administrador podría tener funciones de Copilot desactivadas. |
| `git` no se reconoce en PowerShell | Instala Git para Windows y abre una nueva ventana de PowerShell, o usa la descarga manual. |
