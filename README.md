# Odoo Community Migration: 14.0 → 19.0 (OpenUpgrade, Windows & PyCharm)

Guía técnica, scripts en PowerShell y bitácora de resolución de incidencias reales para migrar una base de datos de **Odoo Community Edition** paso a paso desde la versión **14.0 hasta la 19.0** utilizando **OCA/OpenUpgrade** en un entorno local **Windows + PostgreSQL**.

---

## Arquitectura de la Migración

```text
[Odoo 14.0] ──(PG 11)──> [Odoo 15.0] ──(PG 11)──> [Odoo 16.0] ──(PG 11)──> [Odoo 17.0]
                                                                                │
                                                                    (pg_dump / pg_restore)
                                                                                ▼
                                                   [Odoo 19.0] <──(PG 17)── [Odoo 18.0]
```

* **Estrategia de núcleo limpio:** Se migra el núcleo estándar (`base`, `account`, `sale`, `stock`, `purchase`, `project`, `l10n_es`) sin módulos de terceros en versiones intermedias para evitar dependencias de ramas y rupturas XML, instalando los módulos OCA (`web_responsive`) al alcanzar la versión destino.

---

## 1. Flujo Estándar por Salto de Versión (`XX.0 → YY.0`)

### A. Preparar el entorno virtual y OpenUpgrade (`YY.0`)
1. Apagar el servidor de Odoo de origen (`XX.0`) para liberar la base de datos.
2. Activar el entorno virtual (`venv`) de destino e instalar/actualizar `openupgradelib`:
   ```powershell
   python -m pip install --upgrade git+https://github.com
   ```
3. Clonar la rama correspondiente de OpenUpgrade (`YY.0`):
   ```powershell
   git clone --depth 1 --branch <YY>.0 https://github.com "<RUTA_OPENUPGRADE>\OpenUpgrade-<YY>.0"
   ```

### B. Clonar la base de datos de origen a destino
* **Saltos en PostgreSQL 11 (`14 → 15 → 16 → 17`):**
  ```powershell
  $env:PGPASSWORD = "<DB_PASSWORD>"
  & "C:\Program Files\PostgreSQL\11\bin\createdb.exe" -U <DB_USER> -p 5433 -T Odoo-<XX>_Migracion Odoo-<YY>_Migracion
  ```
* **Saltos en PostgreSQL 17 (`17 → 18 → 19`):**
  *(Requiere migrar el motor de PostgreSQL 11 a PostgreSQL 12+ en el salto a v18 mediante `pg_dump` / `pg_restore`).*
  ```powershell
  $env:PGPASSWORD = "<DB_PASSWORD>"
  & "C:\Program Files\PostgreSQL\17\bin\createdb.exe" -U <DB_USER> -p 5437 -T Odoo-<XX>_Migracion Odoo-<YY>_Migracion
  ```

### C. Plantilla del archivo de configuración (`upgrade_<YY>.conf`)
```ini
[options]
admin_passwd = <ADMIN_PASSWD>
bin_path = C:\Program Files\wkhtmltopdf\bin
db_host = localhost
db_port = <5433_O_5437>
db_user = <DB_USER>
db_password = <DB_PASSWORD>
pg_path = C:\Program Files\PostgreSQL\<11_O_17>\bin
data_dir = <RUTA_DATA_DIR_ODOO>
dbfilter = ^Odoo-<YY>_Migracion$
logfile = <RUTA_LOGS>\upgrade_<YY>.log
addons_path = <RUTA_ODOO_YY>\addons,<RUTA_ODOO_YY>\odoo\addons,<RUTA_OPENUPGRADE>\OpenUpgrade-<YY>.0
server_wide_modules = base,web,openupgrade_framework
upgrade_path = <RUTA_OPENUPGRADE>\OpenUpgrade-<YY>.0\openupgrade_scripts\scripts
http_port = 80<YY>
```

### D. Script de ejecución PowerShell (`migrate_<XX>_to_<YY>.ps1`)
```powershell
chcp 65001
$env:PYTHONUTF8 = 1

python <RUTA_ODOO_YY>\odoo-bin `
  -d Odoo-<YY>_Migracion `
  -u all `
  --stop-after-init `
  -c "<RUTA_ODOO_YY>\debian\upgrade_<YY>.conf" `
  --upgrade-path="<RUTA_OPENUPGRADE>\OpenUpgrade-<YY>.0\openupgrade_scripts\scripts" `
  --logfile=
```
*(Nota: `--logfile=` vacío imprime la salida directamente en consola. Si se usa archivo de log, monitorizar en otra pestaña con `Get-Content "<RUTA_LOGS>\upgrade_<YY>.log" -Tail 25 -Wait`).*

