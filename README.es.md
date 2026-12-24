<div align="center">

# Comunal_Alerts — Sistema Propio de Alertas y Avisos Móviles

**Comunicación directa y sonora en el celular de cada ciudadano, socio o cliente — 100% marca propia, sin costos por mensaje y sin pedir datos personales.**

[🇬🇧 English](./README.md) | 🇪🇸 **Español**

[![Folleto ES](https://img.shields.io/badge/Folleto-Espa%C3%B1ol-198754?style=for-the-badge)](./docs/FOLLETO.es.md)
[![Brochure EN](https://img.shields.io/badge/Brochure-English-0B5ED7?style=for-the-badge)](./docs/BROCHURE.en.md)
[![Plataforma](https://img.shields.io/badge/Plataforma-Android%20%2B%20Web-334155?style=for-the-badge)](#arquitectura-de-alto-nivel)
[![Showcase](https://img.shields.io/badge/Repo-Demo%20%2F%20Showcase-6366F1?style=for-the-badge)](#acerca-de-este-repositorio)

</div>

---

## Acerca de este repositorio

Este es un **repositorio público de demostración (showcase)** que presenta las capacidades, los esquemas generales de funcionamiento y el folleto comercial de **Comunal_Alerts**. El código fuente completo se mantiene en un repositorio privado para resguardar la propiedad intelectual y los despliegues de clientes.

> ¿Buscás un resumen comercial listo para compartir? Abrí el **[Folleto en Markdown](./docs/FOLLETO.es.md)** o el **[Folleto visual imprimible (HTML → PDF)](./docs/folleto-es.html)**.

---

## El problema

Cuando un municipio, organismo de emergencia, cooperativa o empresa necesita comunicar un aviso importante (cortes de servicio, alertas climáticas, cambios de horario, vencimientos o urgencias), los canales habituales fallan:

- En **redes sociales**, los algoritmos ocultan la publicación a gran parte de la audiencia.
- En **canales de mensajería**, las notificaciones suelen llegar silenciadas por defecto o en pestañas secundarias.
- Los **SMS masivos** generan altos costos por cada envío y requieren mantener bases de teléfonos actualizadas.
- Las **plataformas SaaS de terceros** implican abonos recurrentes en moneda extranjera y pérdida de control sobre el canal.

## La solución

**Comunal_Alerts** es una **plataforma de difusión móvil llave en mano y 100% propia**, integrada por dos componentes:

1. **Panel Web de Administración:** Interfaz simple y segura con roles y verificación en dos pasos, desde donde un operador redacta y emite un aviso a miles de teléfonos en menos de 30 segundos.
2. **Aplicación Móvil Android (Marca Propia / *White-Label*):** App nativa y liviana personalizada con la identidad de la entidad, que entrega alertas sonoras diferenciadas directo en pantalla — sin registros, sin contraseñas y sin recolectar datos personales.

---

## Funcionalidades destacadas

| Área | Lo más importante |
| :--- | :--- |
| **Alertas sonoras diferenciadas** | Dos niveles de prioridad (**Normal** y **Alta**) con tonos propios, vibración y aviso inmediato incluso con la app cerrada. |
| **Adopción sin fricciones** | El destinatario solo instala la app y queda conectado. Sin crear cuentas, sin contraseñas ni pedir teléfono o correo. |
| **Compatibilidad amplia** | Desarrollo nativo y liviano, pensado para funcionar con fluidez incluso en teléfonos Android antiguos o de gama baja (desde Android 6.0). |
| **Historial siempre disponible** | Permite releer los últimos avisos en cualquier momento, con respaldo local ante cortes momentáneos de señal. |
| **Operación segura** | Separación de roles (**Administrador** y **Operador**), **2FA obligatorio**, confirmación previa al envío, protección contra duplicados y registro de estado. |
| **Personalización dinámica** | Logo, colores y tonos propios por cliente, además de edición del nombre de la entidad en línea sin recompilar la aplicación. |
| **Escala sin costos variables** | Enviar a 100 o a 50.000 dispositivos no tiene costo por mensaje y opera bajo control directo de la organización. |

---

## Arquitectura de alto nivel

El sistema utiliza una arquitectura simple y autónoma que reduce al mínimo el mantenimiento y asegura entrega instantánea a gran escala:

```mermaid
flowchart LR
    Admin["Panel Web Administrativo<br/>(Roles + 2FA obligatorio)"]
    Server["Servidor Propio<br/>(Panel + Base local)"]
    Push["Servicio de Notificaciones Push<br/>(Difusión masiva)"]
    Mobile["App Móvil Android<br/>(Miles de dispositivos)"]

    Admin -->|"1. Redacta y confirma aviso"| Server
    Server -->|"2. Dispara difusión"| Push
    Push -->|"3. Alerta sonora inmediata"| Mobile
    Mobile -. "4. Sincroniza historial e identidad" .-> Server
```

### Flujo operativo (en menos de 30 segundos)

```mermaid
flowchart LR
    A["1. Redacción<br/>Título, cuerpo y prioridad"] --> B["2. Confirmación<br/>Control y registro"]
    B --> C["3. Difusión masiva<br/>Envío único a todos"]
    C --> D["4. Aviso en pantalla<br/>Sonido, vibración y alerta"]
    D --> E["5. Consulta posterior<br/>Historial y respaldo offline"]
```

### Panorama tecnológico (resumen)

- **Aplicación móvil:** Cliente nativo Android (Kotlin), optimizado para bajo consumo de recursos y amplia compatibilidad.
- **Servidor y panel web:** Backend liviano en Node.js con almacenamiento local autónomo, protección de sesiones y autenticación en dos pasos (2FA).
- **Notificaciones push:** Mensajería push basada en tópicos para difusión masiva instantánea sin costo por envío.
- **Despliegue:** Infraestructura propia en Linux con HTTPS y personalización *white-label* por organización.

---

## Vista previa (Capturas de pantalla)

> *Nota: Se muestran marcadores temporales hasta agregar las capturas finales en [`assets/screenshots/`](./assets/screenshots/). Consultá la [guía de capturas](./assets/screenshots/README.md).*

### Panel Web Administrativo

| Emisión de alertas e historial | Seguridad, roles y configuración |
| :---: | :---: |
| ![Panel Web - Emisión de alertas](assets/screenshots/01-panel-envio.png) | ![Panel Web - Usuarios y configuración](assets/screenshots/02-panel-seguridad-usuarios.png) |
| *Publicación rápida con prioridades y estado real de cada envío* | *2FA obligatorio, gestión de operadores y marca dinámica* |

### Aplicación Móvil Android

| Alerta en tiempo real | Pantalla principal (Último aviso) | Historial de avisos |
| :---: | :---: | :---: |
| ![Android - Alerta en pantalla](assets/screenshots/03-app-alerta-pantalla.png) | ![Android - Último aviso](assets/screenshots/04-app-ultimo-aviso.png) | ![Android - Historial](assets/screenshots/05-app-historial.png) |
| *Aviso inmediato con sonido y prioridad* | *Estado activo y último comunicado* | *Listado completo con etiquetas de prioridad* |

---

## Folleto comercial y material de presentación

- **Folleto en Markdown (lectura directa en GitHub):** [docs/FOLLETO.es.md](./docs/FOLLETO.es.md) | [docs/BROCHURE.en.md](./docs/BROCHURE.en.md)
- **Folleto imprimible (HTML listo para exportar a PDF):** [docs/folleto-es.html](./docs/folleto-es.html) | [docs/brochure-en.html](./docs/brochure-en.html)

---

## Contacto y consultas

¿Querés coordinar una demostración en vivo, una implementación personalizada o una consulta técnica?

- **Desarrollador:** Orlando
- **WhatsApp:** [+54 381 472-0355](https://wa.me/543814720355)
- **Correo electrónico:** [info@mastercode.net.ar](mailto:info@mastercode.net.ar)
- **GitHub:** [github.com/osposto](https://github.com/osposto)

---

<div align="center">
<sub>© 2026 Orlando — Repositorio público de demostración. El código fuente es propietario y puede revisarse en demostración privada bajo consulta.</sub>
</div>
