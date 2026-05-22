# [feat] Nueva app `employee_voices` — Voz del Empleado: Peticiones de Trabajadores

> **Prerequisitos**: Issues #01 (`strategic_objectives`) y #02 (`pdcas` v2) deben estar completados antes de este.

## Lo que requiere la gerencia

La gerencia quiere medir el grado de involucramiento de los empleados en la mejora continua. Actualmente existe un proceso manual ("Peticiones de los Trabajadores") donde los trabajadores escriben sus problemas en PostIts físicos (con número de empleado, problema, línea, turno y fecha). El proceso pasa por etapas: respuesta inmediata del equipo PDCA, verificación de resultados y conclusión del empleado.

Este proceso debe digitalizarse para:
- Capturar las peticiones directamente en el sistema desde la estación del líder de producción.
- Dar seguimiento formal a cada petición a través de su ciclo de vida.
- Medir el involucramiento por línea, turno, mes y objetivo estratégico.
- Visualizar el estado de las peticiones en los dashboards de TV del piso de producción.

## Beneficios esperados

- **Para los empleados**: saben que su petición fue registrada, pueden ver en el TV si fue resuelta o está en proceso.
- **Para los líderes de producción**: proceso estructurado y digital que reemplaza los PostIts físicos.
- **Para el equipo PDCA**: integración directa con el sistema de PDCAs para asignar acciones.
- **Para la gerencia**: reportes de involucramiento por línea/turno/objetivo estratégico; métricas de satisfacción del empleado; base para el módulo de KPIs de "Voz del Empleado".

## Funcionalidad y features

1. **Registro en kiosco** (desde estación del líder): el empleado registra su petición y la autentica con su número + contraseña (PWE challenge). El contexto de línea, turno y fecha se auto-rellena.
2. **Respuesta del equipo**: categorización por `cause_type`, descripción de qué se hará y quién lo hará. Si el responsable es el líder y la acción es inmediata, el PDCA es opcional; de lo contrario es requerido.
3. **Verificación de resultados**: un miembro del equipo PDCA confirma los resultados y clasifica el impacto según el objetivo estratégico.
4. **Conclusión del empleado**: el empleado da su opinión final sobre las medidas tomadas (también autenticada con PWE). Si no está conforme, se abre una nueva petición vinculada.
5. **Dashboard TV**: widget de peticiones del mes en el sidebar; lista de peticiones de los últimos 30 días durante períodos inactivos de producción.
6. **Reportes para gerencia**: por línea, turno, mes, cause_type, objetivo estratégico, % satisfacción.

## Propuesta

Crear la app Django `employee_voices` con el modelo `VoiceRequest` y su state machine (REGISTERED → RESPONDED → VERIFIED → CONCLUDED / RESTARTED). El kiosco usa la sesión activa del líder y un PWE challenge HTMX para que el empleado firme su petición sin hacer login completo al sistema. La conclusión también requiere firma PWE del empleado. Integración con el TV dashboard de `plines` para visibilidad en planta.

---

## Especificación para desarrollo del software

### Contexto del código existente

