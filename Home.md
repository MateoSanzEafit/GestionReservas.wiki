
# 📘 Implementación del Patrón Creacional

## Módulo: Gestión de Reservas

---

## 1️⃣ Problema Identificado

En la versión inicial del sistema, la creación de reservas concentraba múltiples responsabilidades en una sola capa:

* Validación de horarios.
* Verificación de disponibilidad.
* Cálculo del costo total.
* Persistencia en base de datos.
* Envío de notificaciones.

Esta implementación generaba:

* Alto acoplamiento.
* Violación del principio de Responsabilidad Única (SRP).
* Dificultad para extender el sistema.
* Código difícil de testear y mantener.

---

## 2️⃣ Solución Arquitectónica Aplicada

Se refactorizó la funcionalidad crítica **Crear Reserva** aplicando:

* **Service Layer**
* **Patrón Builder**
* **Patrón Factory**
* Separación por capas (Interfaz – Aplicación – Dominio – Infraestructura)

---

# 🧩 Arquitectura Resultante

## 🔹 1. Capa de Interfaz – View (CBV)

Responsabilidad:

* Capturar datos del request.
* Delegar completamente la lógica al Service.

La vista no contiene reglas de negocio.

```python
class CrearReservaView(View):
    def post(self, request):
        service = ReservaService()
        reserva = service.crear_reserva(...)
        return JsonResponse({"reserva_id": reserva.id})
```

✔ Menos de 15 líneas
✔ Sin lógica de negocio
✔ Bajo acoplamiento

---

## 🔹 2. Capa de Aplicación – Service Layer

Responsabilidad:

* Orquestar el flujo.
* Coordinar Builder y Factory.
* Ejecutar el caso de uso.

```python
class ReservaService:

    def crear_reserva(self, usuario_id, cancha_id, fecha, hora_inicio, hora_fin):

        reserva = (
            ReservaBuilder()
            .para_usuario(usuario)
            .para_cancha(cancha)
            .en_fecha(fecha)
            .desde(hora_inicio)
            .hasta(hora_fin)
            .build()
        )

        reserva.save()
        self.notificador.enviar_confirmacion(reserva)

        return reserva
```

✔ Aplica principio de Inversión de Dependencias
✔ Lógica centralizada
✔ Alta cohesión

---

## 🔹 3. Capa de Dominio – Patrón Builder

El `ReservaBuilder` garantiza que:

* Los datos estén completos.
* No existan solapamientos de horario.
* El cálculo del costo sea correcto.
* El objeto sea válido antes de persistirse.

Implementa **Fluent Interface**, permitiendo una construcción paso a paso:

```python
reserva = (
    ReservaBuilder()
    .para_usuario(usuario)
    .para_cancha(cancha)
    .en_fecha(fecha)
    .desde(hora_inicio)
    .hasta(hora_fin)
    .build()
)
```

✔ Encapsula reglas de negocio
✔ Garantiza consistencia
✔ Reduce duplicación de validaciones

---

## 🔹 4. Capa de Infraestructura – Patrón Factory

El `NotificadorFactory` permite cambiar el comportamiento según el entorno:

* DEV → NotificadorMock
* PROD → NotificadorReal

```python
class NotificadorFactory:
    @staticmethod
    def crear():
        env_type = os.getenv("ENV_TYPE", "DEV")
        return NotificadorReal() if env_type == "PROD" else NotificadorMock()
```

✔ Demuestra desacoplamiento
✔ Permite cambiar comportamiento sin modificar el Service
✔ Cumple principio Open/Closed

---

# 📊 Diagrama de Interacción

Diagrama simplificado del flujo arquitectónico:

```mermaid
classDiagram

class CrearReservaView
class ReservaService
class ReservaBuilder
class NotificadorFactory
class Notificador

CrearReservaView --> ReservaService
ReservaService --> ReservaBuilder
ReservaService --> NotificadorFactory
NotificadorFactory --> Notificador
```

---

# 🔄 Flujo de Ejecución

1. La **View** recibe el request HTTP.
2. La View llama al **ReservaService**.
3. El Service usa el **ReservaBuilder** para construir y validar la reserva.
4. El Service persiste la reserva.
5. El Service obtiene un notificador mediante la **Factory**.
6. Se envía la confirmación.

---

# 🎯 Principios SOLID Aplicados

* **S – Single Responsibility**
  Cada clase tiene una única responsabilidad.

* **O – Open/Closed**
  La Factory permite extender comportamientos sin modificar el Service.

* **D – Dependency Inversion**
  El Service depende de abstracciones (Factory), no de implementaciones concretas.

---

# 🏆 Beneficios Obtenidos

* Código desacoplado.
* Arquitectura limpia y escalable.
* Mayor facilidad de pruebas unitarias.
* Mejor mantenimiento a largo plazo.
* Separación clara de responsabilidades.


