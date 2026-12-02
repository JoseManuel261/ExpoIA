# EXPOIA 2026

Sitio web de EXPOIA 2026, un evento de inteligencia artificial aplicada a los negocios en Neiva. La aplicación permite conocer el evento, explorar su agenda, realizar un diagnóstico inicial de preparación para la IA y registrarse como asistente. También incluye un cuestionario independiente sobre adopción de IA en empresas del Huila.

## Funcionalidades

- Página principal con información del evento, agenda, sectores, aliados y preguntas frecuentes.
- Diagnóstico interactivo de preparación para la IA. El cálculo se realiza localmente en el navegador; al terminar, el resultado puede acompañar el registro de interés.
- Formulario de inscripción de asistentes, con expectativas y participación en la rueda de negocios.
- Cuestionario de adopción, uso y necesidades de inteligencia artificial de empresas del Huila.
- Formularios conectados a Supabase mediante rutas API del servidor.
- En el dominio `formulario.expoia.com.co`, la ruta raíz (`/`) muestra el cuestionario de empresas.

## Tecnologías

- [Next.js](https://nextjs.org/) 16 con App Router y TypeScript
- [React](https://react.dev/) 19
- [Tailwind CSS](https://tailwindcss.com/) 4
- [Supabase](https://supabase.com/) para almacenar inscripciones y respuestas
- [Three.js](https://threejs.org/) y React Three Fiber para elementos visuales 3D
- [Framer Motion](https://www.framer.com/motion/) para animaciones

## Requisitos

- Node.js y npm instalados
- Un proyecto de Supabase para guardar los datos enviados por los formularios

## Configuración local

1. Clona el repositorio y entra al directorio del proyecto.
2. Instala las dependencias:

   ```bash
   npm install
   ```
3. Crea un archivo `.env.local` en la raíz y configura las credenciales del servidor:

   ```dotenv
   SUPABASE_URL=https://tu-proyecto.supabase.co
   SUPABASE_SERVICE_ROLE_KEY=tu_service_role_key
   ```

   Obtén estos valores desde la configuración de API de tu proyecto Supabase. La clave `SUPABASE_SERVICE_ROLE_KEY` es confidencial: no la publiques, no la incluyas en el repositorio y no la expongas en variables `NEXT_PUBLIC_*`. Las operaciones con esta clave se ejecutan únicamente en las rutas API del servidor.
4. En el SQL Editor de Supabase, ejecuta el contenido de [`supabase/schema.sql`](./supabase/schema.sql) para crear las tablas requeridas.
5. Inicia el servidor de desarrollo:

   ```bash
   npm run dev
   ```
6. Visita [http://localhost:3000](http://localhost:3000). El cuestionario de empresas también está disponible en `/cuestionario-empresas-huila`.

## Comandos disponibles

| Comando           | Descripción                                                                    |
| ----------------- | ------------------------------------------------------------------------------- |
| `npm run dev`   | Inicia Next.js en modo desarrollo.                                              |
| `npm run build` | Genera la compilación de producción usando Webpack.                           |
| `npm run start` | Sirve la compilación de producción; ejecútalo después de `npm run build`. |
| `npm run lint`  | Ejecuta ESLint sobre el proyecto.                                               |

## Rutas principales

| Ruta                                | Descripción                                                                                                     |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `/`                               | Página principal del evento. En el host `formulario.expoia.com.co`, se reescribe al cuestionario de empresas. |
| `/cuestionario-empresas-huila`    | Cuestionario sobre adopción de IA en empresas del Huila.                                                        |
| `POST /api/registro-completo`     | Guarda las inscripciones actuales de asistentes.                                                                 |
| `POST /api/registro`              | Guarda registros de interés y admite el formato de inscripción anterior.                                       |
| `POST /api/cuestionario-empresas` | Guarda las respuestas del cuestionario empresarial.                                                              |

Las rutas de formularios almacenan la información en las tablas `registros_completos`, `registros_interes` y `cuestionarios_empresas_huila`, respectivamente. El diagnóstico de la página principal no requiere conexión con un servicio de IA.

## Estructura del proyecto

```text
src/
  app/
    api/                         Rutas API para los formularios
    cuestionario-empresas-huila/ Página del cuestionario empresarial
    globals.css                  Estilos globales
    layout.tsx                   Layout y metadatos de la aplicación
    page.tsx                     Página principal
  components/                    Secciones y componentes de interfaz
  lib/                           Cliente de Supabase y lógica del diagnóstico
supabase/
  schema.sql                     Esquema de las tablas de Supabase
public/                          Imágenes, logos y recursos estáticos
```

## Despliegue

La aplicación puede desplegarse en una plataforma compatible con Next.js. Configura `SUPABASE_URL` y `SUPABASE_SERVICE_ROLE_KEY` como variables de entorno del servidor en el entorno de despliegue, ejecuta `npm run build` y luego `npm run start` (o utiliza el flujo de compilación de la plataforma elegida). Si se publica el cuestionario bajo `formulario.expoia.com.co`, configura ese dominio para que Next.js reciba las solicitudes y aplique la reescritura definida en `next.config.mjs`.
