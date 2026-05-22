# [feat] PDCA v2 — State Machine, Verificación de Resultados, Tablero de Acciones y Reportes

## Lo que requiere la gerencia

El proceso PDCA es la columna vertebral del seguimiento de acciones de mejora en planta. Sin embargo, el sistema actual tiene limitaciones que impiden un seguimiento riguroso:

1. **No hay etapa formal de verificación**: cuando se marca una acción como "en validación", no existe un paso estructurado donde alguien del equipo confirme que la acción realmente funcionó antes de cerrar el PDCA.
2. **Los responsables no tienen visibilidad**: no hay una vista donde un responsable de acciones pueda ver todo lo que tiene pendiente.
3. **No hay métricas ni reportes**: no se puede medir cuántos PDCAs se abren, cuántos se cierran a tiempo, ni cuál es el tiempo promedio de resolución por línea.
4. **El estado es un campo libre**: cualquier usuario puede cambiar el estado a cualquier valor sin validación, rompiendo el flujo del proceso.

## Beneficios esperados

- Garantizar que toda acción correctiva pase por verificación de resultados antes de cerrarse.
- Dar a cada responsable de acción una vista clara de sus compromisos pendientes y vencidos.
- Que la gerencia pueda ver métricas de desempeño del proceso PDCA por línea, turno e indicador.
- Estandarizar el flujo del proceso mediante una máquina de estados que valida cada transición.

## Funcionalidad y features

- **State machine**: transiciones explícitas con botones de acción (no dropdown libre).
  - PENDING → COMPLETED → VERIFIED → CLOSED
  - Cualquier estado activo → CANCELLED
  - COMPLETED / VERIFIED → PENDING (reapertura)
- **Etapa de verificación**: nuevo estado `VERIFIED` con campos `verified_by`, `date_verified`, `verification_remarks`.
- **Tablero de Acciones** (`/pdcas/my-actions/`): lista de PDCAs donde el usuario autenticado es `owner`, con filtros y indicador de vencidos.
- **Reportes** (`/pdcas/reports/`): métricas por línea, turno, estado, indicador; tiempo promedio de cierre; exportación CSV.
- **Admin básico**: registro del modelo en Django Admin.

## Propuesta

Modificar la app `pdcas` existente para: (1) agregar el estado `VERIFIED` y los campos de verificación al modelo, (2) reemplazar el dropdown de estado por vistas HTMX de transición dedicadas, (3) agregar las vistas de tablero y reportes.

Se sigue el patrón establecido en `cpoints` (ChangePoint), que ya implementa state machine con métodos explícitos (`complete()`, `review()`, `close()`, `cancel()`).

---

## Especificación para desarrollar el software

### Contexto del código existente

- Modelo principal: `pdcas/models.py` — clase `Pdca`
- Estados actuales: `PENDING`, `COMPLETED`, `CLOSED`, `CANCELLED`
- El estado actual se cambia vía dropdown en `PdcaUpdateForm` (`pdcas/forms.py`)
- Patrón de referencia para state machine: `cpoints/models.py` — clase `ChangePoint`
- Vistas existentes: `PdcaList`, `PdcaDetail`, `PdcaCreate`, `PdcaUpdate`, `PdcaDelete` en `pdcas/views.py`
- Exportación CSV: `pdcas/views_download.py`

### 1. Cambios al modelo (`pdcas/models.py`)

#### Nuevos estados (internos en inglés, display en español)

```python
class State(models.TextChoices):
    PENDING   = 'PENDING',   'A En Progreso'
    COMPLETED = 'COMPLETED', 'B En Validación'
    VERIFIED  = 'VERIFIED',  'C Verificado'    # NUEVO
    CLOSED    = 'CLOSED',    'D Cerrada'
    CANCELLED = 'CANCELLED', 'Z Cancelada'

ACTIVE_STATES = [State.PENDING, State.COMPLETED, State.VERIFIED]
```

#### Nuevos campos

```python
verified_by          = models.ForeignKey('employees.Employee', null=True, blank=True,
                           on_delete=models.SET_NULL, related_name='pdca_verified_by')
date_verified        = models.DateTimeField(null=True, blank=True)
verification_remarks = models.TextField(null=True, blank=True)
```

