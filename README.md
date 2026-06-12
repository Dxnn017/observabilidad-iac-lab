# Entrega del Laboratorio de Observabilidad

**Curso:** Infraestructura como Código  
**Laboratorio:** Grafana, Prometheus y Loki  
**Estudiante:** Nieve Viera, Daniela  
**Repositorio:** observabilidad-iac-lab  

---

## 1. Descripción general

En este laboratorio se implementó un stack de observabilidad usando Docker Compose. El entorno incluye una aplicación frontend, un backend, Prometheus para métricas, Loki para logs, Grafana para visualización y alertas, Alloy como recolector de logs, cAdvisor para métricas de contenedores y node-exporter para métricas del host.

El objetivo principal fue levantar el stack, validar los servicios, construir un dashboard con métricas y logs, configurar una alerta de CPU mayor al 50% y cerrar el ciclo de observabilidad mediante un webhook que registra la alerta como log.

---

## 2. Arquitectura del laboratorio

El laboratorio se organiza en cuatro partes principales: aplicaciones, exporters de infraestructura, herramientas de recolección y herramientas de visualización. El frontend y el backend exponen métricas hacia Prometheus, mientras que los logs generados por los contenedores son recolectados por Alloy y enviados a Loki. Finalmente, Grafana consume tanto Prometheus como Loki para mostrar dashboards y gestionar alertas.

```mermaid
flowchart LR
    subgraph apps["Aplicaciones"]
        FE["Frontend (Hello World)"]
        BE["Backend / API"]
    end

    subgraph infra["Exporters de infraestructura"]
        NE["node-exporter (CPU host)"]
        CA["cAdvisor (CPU contenedores)"]
    end

    PROM["Prometheus (métricas)"]
    LOKI["Loki (logs)"]
    ALLOY["Alloy (recolector de logs)"]
    GRAF["Grafana (dashboards + alarmas)"]

    FE -->|/metrics| PROM
    BE -->|/metrics| PROM
    NE --> PROM
    CA --> PROM

    FE -.stdout.-> ALLOY
    BE -.stdout.-> ALLOY
    infra -.stdout.-> ALLOY
    ALLOY --> LOKI

    PROM --> GRAF
    LOKI --> GRAF
```

Prometheus recolecta las métricas expuestas por las aplicaciones y los exporters. Alloy recolecta los logs emitidos por los contenedores mediante stdout y los envía a Loki. Grafana se conecta a Prometheus y Loki para construir dashboards, consultar información del sistema y gestionar alertas.

---

## 3. Comandos utilizados

Comando para levantar el stack:

```bash
docker compose up -d --build
```

Comando para verificar el estado de los contenedores:

```bash
docker compose ps
```

Comando para revisar logs del backend:

```bash
docker compose logs backend
```

Comando para detener el stack:

```bash
docker compose down
```

Para reiniciar completamente el laboratorio y borrar datos:

```bash
docker compose down -v
```

---

## 4. Servicios validados

Se validaron los siguientes servicios:

| Servicio | URL | Validación |
|----------|-----|-----------|
| Frontend | http://localhost:8080 | Página Hello World y generación de tráfico |
| Backend métricas | http://localhost:3001/metrics | Métricas expuestas en formato Prometheus |
| Grafana | http://localhost:3000 | Dashboard, logs y alertas |
| Prometheus | http://localhost:9090/targets | Targets en estado UP |
| Alloy | http://localhost:12345 | Componentes en estado Healthy |

---

## 5. Dashboard construido en Grafana

Se creó el dashboard **Observabilidad - Daniela**, incluyendo los siguientes paneles:

| Panel | Fuente de datos | Consulta |
|-------|-----------------|----------|
| CPU backend (%) | Prometheus | `rate(backend_process_cpu_seconds_total[1m]) * 100` |
| CPU del host (%) | Prometheus | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)` |
| Logs de aplicación (API + frontend) | Loki | `{tier="application"} \| json` |
| Logs de infraestructura | Loki | `{tier="infrastructure"}` |

---

## 6. Nota técnica sobre el panel de CPU del backend

La guía propone usar la consulta:

```promql
sum(rate(container_cpu_usage_seconds_total{name="lab-backend"}[1m])) * 100
```

Sin embargo, durante la ejecución en Docker Desktop sobre Windows, cAdvisor no expuso los contenedores individuales con la etiqueta `name="lab-backend"`. Al revisar las métricas disponibles, solo aparecieron identificadores generales como `/`, `/docker`, `/docker/buildkit` y `/restricted`.

Por ese motivo, para evidenciar el consumo de CPU del backend se utilizó la métrica expuesta directamente por la aplicación en `/metrics`:

```promql
rate(backend_process_cpu_seconds_total[1m]) * 100
```

Esta métrica es recolectada por Prometheus desde el servicio backend y permite visualizar el consumo de CPU del backend, así como configurar la alerta cuando supera el 50%.

---

## 7. Alarma configurada

Se configuró una alerta en Grafana llamada:

**CPU backend > 50%**

La condición utilizada fue:

```promql
rate(backend_process_cpu_seconds_total[1m]) * 100
```

con el umbral:

```
IS ABOVE 50
```

Además, se configuró:

- **Evaluation interval:** 10s
- **Pending period:** 1m
- **Label:** severity = warning
- **Contact point:** webhook hacia `http://backend:3001/alerts`

---

## 8. Cierre del ciclo alarma → log

Se configuró un contact point de tipo Webhook apuntando a:

```
http://backend:3001/alerts
```

Cuando la alerta se disparó, Grafana envió la notificación al backend. Luego, el backend registró el evento como un log con el mensaje:

