# [feat] Nueva app `strategic_objectives` — Catálogo de Objetivos Estratégicos

## Lo que requiere la gerencia

La gerencia necesita poder clasificar las acciones de mejora (peticiones de empleados, acciones correctivas, PDCAs) según los objetivos estratégicos de la empresa. Actualmente no existe un catálogo centralizado de objetivos en el sistema, lo que impide medir el impacto de las acciones de mejora sobre la dirección estratégica del negocio.

## Beneficios esperados

- Clasificar cualquier acción del sistema (petición de empleado, PDCA, incidencia de calidad) bajo un objetivo estratégico específico.
- Generar reportes de impacto: cuántas acciones contribuyen a cada objetivo.
- Sentar la base para el módulo de KPIs de involucramiento del empleado.
- Catálogo mantenido por administradores, sin necesidad de código nuevo para agregar o modificar objetivos.

## Funcionalidad y features

- CRUD completo de `StrategicObjective` vía Django Admin.
- Campos: código corto (ej. `SEG`, `CAL`, `COST`), nombre, descripción, activo/inactivo, orden de visualización.
- Usable como FK desde otras apps (`employee_voices`, `pdcas`, `qcs_issues`).

## Propuesta

Crear una app Django mínima llamada `strategic_objectives` con un único modelo, su migración y registro en admin. No requiere vistas públicas ni URLs propias en esta fase. Es un prerequisito para `employee_voices` (Issue #3).

---

## Especificación para desarrollar el software

### App nueva: `strategic_objectives`

Registrar en `fmtto/settings.py` (`INSTALLED_APPS`).

#### `strategic_objectives/models.py`

```python
class StrategicObjective(models.Model):
    name        = models.CharField(max_length=100)
    code        = models.CharField(max_length=10, unique=True)  # ej. "SEG", "CAL", "COST"
    description = models.TextField(blank=True)
    is_active   = models.BooleanField(default=True)
    order       = models.PositiveIntegerField(default=0)

    class Meta:
        ordering = ['order', 'code']

    def __str__(self):
        return f"{self.code} — {self.name}"
```

#### `strategic_objectives/admin.py`

```python
@admin.register(StrategicObjective)
class StrategicObjectiveAdmin(admin.ModelAdmin):
    list_display  = ['code', 'name', 'is_active', 'order']
    list_editable = ['is_active', 'order']
    list_filter   = ['is_active']
    search_fields = ['code', 'name']
```

#### Archivos a crear

- `strategic_objectives/__init__.py`
- `strategic_objectives/apps.py`
- `strategic_objectives/models.py`
- `strategic_objectives/admin.py`
- `strategic_objectives/migrations/0001_initial.py` (generado con `makemigrations`)

#### Verificación

```bash
python manage.py makemigrations strategic_objectives
python manage.py migrate
# Abrir /admin/strategic_objectives/ y crear un objetivo de prueba
```
