# Instrucciones: Dogtor funcionando en tu laptop

Guía para que cada integrante del equipo instale el sistema **Dogtor: Veterinaria & Petcare**, cargue los
mismos datos de prueba que se usaron en los cinco prototipos y lo pueda estudiar.

- **Tiempo:** de 30 a 60 minutos la primera vez (lo más tardado es instalar SQL Server).
- **Sistema operativo:** Windows 10 u 11. Los scripts de instalación son de PowerShell.
- **Repositorio:** https://github.com/JECR2005/dogtor-veterinaria (público; la versión final está en la rama `develop`).

> Todos los datos de prueba son **ficticios** (clientes, mascotas, empleados, tickets). No hace falta
> pedirle a nadie su base de datos: el comando `cargar_datos_prueba` genera siempre los mismos datos.

---

## 1. Requisitos previos

| Programa | Versión | Para qué sirve |
|---|---|---|
| Git | cualquiera reciente | Descargar el proyecto y recibir cambios |
| Python | 3.12 o 3.13 (sirven de 3.10 a 3.13) | Ejecuta Django. Al instalar, marca **«Add python.exe to PATH»** |
| SQL Server | 2019, 2022 o 2025 (Express o Developer, gratuitos) | Base de datos del sistema |
| ODBC Driver for SQL Server | 18 (o 17) | Conecta Python con SQL Server |
| SQL Server Management Studio (SSMS) | opcional | Ver las tablas y los datos |
| Visual Studio Code | opcional | Leer y editar el código |

Además:

- Tu cuenta de Windows debe ser **administradora** del equipo (para instalar) y de SQL Server (el instalador
  de SQL Server Express lo hace así por defecto).
- **winget** (viene con Windows 10/11; si no está, instala o actualiza «Instalador de aplicación» desde
  Microsoft Store).
- Unos 6 GB libres en disco.

No tienes que instalar estos programas a mano: el paso 2 los instala por ti.

---

## 2. Instalar los programas y descargar el proyecto

Abre **PowerShell como administrador** (menú Inicio → escribe PowerShell → clic derecho → *Ejecutar como
administrador*) y pega:

```powershell
irm https://raw.githubusercontent.com/JECR2005/dogtor-veterinaria/develop/scripts/preparar_equipo.ps1 -OutFile $env:TEMP\preparar_equipo.ps1; powershell -ExecutionPolicy Bypass -File $env:TEMP\preparar_equipo.ps1
```

El script:

1. Revisa que la ventana sea de administrador y que exista winget.
2. Instala lo que falte: Git, Python 3.12, SQL Server 2022 Express (solo si no tienes ya una instancia),
   ODBC Driver 18 y SSMS. Lo que ya tengas instalado no se repite.
3. Deja el servicio de SQL Server iniciado y en arranque automático.
4. Descarga el proyecto en `Documentos\dogtor-veterinaria` (rama `develop`).

Cuando termine, **cierra esa ventana de administrador**.

> **Si el instalador de SQL Server falla con el código 1009** (el idioma de Windows no coincide con el
> formato regional): descarga SQL Server 2022 Express de la página de Microsoft, instálalo en modo
> **Básica**, acepta continuar en inglés y vuelve a ejecutar el comando de arriba.

---

## 3. Preparar el sistema (entorno, base de datos y datos de prueba)

Abre **PowerShell normal** (sin administrador) y pega:

```powershell
cd $HOME\Documents\dogtor-veterinaria; powershell -ExecutionPolicy Bypass -File scripts\instalar_local.ps1
```

El script hace 7 pasos y muestra `OK` en verde en cada uno:

| Paso | Qué hace |
|---|---|
| 1 | Revisa Python 3.10 a 3.13 |
| 2 | Revisa el ODBC Driver 18 (o 17) |
| 3 | Crea el entorno virtual `.venv` e instala las dependencias (`requirements-dev.txt`) |
| 4 | Crea el archivo `.env` con tu cuenta de Windows y una clave secreta nueva |
| 5 | Crea la base `Dogtor` y sus 26 tablas, vistas y disparadores (`bd/01_tablas.sql` y `bd/02_vistas.sql`) |
| 6 | Crea las tablas propias de Django (`migrate`) |
| 7 | Carga los datos de prueba (50 mascotas) y corre las pruebas de unidad |

Si un paso sale en rojo, revisa la sección 9 (problemas comunes).

---

## 4. Cargar todos los datos de prueba (volumen completo)

