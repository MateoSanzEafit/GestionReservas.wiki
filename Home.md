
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


