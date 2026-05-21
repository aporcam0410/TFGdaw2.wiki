| Fecha | Título | Descripción | Estado |
| :--- | :--- | :--- | :---: |
| 01/03/2026 | Definición del proyecto | Definición de la temática, objetivos principales y alcance de la aplicación de gestión de citas para clínica de psicología. | Completada |
| 01/03/2026 | Diseño en Figma | Diseño de las vistas principales de la aplicación en Figma: Inicio, Psicólogos, Nosotros, Contacto, Login y Registro. | Completada |
| 01/03/2026 | Planificación de la arquitectura | Definición de la arquitectura del sistema: frontend React con Vite, backend Laravel 12 como API REST y base de datos MySQL. | Completada |
| 01/03/2026 | Diseño del esquema de base de datos | Diseño del modelo entidad-relación con las entidades principales: usuarios, psicólogos, servicios, citas, modalidades y estados. | Completada |
| 15/03/2026 | Creación del proyecto frontend | Creación del proyecto frontend con React 18 y Vite. Configuración inicial de React Router DOM y CSS Modules. | Completada |
| 15/03/2026 | Estructura de carpetas del frontend | Organización de la estructura de carpetas separando views, components, context y utils. | Completada |
| 15/03/2026 | Componente Header | Desarrollo del componente Header con navegación principal entre las vistas públicas y privadas según el rol del usuario. | Completada |
| 15/03/2026 | Componente Footer | Desarrollo del componente Footer con información de contacto de la clínica. | Completada |
| 15/03/2026 | Vista Inicio | Desarrollo de la vista Inicio con presentación de la clínica, psicólogos destacados y llamada a la acción. | Completada |
| 15/03/2026 | Vista Nosotros | Desarrollo de la vista Nosotros con información del equipo de psicólogos y la misión de la clínica. | Completada |
| 01/04/2026 | Vista Psicólogos | Desarrollo de la vista Psicólogos para mostrar el listado de psicólogos con foto, especialidad y servicios que ofrecen. | Completada |
| 01/04/2026 | Vista Contacto | Desarrollo de la vista Contacto con formulario de contacto y envío de correo electrónico a la clínica. | Completada |
| 01/04/2026 | Vistas Login y Registro | Creación de las vistas Login y Registro para el acceso y alta de nuevos usuarios. | Completada |
| 01/04/2026 | Contexto de autenticación | Implementación del AuthContext en React para gestionar la sesión del usuario y el token de acceso. | Completada |
| 01/04/2026 | Componente ProtectedRoute | Creación del componente ProtectedRoute para proteger rutas privadas según el rol del usuario autenticado. | Completada |
| 01/04/2026 | Configuración de endpoints | Configuración del archivo de endpoints centralizando todas las rutas de la API y la URL base. | Completada |
| 15/04/2026 | Creación del proyecto backend | Creación del proyecto backend en Laravel 12 con estructura inicial y configuración del entorno de desarrollo con Docker. | Completada |
| 15/04/2026 | Configuración de la base de datos | Configuración de la base de datos MySQL en AWS Aurora RDS y conexión desde Laravel. | Completada |
| 15/04/2026 | Migraciones y modelos | Creación de migraciones y modelos Eloquent principales: Usuario, Psicologo, Servicio, Cita, Modalidad y EstadoCita. | Completada |
| 15/04/2026 | Autenticación con Sanctum | Implementación de Laravel Sanctum para autenticación por tokens de API. Endpoints de login, registro y logout. | Completada |
| 15/04/2026 | Controladores CRUD | Implementación de controladores API para psicólogos, servicios, usuarios y citas con validaciones. | Completada |
| 15/04/2026 | Rutas API | Creación de todas las rutas API en routes/api.php con los middleware de autenticación y autorización por rol. | Completada |
| 01/05/2026 | Vista Mis Citas | Desarrollo de la vista Mis Citas con historial de citas pasadas, presentes y futuras del cliente. | Completada |
| 01/05/2026 | Vista Agendar Cita | Desarrollo de la vista Agendar Cita con selección de psicólogo, servicio, fecha y franja horaria disponible. | Completada |
| 01/05/2026 | Lógica de disponibilidad | Implementación de la lógica backend para calcular franjas horarias disponibles según el servicio, psicólogo y citas existentes. | Completada |
| 01/05/2026 | Vista Perfil | Desarrollo de la vista Perfil para que el usuario pueda consultar y editar sus datos personales. | Completada |
| 01/05/2026 | Panel de administración | Desarrollo del panel de administración con CRUD completo de psicólogos, servicios, usuarios y citas. | Completada |
| 01/05/2026 | Subida de foto de psicólogos | Implementación de la subida de foto en el formulario de creación y edición de psicólogos en el panel admin. | Completada |
| 01/05/2026 | Vistas Olvidar y Restablecer contraseña | Desarrollo de las vistas Olvidar contraseña y Restablecer contraseña con validación de token. | Completada |
| 01/05/2026 | Flujo de recuperación de contraseña | Implementación del flujo completo de recuperación de contraseña: envío de correo con enlace al frontend de Vercel. | Completada |
| 15/05/2026 | Conexión frontend con API | Conexión del frontend React con la API Laravel mediante Axios. Configuración de interceptores para el token de autenticación. | Completada |
| 15/05/2026 | Configuración CORS | Configuración de CORS en Laravel para permitir peticiones desde el dominio de Vercel. | Completada |
| 15/05/2026 | Despliegue backend en AWS EC2 | Despliegue del backend Laravel en AWS EC2 con Nginx y PHP-FPM 8.4. Configuración del servidor y permisos. | Completada |
| 15/05/2026 | Despliegue frontend en Vercel | Despliegue del frontend React en Vercel y configuración de variables de entorno de producción. | Completada |
| 15/05/2026 | Proxy Vercel para mixed content | Configuración del proxy en vercel.json para redirigir las peticiones /api/ y /fotos/ a EC2 y evitar el bloqueo de mixed content. | Completada |
| 15/05/2026 | Subida de fotos en base64 | Implementación de la conversión de imágenes a base64 en el frontend para compatibilidad con el proxy de Vercel. | Completada |
| 15/05/2026 | Configuración del correo SMTP | Configuración del envío de correos mediante SMTP Gmail para el formulario de contacto y la recuperación de contraseña. | Completada |
| 15/05/2026 | Variables de entorno en producción | Configuración de las variables de entorno en EC2 y Vercel: URL de la app, URL del frontend, credenciales de base de datos y correo. | Completada |
| 21/05/2026 | Corrección de estado de citas | Corrección del valor del estado "Finalizada" en base de datos para que coincida con la lógica del backend. | Completada |
| 21/05/2026 | Renombrar Home a Inicio | Renombrado del enlace "Home" a "Inicio" en el menú de navegación principal. | Completada |
| 21/05/2026 | Corrección del correo en producción | Corrección del transporte de correo en EC2 para desactivar la verificación SSL de Gmail (smtp-noverify). | Completada |
| 21/05/2026 | Corrección 404 en restablecer contraseña | Corrección del error 404 al acceder a la ruta de restablecer contraseña añadiendo el catch-all de SPA en vercel.json. | Completada |
| 21/05/2026 | Actualización del README | Actualización del README con la estructura profesional del proyecto: temática, objetivos, funcionalidades, tecnologías y despliegue. | Completada |
| 21/05/2026 | Pruebas finales en producción | Revisión y pruebas finales de todas las funcionalidades en el entorno de producción (Vercel + EC2). | Completada |
