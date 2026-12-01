# Recursos docentes

Web de recursos docentes construida con MkDocs Material.

Repositorio principal: https://github.com/5n7t99rb9d-web/recursos-docentes

## Trabajar desde Mac o Windows

El repositorio principal de GitHub contiene la versión compartida. Cada ordenador conserva su propia copia local; para recibir los cambios hay que actualizarla antes de editar.

### Antes de trabajar

Desde la carpeta del repositorio:

```bash
git switch main
git pull --ff-only
```

En GitHub Desktop, selecciona `main`, pulsa **Fetch origin** y, si aparece, **Pull origin**.

Si Git avisa de cambios locales o de ramas divergentes, conserva esos cambios y resuelve la situación antes de continuar. No sobrescribas la copia local con una descarga ZIP.

### Preparación inicial en Windows (PowerShell)

Si todavía no tienes el repositorio:

```powershell
git clone https://github.com/5n7t99rb9d-web/recursos-docentes.git
cd recursos-docentes
```

Dentro de la carpeta del repositorio, prepara el entorno una sola vez:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Para ver la web localmente:

```powershell
.\.venv\Scripts\python.exe -m mkdocs serve
```

Para comprobarla antes de subir cambios:

```powershell
.\.venv\Scripts\python.exe -m mkdocs build
```

Estos comandos no requieren activar el entorno ni cambiar la política de ejecución de PowerShell.

### Preparación inicial en macOS

Desde la carpeta del repositorio:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m mkdocs serve
```

## Materiales y publicación

Los materiales y las páginas se guardan en `docs/`. La navegación se configura en `mkdocs.yml`.

Física de 2.º de Bachillerato está en `docs/fisica/2-bach/`, Física y Química de 1.º en `docs/fisica-quimica/1-bach/` e Informática I en `docs/informatica-1/`.

Después de guardar y revisar una actualización, confirma y sube los cambios al repositorio principal. La acción **Publicar web** construye y publica GitHub Pages cuando se actualiza `main`. Comprueba que termine correctamente en la pestaña **Actions**.

Antes de cambiar de ordenador, sube los cambios pendientes; en el otro ordenador, actualiza la copia con **Pull origin** o `git pull --ff-only`. Los entornos `.venv/` y la web generada en `site/` son locales y no se sincronizan.

## Actualizar el generador de Física PAU

El banco y sus herramientas se mantienen en el proyecto local `Proyecto PAU`. La web usa el HTML generado en `docs/fisica/2-bach/apps/pau/simulacro.html`, enlazado desde Recursos PAU. El HTML contiene los enunciados, las fórmulas MathML, las figuras necesarias y el código del generador.

1. Actualiza y audita el banco en el proyecto de origen siguiendo su README. Desde esa carpeta, ejecuta `node scripts/generar_simulacro.cjs`. El script lee `banco/banco_piloto.json` y la configuración del modelo y de la práctica en `configuracion/`.
2. Desde la raíz de este repositorio, reemplaza el HTML por el nuevo resultado:

   ```powershell
   $proyectoPAU = 'C:\Users\Ayacasa\Documents\Proyecto PAU'
   Copy-Item -LiteralPath (Join-Path $proyectoPAU 'prototipo/simulacro.html') -Destination 'docs/fisica/2-bach/apps/pau/simulacro.html'
   py -m mkdocs build
   ```

3. Abre Recursos PAU desde el menú de Física. Comprueba los tres modos, la selección de bloques, los recuentos del banco, las referencias de origen, las fórmulas, las figuras y el botón Guardar como PDF en escritorio y móvil. Mantén en el proyecto de origen los PDF, el banco JSON, los scripts y la auditoría.

Antes de subir el HTML al repositorio público, revisa las condiciones de reutilización de las fuentes según `PLAN_IMPLEMENTACION.md` y `AUDITORIA.md` del proyecto de origen. La revisión inicial dejó pendiente la confirmación para redistribuir enunciados y figuras.