- Auth de empleados: `accounts/utils.py` — función `authenticate_user_with_custom_api(username, password)` disponible para PWE challenge
- Username = número de empleado (solo numérico)
- Turno actual: `shared/utils_shift.py` — `get_current_shift()`, `get_shift_date()`
- Lineas de producción: `plines/models.py` — `ProductionLine`, `LineShiftRecord`, `LinePdcaMember`
- PDCAs: `pdcas/models.py` — `Pdca` (prerequisito Issue #02)
- Objetivos estratégicos: `strategic_objectives/models.py` — `StrategicObjective` (prerequisito Issue #01)
- TV Dashboard: `plines/views.py` función `prepare_shift_data_optimized()` y `plines/templates/plines/dashboards/shift.html`
- Períodos inactivos: `plines/models.py` — `LineHourRecord`

### 1. App nueva: `employee_voices`

Registrar en `fmtto/settings.py` (`INSTALLED_APPS`) y en `fmtto/urls.py`:

```python
path('employee-voices/', include('employee_voices.urls', namespace='employee_voices')),
```

### 2. Modelo `VoiceRequest` (`employee_voices/models.py`)

```python
from django.db import models
from simple_history.models import HistoricalRecords
from shared.models import CauseType  # choices compartido
from shared.utils_shift import get_current_shift, get_shift_date

class VoiceRequest(models.Model):

    class State(models.TextChoices):
        REGISTERED = 'REGISTERED', 'Registrada'
        RESPONDED  = 'RESPONDED',  'Respondida'
        VERIFIED   = 'VERIFIED',   'Verificada'
        CONCLUDED  = 'CONCLUDED',  'Concluida'
        RESTARTED  = 'RESTARTED',  'Reiniciada'

    ACTIVE_STATES = [State.REGISTERED, State.RESPONDED, State.VERIFIED]

    # Contexto auto-poblado
    production_line = models.ForeignKey('plines.ProductionLine', on_delete=models.PROTECT,
                                        related_name='voice_requests')
    shift           = models.IntegerField()          # de get_current_shift()
    shift_date      = models.DateField()             # de get_shift_date()

    # Firma del empleado en kiosco
    employee_number = models.CharField(max_length=20)
    employee        = models.ForeignKey('employees.Employee', null=True, blank=True,
                                        on_delete=models.SET_NULL,
                                        related_name='voice_requests_submitted')

    # La petición
    description     = models.TextField()

    # Estado
    state           = models.CharField(max_length=20, choices=State.choices,
                                        default=State.REGISTERED)

    # Respuesta del equipo (estado RESPONDED)
    cause_type        = models.CharField(max_length=20, choices=CauseType.choices,
                                          null=True, blank=True)
    what_will_be_done = models.TextField(null=True, blank=True)
    responsible       = models.ForeignKey('employees.Employee', null=True, blank=True,
                                           on_delete=models.SET_NULL,
                                           related_name='voice_requests_responsible')
    pdca              = models.ForeignKey('pdcas.Pdca', null=True, blank=True,
                                           on_delete=models.SET_NULL,
                                           related_name='voice_requests')

    # Verificación (estado VERIFIED)
    strategic_objective = models.ForeignKey('strategic_objectives.StrategicObjective',
                                             null=True, blank=True,
                                             on_delete=models.SET_NULL)
    verification_notes  = models.TextField(null=True, blank=True)
    verified_by         = models.ForeignKey('employees.Employee', null=True, blank=True,
                                             on_delete=models.SET_NULL,
                                             related_name='voice_requests_verified')

    # Conclusión del empleado (estado CONCLUDED) — también requiere PWE auth
    employee_conclusion = models.TextField(null=True, blank=True)
    employee_satisfied  = models.BooleanField(null=True)   # null = pendiente de registrar

    # Reinicio (si no conforme)
    parent = models.ForeignKey('self', null=True, blank=True,
                                on_delete=models.SET_NULL, related_name='followups')

    # Auditoría
    created_by   = models.ForeignKey('employees.Employee', on_delete=models.PROTECT,
                                      related_name='voice_requests_created')
    date_created = models.DateTimeField(auto_now_add=True)
    date_updated = models.DateTimeField(auto_now=True)
    history      = HistoricalRecords()

    class Meta:
        ordering = ['-date_created']

    def __str__(self):
        return f"VR-{self.pk} [{self.get_state_display()}] {self.production_line} — {self.employee_number}"
```

#### Métodos de transición

```python
    def respond(self, cause_type, what_will_be_done, responsible=None, pdca=None):
        """
        REGISTERED → RESPONDED.
        Si responsible es el líder de línea: pdca opcional.
        Si responsible es miembro PDCA o es None: pdca requerido.
        """
        if self.state != self.State.REGISTERED:
            raise ValueError("Solo se puede responder una petición registrada.")
        line_leader = self._get_line_leader()
        pdca_required = (responsible is None) or (responsible != line_leader)
        if pdca_required and pdca is None:
            raise ValueError("Se requiere un PDCA para esta asignación.")
        self.cause_type        = cause_type
        self.what_will_be_done = what_will_be_done
        self.responsible       = responsible
        self.pdca              = pdca
        self.state             = self.State.RESPONDED
        self.save()

    def verify(self, verified_by, strategic_objective, notes="", responsible=None):
        """RESPONDED → VERIFIED. Permite asignar responsible si estaba vacío."""
        if self.state != self.State.RESPONDED:
            raise ValueError("Solo se puede verificar una petición respondida.")
        self.strategic_objective = strategic_objective
        self.verification_notes  = notes
        self.verified_by         = verified_by
        if responsible and not self.responsible:
            self.responsible = responsible
        self.state = self.State.VERIFIED
        self.save()

    def conclude(self, conclusion, satisfied):
        """VERIFIED → CONCLUDED. El empleado firma con PWE antes de llamar a este método."""
        if self.state != self.State.VERIFIED:
            raise ValueError("Solo se puede concluir una petición verificada.")
        self.employee_conclusion = conclusion
        self.employee_satisfied  = satisfied
        self.state               = self.State.CONCLUDED
        self.save()

    def restart(self, created_by):
        """
        Crea nueva VoiceRequest con parent=self y marca la actual como RESTARTED.
        Solo si employee_satisfied=False.
        """
        if self.state != self.State.CONCLUDED:
            raise ValueError("Solo se puede reiniciar una petición concluida.")
        if self.employee_satisfied:
            raise ValueError("El empleado está conforme; no se puede reiniciar.")
        self.state = self.State.RESTARTED
        self.save()
        return VoiceRequest.objects.create(
            production_line=self.production_line,
            shift=get_current_shift(),
            shift_date=get_shift_date(),
            employee_number=self.employee_number,
            employee=self.employee,
            description=self.description,
            parent=self,
            created_by=created_by,
        )

    def _get_line_leader(self):
        """Retorna el Employee líder del LineShiftRecord activo de la línea."""
        from plines.models import LineShiftRecord
        from shared.utils_shift import get_current_shift, get_shift_date
        from django.utils import timezone
        now = timezone.now()
        lsr = LineShiftRecord.objects.filter(
            production_line=self.production_line,
            shift=get_current_shift(now),
            shift_date=get_shift_date(now),
        ).first()
        return lsr.leader if lsr else None
```

### 3. Formularios (`employee_voices/forms.py`)

```python
class KioskForm(forms.Form):
    """Paso 1 del kiosco: número de empleado y descripción."""
    employee_number = forms.CharField(
        max_length=20,
        label="Número de empleado",
        widget=forms.TextInput(attrs={'autofocus': True, 'placeholder': 'Ej. 21235'})
    )
    description = forms.CharField(
        widget=forms.Textarea(attrs={
            'rows': 4,
            'placeholder': (
                "Describe el problema o necesidad que quieres reportar. "
                "Sé específico: ¿qué pasa?, ¿cuándo ocurre?, ¿en qué parte de la línea?"
            )
        }),
        label="¿Cuál es tu petición?"
    )

class PweSignForm(forms.Form):
    """Paso 2 del kiosco: el empleado ingresa su contraseña para firmar."""
    password = forms.CharField(
        widget=forms.PasswordInput(attrs={'autofocus': True}),
        label="Contraseña"
    )

class RespondForm(forms.ModelForm):
    """Formulario para responder una petición (REGISTERED → RESPONDED)."""
    class Meta:
        model = VoiceRequest
        fields = ['cause_type', 'what_will_be_done', 'responsible', 'pdca']
        widgets = {'what_will_be_done': forms.Textarea(attrs={'rows': 3})}

    def __init__(self, *args, production_line=None, line_leader=None, **kwargs):
        super().__init__(*args, **kwargs)
        if production_line:
            # Solo líder + miembros LinePdcaMember como opciones de responsible
            from plines.models import LinePdcaMember
            from employees.models import Employee
            member_ids = LinePdcaMember.objects.filter(
                production_line=production_line
            ).values_list('employee_id', flat=True)
            allowed_ids = list(member_ids)
            if line_leader:
                allowed_ids.append(line_leader.pk)
            self.fields['responsible'].queryset = Employee.objects.filter(pk__in=allowed_ids)
            self.fields['responsible'].required = False

class VerifyForm(forms.ModelForm):
    class Meta:
        model = VoiceRequest
        fields = ['strategic_objective', 'verification_notes', 'verified_by', 'responsible']
        widgets = {'verification_notes': forms.Textarea(attrs={'rows': 3})}

class ConcludeForm(forms.ModelForm):
    class Meta:
        model = VoiceRequest
        fields = ['employee_conclusion', 'employee_satisfied']
        widgets = {
            'employee_conclusion': forms.Textarea(attrs={'rows': 3}),
            'employee_satisfied': forms.RadioSelect(choices=[(True, 'Conforme'), (False, 'No conforme')]),
        }
```

### 4. Vistas (`employee_voices/views.py`)

#### Vista Kiosco (2 pasos con HTMX)

```python
class KioskView(LoginRequiredMixin, View):
    """
    Paso 1: muestra KioskForm (employee_number + description).
    Paso 2: HTMX POST con PweSignForm — valida password del empleado via PWE.
    Paso 3: confirmación + opción de nueva petición.
    La production_line viene del URL (production_line_id).
    El shift/shift_date se calculan con get_current_shift() / get_shift_date().
    """
```

**Lógica del PWE challenge** (POST a `hx_pwe_sign`):
1. Recibir `employee_number` y `password`
2. Llamar `authenticate_user_with_custom_api(username=employee_number, password=password)`
3. Si autenticado: resolver `Employee` por `user__username=employee_number` (null si no existe), crear `VoiceRequest`, retornar confirmación HTMX
4. Si falla: retornar mensaje de error HTMX (el formulario no se envía)

#### Vista de Gestión (lista activas)

```python
class VoiceRequestList(LoginRequiredMixin, ListView):
    model = VoiceRequest
    template_name = 'employee_voices/list.html'
    context_object_name = 'requests'

    def get_queryset(self):
        # Peticiones activas (REGISTERED, RESPONDED, VERIFIED)
        # + todas las de los últimos 30 días (para contexto)
        from django.utils import timezone
        from datetime import timedelta
        thirty_days_ago = timezone.now().date() - timedelta(days=30)
        return VoiceRequest.objects.filter(
            production_line__in=self._get_user_lines(),
        ).filter(
            models.Q(state__in=VoiceRequest.ACTIVE_STATES) |
            models.Q(date_created__date__gte=thirty_days_ago)
        ).select_related('production_line', 'employee', 'responsible', 'pdca')
```

#### Vistas de transición HTMX

```python
@require_POST
@login_required
def hx_respond(request, pk):
    voice_req = get_object_or_404(VoiceRequest, pk=pk)
    # Cargar line_leader del LineShiftRecord activo
    # Instanciar RespondForm con production_line y line_leader
    # Si valid: voice_req.respond(...)
    # Retornar partial actualizado

@require_POST
@login_required
def hx_verify(request, pk): ...

@require_POST
@login_required
def hx_conclude(request, pk):
    # IMPORTANTE: también requiere PWE auth del empleado
    # Incluir PweSignForm en el flujo antes de ConcludeForm
    ...

@require_POST
@login_required
def hx_restart(request, pk):
    voice_req = get_object_or_404(VoiceRequest, pk=pk)
    new_req = voice_req.restart(created_by=request.user.employee)
    # Redirigir al kiosco o mostrar confirmación
```

#### Vista Reportes

```python
class VoiceReports(LoginRequiredMixin, TemplateView):
    template_name = 'employee_voices/reports.html'
    # Contexto: agrupaciones por línea, turno, mes, cause_type, strategic_objective
    # % employee_satisfied = True sobre total CONCLUDED
    # Tiempo promedio: date_created → date de llegada a CONCLUDED
```

### 5. URLs (`employee_voices/urls.py`)

```python
app_name = 'employee_voices'

urlpatterns = [
    path('',                                    VoiceRequestList.as_view(),  name='list'),
    path('kiosk/<int:production_line_id>/',     KioskView.as_view(),         name='kiosk'),
    path('kiosk/<int:production_line_id>/sign/', hx_pwe_sign,               name='hx_pwe_sign'),
    path('<int:pk>/',                           VoiceRequestDetail.as_view(), name='detail'),
    path('<int:pk>/respond/',                   hx_respond,                  name='hx_respond'),
    path('<int:pk>/verify/',                    hx_verify,                   name='hx_verify'),
    path('<int:pk>/conclude/',                  hx_conclude,                 name='hx_conclude'),
    path('<int:pk>/conclude/sign/',             hx_pwe_conclude_sign,        name='hx_pwe_conclude_sign'),
    path('<int:pk>/restart/',                   hx_restart,                  name='hx_restart'),
    path('reports/',                            VoiceReports.as_view(),      name='reports'),
]
```

### 6. Integración con TV Dashboard (`plines`)

#### `plines/views.py` — `prepare_shift_data_optimized()`

Agregar al dict de retorno:

```python
# Peticiones del mes para la línea
from employee_voices.models import VoiceRequest
from django.utils import timezone

today = timezone.now().date()
voice_stats = VoiceRequest.objects.filter(
    production_line=production_line,
    shift_date__year=today.year,
    shift_date__month=today.month,
).aggregate(
    total=Count('id'),
    registered=Count('id', filter=Q(state='REGISTERED')),
    responded=Count('id', filter=Q(state='RESPONDED')),
    concluded=Count('id', filter=Q(state='CONCLUDED')),
)

# Peticiones últimos 30 días (para mostrar durante inactividad)
thirty_days_ago = today - timedelta(days=30)
recent_requests = VoiceRequest.objects.filter(
    production_line=production_line,
    shift_date__gte=thirty_days_ago,
).select_related('employee').order_by('-date_created')[:20]
```

#### `plines/templates/plines/dashboards/shift.html`

**Widget en sidebar** (agregar junto a los widgets existentes de PDCA, MTD-KPI, Q-Calendar):

```html
<!-- Widget: Peticiones del Mes -->
<div class="voice-widget mb-3">
  <h6 class="text-muted small text-uppercase">Peticiones del Mes</h6>
  <div class="d-flex gap-2 justify-content-around">
    <span class="badge bg-primary">{{ shift_data.summary_data.voice_stats.total|default:0 }} Total</span>
    <span class="badge bg-warning text-dark">{{ shift_data.summary_data.voice_stats.registered|default:0 }} Pendientes</span>
    <span class="badge bg-success">{{ shift_data.summary_data.voice_stats.concluded|default:0 }} Concluidas</span>
  </div>
</div>
```

**Sección de inactividad** (detectar cuando `LineHourRecord` no tiene producción activa):

```html
<!-- Mostrar solo durante períodos inactivos -->
{% if is_tv_dashboard and is_inactive_period and recent_voice_requests %}
<section class="mt-4 voice-requests-display">
  <h5>Peticiones de Empleados — Últimos 30 días</h5>
  <table class="table table-sm table-dark">
    <thead><tr><th>#</th><th>Empleado</th><th>Descripción</th><th>Estado</th></tr></thead>
    <tbody>
      {% for vr in recent_voice_requests %}
      <tr>
        <td>VR-{{ vr.pk }}</td>
        <td>{{ vr.employee_number }}</td>
        <td>{{ vr.description|truncatechars:60 }}</td>
        <td><span class="badge ...">{{ vr.get_state_display }}</span></td>
      </tr>
      {% endfor %}
    </tbody>
  </table>
</section>
{% endif %}
```

La detección de `is_inactive_period` debe implementarse en `prepare_shift_data_optimized()` usando `LineHourRecord`. Criterio sugerido: la hora actual no tiene un `LineHourRecord` activo O el `LineHourRecord` de la hora actual tiene `quantity_produced == 0`. La lógica exacta debe revisarse con el equipo.

### 7. Acceso desde Detalle de Línea de Producción

En la vista/template de detalle de `ProductionLine` (`plines`), agregar un botón:

```html
<a href="{% url 'employee_voices:kiosk' production_line.pk %}" class="btn btn-outline-primary">
  <i class="bi bi-megaphone"></i> Registrar Petición de Empleado
</a>
```

### 8. Admin (`employee_voices/admin.py`)

```python
@admin.register(VoiceRequest)
class VoiceRequestAdmin(admin.ModelAdmin):
    list_display  = ['id', 'state', 'employee_number', 'production_line',
                     'shift', 'shift_date', 'responsible', 'date_created']
    list_filter   = ['state', 'production_line', 'shift', 'cause_type',
                     'strategic_objective', 'employee_satisfied']
    search_fields = ['employee_number', 'description', 'what_will_be_done']
    readonly_fields = ['date_created', 'date_updated', 'history']
```

### 9. Archivos a crear/modificar

| Archivo | Acción |
|---------|--------|
| `employee_voices/__init__.py` | Crear |
| `employee_voices/apps.py` | Crear |
| `employee_voices/models.py` | Crear — `VoiceRequest` con state machine |
| `employee_voices/forms.py` | Crear — KioskForm, PweSignForm, RespondForm, VerifyForm, ConcludeForm |
| `employee_voices/views.py` | Crear — KioskView, hx_pwe_sign, lista, transiciones, reportes |
| `employee_voices/urls.py` | Crear |
| `employee_voices/admin.py` | Crear |
| `employee_voices/templates/employee_voices/kiosk.html` | Crear |
| `employee_voices/templates/employee_voices/list.html` | Crear |
| `employee_voices/templates/employee_voices/detail.html` | Crear |
| `employee_voices/templates/employee_voices/reports.html` | Crear |
| `employee_voices/migrations/0001_initial.py` | Crear |
| `fmtto/settings.py` | Modificar — agregar `'employee_voices'` a INSTALLED_APPS |
| `fmtto/urls.py` | Modificar — incluir rutas de employee_voices |
| `plines/views.py` | Modificar — agregar voice_stats y recent_requests al contexto del dashboard |
| `plines/templates/plines/dashboards/shift.html` | Modificar — widget sidebar + sección inactividad |
| `plines/templates/plines/` (detalle línea) | Modificar — botón "Registrar Petición" |

### 10. Verificación end-to-end

```bash
python manage.py makemigrations employee_voices
python manage.py migrate

# Flujo de registro en kiosco:
# 1. Loguearse como líder de producción
# 2. Navegar al detalle de su línea → clic "Registrar Petición de Empleado"
# 3. Ingresar número de empleado + descripción → "Continuar"
# 4. Ingresar contraseña del empleado → "Firmar y Registrar"
# 5. Verificar que la petición se creó con línea, turno y fecha correctos

# Flujo de gestión:
# 6. Navegar a /employee-voices/
# 7. Ver la petición registrada → clic "Responder"
# 8. Llenar causa, acción, responsable, pdca (si aplica) → guardar
# 9. Clic "Verificar" → llenar objetivo estratégico → guardar
# 10. Clic "Registrar Conclusión" → empleado ingresa su password → llenar conclusión → guardar

# Flujo de reinicio:
# 11. Marcar employee_satisfied=False → confirmar que aparece botón "Reiniciar"
# 12. Clic "Reiniciar" → verificar que se crea nueva VoiceRequest con parent FK

# TV Dashboard:
# 13. Navegar al TV dashboard de la línea → verificar widget "Peticiones del Mes"
# 14. Verificar sección de inactividad (puede requerir simular período inactivo)
```