---

## 2. Comandos de Rescate y Operación

### Arrancar la base migrada en modo normal (desactivando OpenUpgrade al vuelo)
```powershell
python <RUTA_ODOO_YY>\odoo-bin -c "<RUTA_ODOO_YY>\debian\upgrade_<YY>.conf" --load=base,web --logfile=
```

### Reparar módulos de negocio pendientes (`KeyError: 'sale.order'`)
```powershell
chcp 65001
$env:PYTHONUTF8 = 1

python <RUTA_ODOO_YY>\odoo-bin `
  -d Odoo-<YY>_Migracion `
  -u sale,account,stock,purchase `
  --stop-after-init `
  -c "<RUTA_ODOO_YY>\debian\upgrade_<YY>.conf" `
  --upgrade-path="<RUTA_OPENUPGRADE>\OpenUpgrade-<YY>.0\openupgrade_scripts\scripts" `
  --logfile=
```

### Reiniciar una migración fallida desde cero (cerrando conexiones bloqueadas)
```powershell
$env:PGPASSWORD = "<DB_PASSWORD>"

# 1. Terminar sesiones activas en PostgreSQL
& "<PG_BIN>\psql.exe" -U <DB_USER> -p <PUERTO> -d postgres -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'Odoo-<YY>_Migracion';"

# 2. Borrar y volver a clonar limpia desde la versión anterior
& "<PG_BIN>\dropdb.exe" -U <DB_USER> -p <PUERTO> --if-exists Odoo-<YY>_Migracion
& "<PG_BIN>\createdb.exe" -U <DB_USER> -p <PUERTO> -T Odoo-<XX>_Migracion Odoo-<YY>_Migracion

# 3. Limpiar log previo y relanzar
Remove-Item "<RUTA_LOGS>\upgrade_<YY>.log" -ErrorAction SilentlyContinue
.\migrate_<XX>_to_<YY>.ps1
```

---

## 3. Bitácora Técnica de Problemas y Soluciones por Tramo

### Problemas Transversales (Windows + Python + PostgreSQL)
* **Codificación de caracteres (`UnicodeDecodeError` / `cp1252`):** Windows usa `cp1252` por defecto, fallando al leer archivos `.po` y scripts en UTF-8. *Solución:* Ejecutar `chcp 65001` y `$env:PYTHONUTF8 = 1` antes de lanzar `odoo-bin`.
* **Bloqueos de base de datos (`UndefinedColumn: display_name`):** Un servidor web abierto o sesión de PostgreSQL activa impide que `dropdb` recree la base limpia tras un fallo, provocando que `pre-migration.py` reintente renombrar columnas ya migradas. *Solución:* Apagar el servidor web y ejecutar `pg_terminate_backend` antes de recrear la BD.
* **Compilación de dependencias en Python 3.11+ sobre Windows (`No module named 'pkg_resources'` / `cbor2`):** Versiones recientes de `setuptools` eliminan `pkg_resources` y paquetes antiguos fallan al compilar C++ en Windows. *Solución:* Instalar `"setuptools<70" wheel setuptools-scm` y usar binarios precompilados (`psycopg2-binary`, `cbor2>=5.4.6`).

### Salto 15.0 → 16.0
* **Silencio en consola durante módulos pesados (`sms`, `account`):** Al definir `logfile` en el `.conf`, la terminal queda en blanco mientras procesa índices. *Solución:* Verificar actividad con `Get-Process python` o usar `--logfile=`.

