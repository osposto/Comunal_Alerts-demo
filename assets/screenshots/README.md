# Guía de Capturas de Pantalla / Screenshot Guide

Para completar la presentación visual de **Comunal_Alerts**, se recomiendan **5 capturas de pantalla principales** (2 del Panel Web + 3 de la App Android). Solo necesitás **reemplazar los archivos PNG de esta carpeta conservando el mismo nombre**: tanto `README.md`, `README.es.md`, como los folletos HTML se actualizarán automáticamente.

---

## Capturas recomendadas (5 en total)

| # | Archivo | Origen | Qué mostrar | Formato sugerido |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `01-panel-envio.png` | **Panel Web (Desktop)** | Pantalla principal del panel: formulario **"Emitir nueva alerta"** (con selector de prioridad Normal/Alta) y parte del **Historial de avisos** mostrando etiquetas `ALTA` / `NORMAL`, `Enviado` y `2FA activo`. | Horizontal (`1280×720` o `1440×900`) |
| **2** | `02-panel-seguridad-usuarios.png` | **Panel Web (Desktop)** | Sección desplegada de **Gestión de usuarios (operadores)** y/o **Configuración de la entidad**, mostrando los roles (`Administrador` / `Usuario`) y el estado `2FA activo`. *(Alternativa: pantalla de login o verificación 2FA).* | Horizontal (`1280×720` o `1440×900`) |
| **3** | `03-app-alerta-pantalla.png` | **App Android (Móvil)** | Recepción de un aviso de prioridad **ALTA** en tiempo real: notificación en pantalla bloqueada o la **ventana flotante en pantalla** (diferenciador visual clave). | Vertical (captura directa de celular) |
| **4** | `04-app-ultimo-aviso.png` | **App Android (Móvil)** | Pantalla principal (**Último aviso**) mostrando el nombre de la entidad arriba, el indicador verde **Alertas activas**, la tarjeta del último comunicado y los botones **Cerrar** / **Ver todos los mensajes**. | Vertical (captura directa de celular) |
| **5** | `05-app-historial.png` | **App Android (Móvil)** | Pantalla **Todos los mensajes** con 3 a 5 avisos de ejemplo mezclando prioridad **ALTA** y **NORMAL** para mostrar el contraste visual y la legibilidad. | Vertical (captura directa de celular) |

*(Opcional)* Si además querés agregar una 6.ª captura (`06-app-detalle.png`) con la vista de **Detalle del mensaje**, podés sumarla en esta misma carpeta y enlazarla en los READMEs.

---

## Consejos antes de sacar las capturas

1. **Usá datos de demostración:** configurá un nombre de entidad genérico de prueba (ej.: *"Alertas Municipales — Demo"* o *"Municipio Modelo"*) y redactá 3–4 avisos realistas (ej.: mantenimiento de red de agua, alerta meteorológica, cambio de horario de recolección).
2. **Ocultá datos sensibles:** recortá o tapá la barra de direcciones del navegador si muestra un dominio interno, IP privada o URL de producción, y no muestres códigos QR reales de 2FA ni usuarios reales.
3. **Resolución consistente:** capturá las 2 pantallas web al mismo ancho de ventana y las 3 pantallas móviles en el mismo teléfono o emulador (modo claro o el tema principal que quieras destacar).
