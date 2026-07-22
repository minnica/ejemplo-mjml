# Ejemplo de email con MJML

Este proyecto contiene un email de bienvenida sencillo y responsive. MJML
convierte sus componentes en HTML compatible con los clientes de correo más
comunes.

## Uso

Necesitas Node.js y npm instalados.

```bash
npm install
npm run build
```

El archivo compilado se genera en `dist/bienvenida.html`. Ábrelo en un navegador
para revisar el resultado.

Durante la edición puedes recompilar automáticamente cada cambio:

```bash
npm run watch
```

## Estructura

- `src/bienvenida.mjml`: plantilla fuente que debes editar.
- `dist/bienvenida.html`: HTML final generado para enviar.
- `package.json`: dependencia de MJML y comandos del proyecto.

Antes de usar el email en producción, sustituye el nombre, los textos y las URL
de `example.com`. El envío del mensaje se realiza con un proveedor aparte, como
Amazon SES, Resend, SendGrid o Mailgun.