El paso 3 deja 50 mascotas. Para tener **los mismos datos que se usaron en las pruebas finales** (1,200
mascotas y 30 días de consultas firmadas y tickets pagados), borra y vuelve a crear la base y carga el volumen:

```powershell
cd $HOME\Documents\dogtor-veterinaria; .venv\Scripts\activate; python bd/ejecutar.py --recrear; python manage.py cargar_datos_prueba --mascotas 1200 --historial 30
```

- `bd/ejecutar.py --recrear` borra las tablas y las vuelve a crear (también las de Django). **Solo en tu laptop.**
- `cargar_datos_prueba` usa la semilla fija 2026: en todas las laptops salen exactamente los mismos datos.
- Se puede volver a ejecutar cuando quieras empezar de cero.

Qué datos quedan:

- Catálogos: especies, razas, servicios con los precios del local, productos, proveedores y lotes (vigentes,
  por caducar y vencidos).
- Clientes y mascotas, citas de hoy y de los próximos días, expedientes con consultas, vacunas y desparasitantes.
- Pedidos de compra, movimientos de inventario, tickets pagados y con saldo, y el corte de caja.
- Cuatro empleados con su cuenta de acceso (sección 5).

---

## 5. Iniciar el sistema

```powershell
cd $HOME\Documents\dogtor-veterinaria; .venv\Scripts\activate; python manage.py runserver
```

Abre en el navegador:

| Dirección | Qué es |
|---|---|
| http://127.0.0.1:8000/ | El sistema |
| http://127.0.0.1:8000/salud/ | Debe responder `{"estado": "ok"}` (la conexión a la base funciona) |
| http://127.0.0.1:8000/admin-local/ | Administración de Django (solo en local; necesita superusuario) |

Para detener el sistema: `Ctrl + C` en la ventana de PowerShell.

### Cuentas de prueba

Todas usan la contraseña **`Dogtor-Prueba-2026`** (es ficticia y está definida en `DATOS_PRUEBA_CONTRASENA`
del archivo `.env`).

| Usuario | Empleado ficticio | Rol |
|---|---|---|
| `administrador` | Andrés Duarte Ficticio | Administrador: todo el sistema, reportes, bitácora y usuarios |
| `veterinario` | Laura Medina Ficticia | Veterinario: agenda, expedientes y consultas |
| `estilista` | Mario Estrada Ficticio | Estilista: su agenda de estética |
| `recepcion` | Sofía Reyes Ficticia | Recepcionista: clientes, mascotas, citas y cobro |

Entra con cada una para ver cómo cambia el menú según el rol.

Opcional, para usar `admin-local`:

```powershell
cd $HOME\Documents\dogtor-veterinaria; .venv\Scripts\activate; python manage.py createsuperuser
```

---

## 6. Correr las pruebas automáticas

```powershell
cd $HOME\Documents\dogtor-veterinaria; .venv\Scripts\activate; pytest -m unidad
```

| Comando | Qué corre |
|---|---|
| `pytest -m unidad` | Pruebas de unidad (rápidas, no usan la base) |
| `pytest -m integracion` | Pruebas de integración (crean la base `test_Dogtor`) |
| `pytest -m sistema` | Pruebas de sistema TS-01 a TS-12 |
| `pytest` | Todas (tardan varios minutos) |
| `pytest --cov` | Todas, con el porcentaje de cobertura (meta ≥ 60 %) |
| `ruff check .` | Estilo y análisis estático del código |

Las pruebas crean y borran su propia base (`test_Dogtor`); **no tocan** tus datos de `Dogtor`.

---

## 7. Mantener tu copia al día

Cuando haya cambios en el repositorio:

```powershell
cd $HOME\Documents\dogtor-veterinaria; .venv\Scripts\activate; git pull; pip install -r requirements-dev.txt; python bd/ejecutar.py --recrear; python manage.py cargar_datos_prueba --mascotas 1200 --historial 30
```

`--recrear` borra los datos que hayas capturado a mano. Si quieres conservarlos, omite los dos últimos comandos
y ejecuta solo `python manage.py migrate`.

---

## 8. Cómo está organizado el proyecto (para estudiarlo)

