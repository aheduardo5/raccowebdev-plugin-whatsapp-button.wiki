

A partir de la versión `1.2.0`, el plugin fue modularizado para mejorar su mantenibilidad y escalabilidad.

```
whatsapp-button/
├── whatsapp-button.php         # Archivo principal (bootstrap del plugin)
├── admin/                      # Panel de configuración en el admin
│   ├── settings-page.php       # HTML del panel
│   ├── fields.php              # Callbacks de inputs
│   ├── register-settings.php   # Registro de opciones y campos
│   ├── enqueue.php             # Estilos/scripts del admin
│   └── footer-message.php      # Branding en el admin
├── includes/                   # Lógica del frontend
│   ├── render-button.php       # Botón automático (wp_footer)
│   ├── shortcode.php           # [whatsapp_button]
│   ├── enqueue.php             # Scripts/estilos del frontend
│   └── styles.php              # Inyección de variables CSS
├── assets/                     # Archivos estáticos
│   ├── whatsapp-button.css
│   ├── whatsapp-button.js
│   ├── whatsapp-button-admin.css
│   ├── whatsapp-button-admin.js
│   └── whatsapp-icon.png
```

> Esta arquitectura facilita futuras expansiones, como integración con versiones premium, módulos extra, o compatibilidad con otros sistemas.