### Salto 16.0 → 17.0
* **Error de plan analítico en bases en español (`UserError: Debe existir un plan de 'Proyecto' y su id debe aparecer como analytic.project_plan`):** Odoo 17 exige este parámetro en `ir_config_parameter` antes de cargar los datos XML de `analytic`. *Solución (Pre-migración SQL):*
  ```sql
  INSERT INTO account_analytic_plan (name, default_applicability, create_uid, write_uid, create_date, write_date)
  SELECT '{"en_US": "Projects", "es_ES": "Proyectos"}', 'optional', 1, 1, NOW(), NOW()
  WHERE NOT EXISTS (SELECT 1 FROM account_analytic_plan);

  INSERT INTO ir_config_parameter (key, value, create_uid, write_uid, create_date, write_date)
  SELECT 'analytic.project_plan', (SELECT id::text FROM account_analytic_plan ORDER BY id ASC LIMIT 1), 1, 1, NOW(), NOW()
  ON CONFLICT (key) DO UPDATE SET value = EXCLUDED.value;
  ```
* **Módulos de negocio sin inicializar (`KeyError: 'sale.order'`):** Tras reanudar una migración interrumpida, módulos superiores quedaron en estado `to upgrade`. *Solución:* Forzar `-u sale,account,stock,purchase`.

### Salto 17.0 → 18.0
* **Incompatibilidad de motor PostgreSQL (`UndefinedFunction: no existe la función jsonb_path_query_first`):** Odoo 18 requiere **PostgreSQL 12+** (el entorno anterior corría sobre PostgreSQL 11). *Solución:* Migrar la base a PostgreSQL 17 mediante `pg_dump` / `pg_restore`.
* **Método faltante en `openupgradelib` (`AttributeError: module 'openupgradelib.openupgrade' has no attribute 'add_inherits_parent_xmlids'`):** La versión de PyPI estaba desactualizada respecto a v18. *Solución:* Instalar directamente desde `git+https://github.com`.
* **Conversión a `jsonb` en planes analíticos (`InvalidTextRepresentation: sintaxis de entrada no válida para tipo json: optional`):** `account_analytic_plan.default_applicability` pasa a `jsonb` en v18 y contenía texto plano. *Solución (Pre-migración SQL):*
  ```sql
  UPDATE account_analytic_plan
  SET default_applicability = to_jsonb(default_applicability)::text
  WHERE default_applicability IS NOT NULL
    AND left(default_applicability, 1) NOT IN ('{', chr(34));
  ```
* **Desfase de revisión menor entre código fuente de Odoo 18 y OpenUpgrade 18:**
  * `ValueError: External ID not found in the system: base.XCG`: Omitir referencia a `XCG` en `base/18.0.1.3/noupdate_changes.xml`.
  * `ValueError: External ID not found in the system: payment.payment_method_appota`: Omitir registro `payment_provider_xendit` en `payment/18.0.2.0/noupdate_changes.xml`.
  * `AttributeError: 'res.company' object has no attribute '_create_batch_payment_sequence'`: Proteger con `hasattr` en `account/18.0.1.3/post-migration.py`.
* **Validación contable estricta en `l10n_es` (`ValidationError: Tax Payable Account 475000... should be Receivable/Payable with Allow Reconciliation and Non Trade`):** Odoo 18 exige en `end-migration` que las cuentas de liquidación de IVA (`475%` y `470%`) tengan tipo acreedor/deudor, conciliación activa y `non_trade = TRUE`. *Solución (Pre-migración SQL):*
  ```sql
  UPDATE account_account
  SET account_type = 'liability_payable', reconcile = TRUE, non_trade = TRUE
  WHERE code_store::text LIKE '%475%';

  UPDATE account_account
  SET account_type = 'asset_receivable', reconcile = TRUE, non_trade = TRUE
  WHERE code_store::text LIKE '%470%';
  ```
* **Cambios funcionales verificados en UI:** Sustitución de `<tree>` por `<list>` y unificación de las columnas *Estado* y *Pago* en `account.move` (`status_in_payment`).

### Salto 18.0 → 19.0
* **Ejecución limpia sin incidencias:** Tras haber migrado el motor a **PostgreSQL 17** y normalizado las columnas `jsonb` y cuentas contables `l10n_es` en el salto a v18, la migración hacia **Odoo 19.0** (`migrate_18_to_19.ps1`) completó todos los módulos del núcleo estándar sin errores.
* **Post-migración:** Verificación funcional en el cliente web (`http://localhost:8019`) y habilitación de módulos de terceros OCA en su rama `19.0` (como `web_responsive` de `OCA/web`).


  
## 👩‍💻 Autora

**Lu Pinheiro**

Desarrolladora Full Stack · Integración de Sistemas · Inteligencia Artificial

**GitHub:** https://github.com/LucPinheiro

