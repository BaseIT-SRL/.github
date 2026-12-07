# Cómo trabajamos

## Flujo

1. Toda tarea nace en el gestor de tareas interno. Usá su número en todo.
2. Creá la rama desde `main`: `feature/1234-descripcion-corta` o `fix/1234-...`.
3. Commits chicos con `#1234` en el mensaje.
4. Abrí un Pull Request contra `main` usando la plantilla.
5. Un revisor asignado aprueba. Sin aprobación no se mergea.
6. Merge con *squash*; borrá la rama.

## Seguridad

- **Nunca** subas contraseñas, claves, tokens ni datos de clientes.
- Credenciales de despliegue: GitHub Secrets del repo u organización.
- Si subiste un secreto por error, avisá enseguida y rotalo: borrarlo del repo no alcanza.

## Perfiles junior

Los PRs de perfiles junior los revisa un desarrollador senior. Preferí PRs chicos y frecuentes.
