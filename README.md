# Ejemplo de email con MJML

Este proyecto contiene un email de bienvenida sencillo y responsive. MJML
convierte sus componentes en HTML compatible con los clientes de correo más
comunes.

## Uso

Necesitas Node.js y npm instalados.

```bash
npm install
npm start
```

`npm start` compila todas las plantillas y levanta un servidor local. La terminal
mostrará la dirección de acceso, normalmente `http://localhost:3000`.

Para compilar sin iniciar el servidor:

```bash
npm run build
```

Los archivos compilados se generan en `dist/`. Si ya están generados y solo
quieres volver a servirlos, ejecuta:

```bash
npm run preview
```

Durante la edición puedes recompilar automáticamente cada cambio:

```bash
npm run watch
```

## Estructura

- `src/bienvenida.mjml`: plantilla fuente que debes editar.
- `src/aplatam/`: ejemplo modular de migración del sistema descrito en `APLATAM.md`.
- `src/aplatam/continental/`: migración MJML del correo de validadores de maestrías.
- `dist/bienvenida.html`: HTML final generado para enviar.
- `dist/aplatam-maestria.html`: campaña AP LATAM compilada.
- `dist/1_CONT_M_PreLead_Validadores.html`: reproducción compilada del correo Continental.
- `package.json`: dependencia de MJML y comandos del proyecto.

El análisis y las equivalencias de la migración están documentados en
`MIGRACION-APLATAM-MJML.md`.

Antes de usar el email en producción, sustituye el nombre, los textos y las URL
de `example.com`. El envío del mensaje se realiza con un proveedor aparte, como
Amazon SES, Resend, SendGrid o Mailgun.
