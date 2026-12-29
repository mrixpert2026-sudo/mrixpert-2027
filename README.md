# MRIXpert 2027 — sitio inicial

Sitio estático preparado para Vercel y Supabase.

## Archivos
- `index.html`: página pública, carga solamente módulos, avisos y portada publicados.
- `admin.html`: acceso administrativo con Supabase Auth y edición de módulos, portada, convocatorias, avisos y enlaces a recursos.
- `vercel.json`: configuración sencilla de URL y cabeceras.

## Despliegue en Vercel
Framework preset: **Other**. Build command: dejar vacío. Output directory: `.` (raíz del repositorio). No ejecutar `Deploy` antes de subir estos archivos a GitHub.

## Seguridad
El navegador contiene únicamente la URL del proyecto y la clave publicable de Supabase. Nunca incluir `service_role`, claves secretas ni contraseñas en estos archivos. Las operaciones administrativas dependen de Supabase Auth y las políticas RLS del proyecto.

## Pendientes antes de producción
- Configurar en Supabase Authentication → URL Configuration el Site URL y Redirect URLs del dominio Vercel que se cree.
- Confirmar y publicar los títulos, resúmenes y fechas oficiales de módulos y convocatorias.
- Crear bucket privado de Storage y políticas antes de habilitar carga de PDF o imágenes.
- Probar el inicio de sesión de administrador y cada operación desde el dominio desplegado.
- Añadir el logotipo aprobado y revisar textos finales de marca.