| Carpeta | Contenido |
|---|---|
| `bd/` | Las 26 tablas, vistas, restricciones y disparadores en T-SQL (Django solo las usa) |
| `seguridad/` | Usuarios, roles, inicio de sesión y bitácora |
| `catalogos/` | Clientes, mascotas, empleados, servicios, productos y proveedores; aquí está `cargar_datos_prueba` |
| `agenda/` | Citas, agenda del día y su versión en PDF |
| `clinico/` | Expediente clínico, consultas, recetas y aplicaciones (vacunas y desparasitantes) |
| `inventario/` | Lotes, caducidades, movimientos y pedidos de compra |
| `ventas/` | Tickets, cobro, pagos y corte de caja |
| `recordatorios/` | Recordatorios de vacunas y citas |
| `reportes/` | Reportes del sistema y plantillas de PDF |
| `config/` | Configuración de Django (local, pruebas, producción) y direcciones |
| `templates/`, `static/` | Pantallas (HTML con Bootstrap 5), estilos y JavaScript |
| `tests/` | Pruebas de unidad, integración, sistema (`tests/sistema/README.md` tiene el índice) y carga |
| `scripts/` | Instalación, respaldos, tareas programadas y monitor |
| `docs/` | Decisiones técnicas y componentes |
| `docs/gestion/` | Sprints, evaluaciones P1 a P5, resultados de pruebas, riesgos, actas y guía de capacitación |

Buenos puntos de partida:

- `README.md`: descripción técnica completa (instalación manual, respaldos, Docker).
- `docs/gestion/guia_capacitacion.md`: cómo se usa el sistema, pantalla por pantalla.
- `docs/gestion/guion_aceptacion_P5.md`: recorrido completo de una jornada en el local.
- `docs/gestion/evaluacion_P5.md` y `docs/gestion/resultados_pruebas.md`: evaluación final y resultados.

---

## 9. Problemas comunes

| Síntoma | Solución |
|---|---|
| «la ejecución de scripts está deshabilitada en este sistema» | Usa el comando tal como está en la guía (`powershell -ExecutionPolicy Bypass -File ...`). |
| `No se encontró SQL Server en este equipo` | El servicio no existe o está detenido. Revisa con `Get-Service *SQL*`; inícialo con `Start-Service 'MSSQL$SQLEXPRESS'` (PowerShell como administrador) o vuelve a correr el paso 2. |
| `No se encontró Python 3.10 a 3.13` | Instala Python 3.12 desde https://www.python.org/downloads/ marcando «Add python.exe to PATH» y abre una ventana nueva de PowerShell. |
| `No hay ODBC Driver 17 ni 18` | Instala el ODBC Driver 18 desde https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server |
| `Login failed for user` | Tu cuenta de Windows no es administradora de SQL Server. Abre SSMS con una cuenta que sí lo sea y agrega la tuya como `sysadmin`, o pide ayuda al responsable de base de datos. |
| `Error: That port is already in use` | Ya hay un `runserver` abierto. Ciérralo o usa otro puerto: `python manage.py runserver 8001`. |
| `.venv\Scripts\activate` no funciona | Ejecuta antes `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y responde `S`. |
| `cargar_datos_prueba` dice «no se ejecuta en producción» | Estás usando una configuración que no es la local. Ejecuta el comando desde `manage.py` en tu laptop, sin cambiar `DJANGO_SETTINGS_MODULE`. |
| Quiero empezar de cero | `python bd/ejecutar.py --recrear; python manage.py cargar_datos_prueba --mascotas 1200 --historial 30` |

---

## 10. Reglas para trabajar con el repositorio

- **Nunca subas** el archivo `.env`, respaldos `.bak` ni la carpeta `logs/`: el `.gitignore` ya los excluye.
  El repositorio es público.
- Los datos que captures en tu laptop se quedan en tu laptop. Si necesitas compartir una base completa, hazlo
  por Drive o Teams, nunca por GitHub. Para restaurarla:
  `python scripts/respaldo.py restaurar RUTA\ARCHIVO.bak --base Dogtor`.
- Para proponer cambios, sigue `CONTRIBUTING.md` (rama desde `develop` y pull request).

### Opcional: entorno con https y pruebas de carga

No hacen falta para estudiar el sistema. El entorno con https en Docker Desktop (Nginx + Gunicorn) está en la
sección «Entorno con https en Docker» del `README.md`, y las pruebas de rendimiento (TS-04 a TS-06) en
`docs/gestion/carga/LEEME.md`. Necesitan:

```powershell
cd $HOME\Documents\dogtor-veterinaria; .venv\Scripts\activate; pip install -r requirements-carga.txt; python -m playwright install chromium
```