<html>
<body>
<!--StartFragment--><html><head></head><body><p>JAJA sí, quedó roto el Markdown 💀 — tranqui, te lo dejo <strong>perfecto, limpio y listo para pegar en la Wiki (GitHub/Markdown real)</strong>:</p><hr><h1>🧩 Taller 02: Strangler Pattern</h1><h2>Migración híbrida de monolito a microservicios</h2><p>A continuación se presenta la implementación del <strong>Strangler Pattern</strong> aplicada a un sistema monolítico desarrollado en Django.</p><hr><h2>1️⃣ Matriz de Decisión</h2><p>Se analizaron tres funcionalidades principales del sistema para evaluar su posible migración a microservicios:</p>
Funcionalidad | Frecuencia de Cambio | Consumo de Recursos | Acoplamiento
-- | -- | -- | --
Gestión de Reservas | Alta | Alto | Alto
Gestión de Pagos | Media | Medio | Medio
Notificaciones | Baja - Media | Bajo - Medio | Bajo

<h3>✅ Justificación</h3><p>Se seleccionó el <strong>servicio de notificaciones</strong> como candidato a microservicio debido a:</p><ul><li><p>Bajo acoplamiento con el sistema principal</p></li><li><p>No afecta la lógica transaccional crítica</p></li><li><p>Permite escalabilidad independiente</p></li><li><p>Reduce carga sobre el monolito</p></li></ul><hr><h2>2️⃣ Microservicio en Flask</h2><p>Se implementó un microservicio independiente en Flask que expone endpoints REST en formato JSON.</p><h3>Características:</h3><ul><li><p>API REST</p></li><li><p>Validación de datos</p></li><li><p>Manejo de errores HTTP (400, 500)</p></li><li><p>Respuestas estructuradas</p></li></ul><h3>Ejemplo de endpoint:</h3><pre><code class="language-bash">POST /api/v2/notificaciones/send
</code></pre><hr><h2>3️⃣ Contenedorización (Docker)</h2><p>Se configuraron contenedores independientes para cada componente:</p><ul><li><p>Monolito Django</p></li><li><p>Microservicio Flask</p></li><li><p>Base de datos PostgreSQL</p></li></ul><h3>docker-compose incluye:</h3><ul><li><p>Orquestación de servicios</p></li><li><p>Variables de entorno</p></li><li><p>Red interna entre contenedores</p></li></ul><hr><h2>4️⃣ Orquestación con Nginx</h2><p>Se implementó Nginx como <strong>API Gateway (Strangler Facade)</strong> para enrutar el tráfico:</p><ul><li><p><code inline="">/api/v1/</code> → Monolito Django</p></li><li><p><code inline="">/api/v2/notificaciones/</code> → Microservicio Flask</p></li><li><p><code inline="">/</code> → Django (por defecto)</p></li></ul><p>Esto permite la coexistencia entre ambas arquitecturas.</p><hr><h2>5️⃣ Explicación de la Arquitectura</h2><h3>🧠 Aplicación del Strangler Pattern</h3><p>El patrón se implementa mediante:</p><ol><li><p>Mantener el sistema monolítico funcionando</p></li><li><p>Extraer una funcionalidad específica</p></li><li><p>Redirigir tráfico hacia el nuevo servicio</p></li><li><p>Reemplazar progresivamente el monolito</p></li></ol><hr><h3>🔗 Convivencia de sistemas</h3><ul><li><p>El cliente consume una única entrada (Nginx)</p></li><li><p>Nginx enruta solicitudes según la URL</p></li><li><p>Django y Flask funcionan de forma independiente</p></li><li><p>Comunicación interna vía HTTP (JSON)</p></li></ul><hr><h3>🚀 Problemas que se solucionan</h3><ul><li><p><strong>Escalabilidad:</strong> cada servicio puede escalar de forma independiente</p></li><li><p><strong>Aislamiento de fallos:</strong> errores en notificaciones no afectan reservas</p></li><li><p><strong>Flexibilidad tecnológica:</strong> uso de Flask para servicios ligeros</p></li><li><p><strong>Reducción de deuda técnica</strong></p></li></ul><hr><h2>🏗️ Diagrama de Arquitectura</h2><pre><code class="language-mermaid">graph TD
    Client --&gt; Nginx
    Nginx --&gt; Django
    Nginx --&gt; Flask
    Django --&gt; DB
    Flask --&gt; DB
</code></pre><hr><h2>✅ Conclusión</h2><p>La implementación del <strong>Strangler Pattern</strong> permitió:</p><ul><li><p>Migrar una funcionalidad sin afectar el sistema existente</p></li><li><p>Introducir microservicios de forma progresiva</p></li><li><p>Mejorar la escalabilidad y mantenibilidad del sistema</p></li></ul><hr><p>Ahora sí:<br>✔ tabla bien renderizada<br>✔ mermaid funcional<br>✔ formato limpio para GitHub</p><hr><p>Si quieres subir esto a otro nivel (lo que haría que el profe diga “uff”):</p><p>👉 te agrego <strong>diagrama más pro (con labels y flujos)</strong><br>👉 o una <strong>explicación más técnica tipo arquitectura enterprise</strong></p></body></html><!--EndFragment-->
</body>
</html>