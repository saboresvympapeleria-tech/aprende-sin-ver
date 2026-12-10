# Aprende Sin Ver

**Escuela de autonomía, aprendizaje e independencia.**

Aplicación web progresiva accesible para aprender tecnología, tareas del hogar, cocina segura, estudio, trabajo, movilidad y adaptación a la pérdida de visión.

## Funciones de esta versión
- Interfaz en español, inglés y portugués para los controles principales.
- Tutorial guiado paso a paso.
- Controles de tamaño de texto, alto contraste y lectura en voz alta.
- Clases con instrucciones y advertencias de seguridad.
- Pantalla preparada para Google, Apple y código de seis dígitos por correo.
- Navegación por teclado y compatibilidad básica con lectores de pantalla.

## Autenticación: configuración necesaria
La pantalla de acceso ya está conectada al flujo de autenticación de Supabase, pero **no funcionará hasta que el administrador configure un proyecto**. No introduzcas datos de acceso mientras aparezca el aviso de configuración pendiente.

1. Crea un proyecto en Supabase y abre Authentication → URL Configuration. Añade el dominio HTTPS definitivo de esta aplicación a Site URL y Redirect URLs.
2. En Authentication → Providers, habilita Google y Apple. Para cada proveedor debes crear su configuración OAuth en Google Cloud Console o Apple Developer y copiar los identificadores y secretos en el panel seguro de Supabase. Nunca guardes secretos OAuth en este repositorio.
3. En Project Settings → API, copia Project URL y la clave pública anon/publishable. Pega esos dos valores en auth-config.js reemplazando TU_SUPABASE_PROJECT_URL y TU_SUPABASE_ANON_PUBLIC_KEY. La clave pública del cliente puede estar en el navegador; las claves secretas de servicio jamás.
4. En Authentication → Email, configura el proveedor de correo y la plantilla para enviar un código de acceso de seis dígitos. El usuario puede escribir una dirección Gmail y recibirá allí el código; no se accede a su cuenta Gmail ni se pide su contraseña.
5. Prueba Google, Apple y correo en el dominio publicado. Para Apple necesitas una cuenta de desarrollador Apple y configuración de Sign in with Apple.

La autenticación depende de Supabase y de las credenciales oficiales de cada proveedor. Los botones no simulan un inicio de sesión si falta esa configuración.

## Publicación
Publica mediante HTTPS (por ejemplo, GitHub Pages). La instalación como aplicación web progresiva requiere un sitio HTTPS. Verifica que GitHub Pages esté habilitado y que el flujo de publicación termine correctamente.

## Ejecutar y probar
Abre el sitio publicado con un navegador compatible. La voz utiliza la síntesis de voz disponible en el dispositivo. El idioma cambia los controles principales; varias lecciones de esta versión todavía están en español.

## Seguridad y accesibilidad
- Nunca compartas contraseñas ni códigos de acceso.
- No se deben aprender cruces de calle, uso de cuchillos, fuego, químicos ni manejo de medicamentos únicamente con instrucciones en pantalla. Se requiere capacitación y apoyo adecuado.
- Una pérdida repentina de visión requiere atención médica urgente.
- Esta aplicación es una guía educativa, no sustituye rehabilitación, formación presencial ni atención médica.