#### Métodos de transición (siguiendo patrón ChangePoint)

```python
def complete(self):
    if self.state != State.PENDING:
        raise ValueError("Solo se puede completar un PDCA en progreso.")
    self.state = State.COMPLETED
    self.save()

def verify(self, verified_by, remarks=""):
    if self.state != State.COMPLETED:
        raise ValueError("Solo se puede verificar un PDCA en validación.")
    self.state = State.VERIFIED
    self.verified_by = verified_by
    self.date_verified = timezone.now()
    self.verification_remarks = remarks
    self.save()

def close(self):
    if self.state != State.VERIFIED:
        raise ValueError("Solo se puede cerrar un PDCA verificado.")
    self.state = State.CLOSED
    self.date_closed = timezone.now()
    self.save()

def cancel(self):
    if self.state not in self.ACTIVE_STATES:
        raise ValueError("El PDCA ya está cerrado o cancelado.")
    self.state = State.CANCELLED
    self.date_closed = timezone.now()
    self.save()

def reopen(self):
    if self.state not in [State.COMPLETED, State.VERIFIED]:
        raise ValueError("Solo se puede reabrir un PDCA en validación o verificado.")
    self.state = State.PENDING
    self.date_closed = None
    self.save()
```

### 2. Formularios (`pdcas/forms.py`)

- **`PdcaUpdateForm`**: eliminar `state` de los campos. Mantener: `name`, `description`, `indicator`, `rank`, `owner`, `date_due`, `cause`, `cause_type`, `action`, `remarks`.
- **Nuevo `PdcaVerifyForm`**: campos `verified_by` (FK Employee filtrado por LinePdcaMember de la línea), `verification_remarks`.

### 3. Vistas HTMX de transición (`pdcas/views.py`)

Cada vista es un POST que llama al método del modelo correspondiente y retorna el bloque de estado actualizado del PDCA (para que HTMX lo reemplace inline en `detail.html`).

```python
@require_POST
@login_required
def hx_complete(request, pk):
    pdca = get_object_or_404(Pdca, pk=pk)
    pdca.complete()
    # retorna partial con el nuevo estado

@require_POST
@login_required
def hx_verify(request, pk):
    pdca = get_object_or_404(Pdca, pk=pk)
    form = PdcaVerifyForm(request.POST)
    if form.is_valid():
        pdca.verify(verified_by=form.cleaned_data['verified_by'],
                    remarks=form.cleaned_data['verification_remarks'])
    # retorna partial

@require_POST
@login_required
def hx_close(request, pk):
    pdca = get_object_or_404(Pdca, pk=pk)
    pdca.close()

@require_POST
@login_required
def hx_cancel(request, pk):
    pdca = get_object_or_404(Pdca, pk=pk)
    pdca.cancel()

@require_POST
@login_required
def hx_reopen(request, pk):
    pdca = get_object_or_404(Pdca, pk=pk)
    pdca.reopen()
```

### 4. Vista Tablero de Acciones

```python
class ActionBoard(LoginRequiredMixin, ListView):
    model = Pdca
    template_name = 'pdcas/action_board.html'
    context_object_name = 'pdcas'

    def get_queryset(self):
        return (Pdca.objects
                .filter(owner=self.request.user.employee)
                .filter(state__in=Pdca.ACTIVE_STATES)
                .select_related('line_shift_record__production_line', 'owner')
                .order_by('date_due'))
```

- Filtros: `?line=<id>`, `?state=<state>`, `?overdue=1`
- Mostrar badge rojo si `is_overdue`

### 5. Vista Reportes

```python
class PdcaReports(LoginRequiredMixin, TemplateView):
    template_name = 'pdcas/reports.html'

    def get_context_data(self, **kwargs):
        # Agrupar por línea: total, abiertos, cerrados, % a tiempo
        # Tiempo promedio de cierre: Avg(date_closed - date_created) para cerrados
        # Filtros: ?line=, ?indicator=, ?date_from=, ?date_to=
```

- Exportación CSV: agregar ruta a `views_download.py` siguiendo patrón existente.

### 6. URLs nuevas (`pdcas/urls.py`)