```
grafana_alert_received
```

y el estado:

```
firing
```

Esto demuestra el ciclo completo:

> **métrica supera umbral** → **Grafana genera alerta** → **webhook notifica al backend** → **backend registra log** → **Loki/Grafana muestra el log**

---

## 9. Respuestas a las preguntas del laboratorio

### 9.1 ¿Por qué necesitamos Loki además de Prometheus si ya tenemos /metrics?

Necesitamos Loki porque Prometheus está diseñado para recolectar métricas numéricas en el tiempo, como CPU, memoria, peticiones por segundo o duración de solicitudes. Sin embargo, Prometheus no está pensado para almacenar ni consultar logs. 

Loki complementa a Prometheus porque permite guardar y buscar los logs generados por los contenedores, como errores, advertencias, eventos del backend, registros del frontend y mensajes de infraestructura. 

**En resumen:** Prometheus ayuda a saber **qué está pasando** mediante métricas, mientras que Loki ayuda a entender **por qué está pasando** mediante logs.

### 9.2 ¿Qué ventaja aporta que las fuentes de datos de Grafana estén aprovisionadas como código y no creadas a mano?

La principal ventaja es que la configuración se vuelve **reproducible, versionable y menos propensa a errores humanos**. 

Al definir las fuentes de datos de Grafana como código, Prometheus y Loki se cargan automáticamente cuando Grafana inicia, sin necesidad de configurarlos manualmente desde la interfaz. Esto se alinea con Infraestructura como Código porque permite levantar el mismo entorno en otra máquina usando los mismos archivos del repositorio.

### 9.3 El panel "CPU contenedor" y el panel "CPU host" pueden mostrar valores muy distintos. ¿Por qué? ¿Cuál usarías para alertar sobre una aplicación concreta?

Pueden mostrar valores distintos porque miden **niveles diferentes**. El panel de CPU del contenedor mide el consumo de un servicio específico, como el backend, mientras que el panel de CPU del host mide el uso general de la máquina donde se ejecutan todos los contenedores y otros procesos. 

**Para alertar sobre una aplicación concreta** usaría la métrica de CPU del backend, porque permite identificar si ese servicio específico está consumiendo demasiados recursos, sin mezclarlo con el consumo general del sistema.

### 9.4 ¿Qué diferencia hay entre el evaluation interval y el pending period de una alarma?

- **Evaluation interval:** indica cada cuánto tiempo Grafana evalúa la condición de la alerta. Por ejemplo, si está configurado en 10 segundos, Grafana revisa la métrica cada 10 segundos.

- **Pending period:** indica cuánto tiempo debe mantenerse la condición antes de que la alerta pase al estado Firing. Por ejemplo, si el pending period es de 1 minuto, la CPU debe permanecer por encima del umbral durante ese tiempo para evitar falsas alarmas por picos muy cortos.

---

## 10. Instrucciones para validar el trabajo

Para validar el laboratorio, se deben seguir estos pasos:

### 10.1 Clonar el repositorio

```bash
git clone https://github.com/Dxnn017/observabilidad-iac-lab.git
cd observabilidad-iac-lab
```

### 10.2 Levantar el stack

```bash
docker compose up -d --build
```

### 10.3 Verificar que los contenedores estén activos

```bash
docker compose ps
```

### 10.4 Abrir los servicios principales

- **Frontend:** http://localhost:8080
- **Backend:** http://localhost:3001/metrics
- **Grafana:** http://localhost:3000
- **Prometheus:** http://localhost:9090/targets
- **Alloy:** http://localhost:12345

### 10.5 Ingresar en Grafana

Credenciales por defecto:
- **Usuario:** admin
- **Contraseña:** admin

### 10.6 Abrir el dashboard

Navegar a: **Dashboards → Observabilidad - Daniela**

Validar que existan los siguientes paneles:
- CPU backend (%)
- CPU host (%)
- Logs de aplicación
- Logs de infraestructura

### 10.7 Probar la alerta

Desde el frontend, presionar el botón:
- **Generar carga de CPU (30s)**

Luego, dirigirse a:
- **Alerting → Alert rules**

Verificar que la alerta **CPU backend > 50%** pase a estado **Firing**.

### 10.8 Validar el ciclo alarma → log

Revisar el panel de **logs de aplicación**, donde debe aparecer el mensaje:

```
grafana_alert_received
```

con estado:

```
firing
```

---

## 11. Evidencias

Las capturas del laboratorio se encuentran en la carpeta:

```
evidencias/
```

Archivo incluido:

```
Evidencias_Observabilidad_Daniela_Nieve.pdf
```

Este PDF contiene las evidencias del stack levantado, servicios accesibles, Prometheus, Alloy, fuentes de datos en Grafana, dashboard, alerta en estado Firing y cierre del ciclo alarma → log mediante webhook.

---

## 12. Conclusión

El laboratorio permitió implementar un stack completo de observabilidad usando herramientas modernas como Grafana, Prometheus, Loki y Alloy. Se logró:

✓ Monitorear métricas del backend y del host  
✓ Consultar logs de aplicación e infraestructura  
✓ Configurar una alerta de CPU mayor al 50%  
✓ Comprobar que una alerta puede generar un log mediante webhook  

Con ello se demuestra la importancia de la observabilidad dentro de Infraestructura como Código, ya que permite desplegar, monitorear y validar el comportamiento del sistema de forma reproducible, lo cual es fundamental para mantener aplicaciones confiables y performantes en producción.

---

✨ **Laboratorio completado y validado correctamente** ✨
