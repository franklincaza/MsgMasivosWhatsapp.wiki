# Wiki del Proyecto: Bot de Recordatorio de Pagos

## 📌 Inicio
Este bot automatiza el envío de recordatorios de pagos a través de WhatsApp usando RPA en Python.

## 🧰 Instalación

### Requisitos
- Python 3.8+
- rpa-framework

```bash
pip install rpa-framework
```

## ▶️ Uso

1. Abre WhatsApp Desktop.
2. Ejecuta el script con:
   ```bash
   python main.py
   ```

## 🧾 Estructura del Excel

Debe contener una hoja llamada `BD` con estas columnas:

- Teléfono
- Nombre
- Apellido
- Servicio
- Fecha de vencimiento
- Monto

## 📝 Plantilla de Mensaje

Ejemplo en `mensaje.txt`:

```
Hola [Nombre y apellido], Esperamos que estés disfrutando tu [servicio]. Queríamos mencionar brevemente que aún no hemos recibido tu pago. No te preocupes, la factura vence apenas en [fecha] una semana a partir de hoy , con un monto a pagar de [monto a pagar] , espero que tenga un excelente dia.
```

Los campos entre corchetes son reemplazados automáticamente.

## 🛠️ Solución de Problemas

- Verifica que WhatsApp Desktop esté abierto.
- Asegúrate de tener permisos de automatización activos.

## 🚀 Mejoras Futuras

- Interfaz gráfica (GUI)
- Confirmación de recepción de mensajes
- Exportar logs de errores