```python
path('my-actions/',          ActionBoard.as_view(),    name='action_board'),
path('reports/',             PdcaReports.as_view(),    name='reports'),
path('<int:pk>/complete/',   hx_complete,              name='hx_complete'),
path('<int:pk>/verify/',     hx_verify,                name='hx_verify'),
path('<int:pk>/close/',      hx_close,                 name='hx_close'),
path('<int:pk>/cancel/',     hx_cancel,                name='hx_cancel'),
path('<int:pk>/reopen/',     hx_reopen,                name='hx_reopen'),
```

### 7. Template `pdcas/templates/pdcas/detail.html`

Reemplazar el dropdown de estado por botones de acción condicionales según el estado actual:

```html
<!-- Ejemplo de botones condicionales -->
{% if pdca.state == 'PENDING' %}
  <button hx-post="{% url 'pdcas:hx_complete' pdca.pk %}" ...>Marcar en Validación</button>
{% elif pdca.state == 'COMPLETED' %}
  <!-- Mostrar PdcaVerifyForm inline -->
  <button hx-post="{% url 'pdcas:hx_verify' pdca.pk %}" ...>Verificar Resultados</button>
{% elif pdca.state == 'VERIFIED' %}
  <button hx-post="{% url 'pdcas:hx_close' pdca.pk %}" ...>Cerrar</button>
{% endif %}
{% if pdca.state in active_states %}
  <button hx-post="{% url 'pdcas:hx_cancel' pdca.pk %}" ...>Cancelar</button>
{% endif %}
```

### 8. Admin (`pdcas/admin.py`)

```python
@admin.register(Pdca)
class PdcaAdmin(admin.ModelAdmin):
    list_display  = ['id', 'name', 'state', 'owner', 'date_due', 'is_overdue',
                     'line_shift_record']
    list_filter   = ['state', 'indicator', 'rank',
                     'line_shift_record__production_line']
    search_fields = ['name', 'description', 'owner__user__first_name']
    readonly_fields = ['date_created', 'date_updated', 'date_closed',
                       'date_verified', 'verified_by']
```

### 9. Migración

```bash
python manage.py makemigrations pdcas
# Verificar que la migración: agrega VERIFIED a state choices, agrega 3 nuevos campos
python manage.py migrate
```

**Importante**: los PDCAs existentes en estado `COMPLETED` no deben migrar automáticamente a `VERIFIED`. El nuevo estado solo aplica hacia adelante.

### 10. Archivos a modificar/crear

| Archivo | Acción |
|---------|--------|
| `pdcas/models.py` | Modificar: nuevos estados, nuevos campos, métodos de transición |
| `pdcas/forms.py` | Modificar: eliminar `state` de `PdcaUpdateForm`; agregar `PdcaVerifyForm` |
| `pdcas/views.py` | Modificar: `PdcaUpdate` (limpiar lógica de estado); Agregar: hx_*, ActionBoard, PdcaReports |
| `pdcas/urls.py` | Modificar: agregar 7 nuevas rutas |
| `pdcas/admin.py` | Modificar: registrar `PdcaAdmin` |
| `pdcas/views_download.py` | Modificar: agregar exportación de reportes |
| `pdcas/templates/pdcas/detail.html` | Modificar: botones de transición |
| `pdcas/templates/pdcas/action_board.html` | Crear |
| `pdcas/templates/pdcas/reports.html` | Crear |
| `pdcas/migrations/` | Crear: nueva migración |

### Verificación end-to-end

```bash
# Correr tests existentes para verificar no hay regresiones
python manage.py test pdcas --settings=fmtto.test_settings

# Flujo manual:
# 1. Crear PDCA desde un LineShiftRecord existente
# 2. En detail.html: clic "Marcar en Validación" → estado cambia a COMPLETED
# 3. Clic "Verificar Resultados" → llenar form → estado cambia a VERIFIED
# 4. Clic "Cerrar" → estado cambia a CLOSED
# 5. Intentar saltar estados (complete → close directo) → debe lanzar error 400
# 6. Abrir /pdcas/my-actions/ como usuario con PDCAs asignados → ver solo los propios
# 7. Abrir /pdcas/reports/ → ver tabla con métricas
# 8. Exportar CSV de reportes
```
