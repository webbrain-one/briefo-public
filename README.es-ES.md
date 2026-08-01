

# Briefo – App Social de Noticias y Finanzas Impulsada por Perplexity

Briefo es una aplicación de redes sociales móviles que ofrece un feed de noticias generado por IA y información sobre empresas.  Los usuarios pueden:
* Seguir historias de noticias en tiempo real, curadas automáticamente a través de la API de Perplexity, y filtrarlas por 17 categorías.
* Discutir y compartir artículos con amigos dentro de chats privados o hilos de comentarios públicos.
* Seguir una lista de vigilancia personalizada de empresas y solicitar análisis financieros impulsados por IA o noticias recientes.
* Generar informes de investigación profunda de empresas basados en 12 criterios diferentes que el usuario puede seleccionar.
* Chatear con un asistente de IA de propósito general que conoce las noticias y empresas favoritas del usuario.

---
## Tabla de Contenidos
1.  [Tecnologías](#tech-stack)
2.  [Instalación](#installation)
3.  [Características](#features)
4.  [Licencia](#license)
5.  [Contacto](#contact)

---
## Tecnologías

* **Frontend** – React Native con Expo Router (TypeScript).  Una sola base de código apunta a iOS, Android y Web.

* **Backend** – [Supabase](https://supabase.com/) (PostgreSQL, seguridad a nivel de fila, tiempo real) aloja los datos y la autenticación.

* **Supabase Edge Functions (TypeScript en Deno)** – microservicios sin servidor que llaman a APIs externas y escriben de vuelta en la base de datos:
  * `perplexity-news` – genera el feed de noticias diario (títulos, resúmenes, enlaces, imágenes de portada, categorías) con las APIs de Perplexity y LinkPreview
  * `perplexity-chat` – impulsa el asistente de chat general de IA en la aplicación con la API de Perplexity
  * `perplexity-research` – produce informes de investigación profunda y extensos sobre empresas que el usuario puede guardar con la API de Perplexity
  * `portfolio-tab-data` – obtiene instantáneas de cotizaciones en vivo desde la API de Alpaca
  * `stock-detail` – información más detallada de la empresa utilizando la API de Alpha Vantage
  * Helpers de notificación: `create-chat-notification`, `create-friend-request-notification`, `create-accepted-request-notification`, `daily-news-suggestions`

* **APIs de Terceros** – Perplexity AI, Alpaca Market Data, Alpha Vantage y LinkPreview

* **Hooks** – Hooks de obtención de datos al estilo React-Query dentro de `lib/` y `hooks/`.

* **Pruebas** – ESLint, Prettier, Expo Lint.

* **Datos** – la carpeta types contiene todas las tablas de datos en el backend de Supabase

---
## Instalación

1. **Clonar (repositorio privado):**
   ```bash
   git clone git@github.com:adamblackman/briefo.git
   cd briefo
   ```

2. **Prerrequisitos**
   * Node 18 LTS+
   * npm
   * Expo CLI (`npm i -g expo-cli`)
   * Supabase CLI (≥ 1.0) para emulación local / despliegue de funciones

3. **Instalar dependencias**
   ```bash
   npm install
   ```

4. **Variables de entorno** – crea un archivo `.env` (raíz) y un `.env.local` dentro de `supabase/` (consumido por las funciones edge).
   ```env
   # Frontend

   # Secretos de funciones edge (establecidos mediante `supabase secrets set` en CI o desarrollo local)
   MY_SUPABASE_URL=https://<project>.supabase.co
   MY_SUPABASE_SERVICE_ROLE_KEY=...
   PERPLEXITY_API_KEY=...
   LINKPREVIEW_API_KEY=...
   ALPACA_API_KEY=...
   ALPACA_SECRET_KEY=...
   ```

6. **Iniciar el servidor de desarrollo de Expo**
   ```bash
   npx expo start
   ```
   Luego escanea el código QR o haz clic en i en Mac para el simulador de iOS

7. **Desplegar Edge Functions** (opcional)
   ```bash
   supabase functions deploy perplexity-news portfolio-tab-data ...
   ```

---
## Características

* **Newsfeed** – La IA genera un nuevo conjunto de artículos cada día automáticamente a través de una función cron programada.  Cada tarjeta incluye una imagen de portada y un ícono de enlace opcional que abre la fuente externa original.  Al tocar una tarjeta se abre un resumen a pantalla completa que:
  * Muestra citas formateadas correctamente vinculadas a las fuentes externas
  * Permite a los usuarios dar me gusta 👍 o no me gusta 👎 al artículo
  * Proporciona la acción de Compartir con un Amigo y un hilo de comentarios completo donde los comentarios mismos tienen contador de me gusta/no me gusta y permiten tocar el perfil de un comentador para hacer amigos

* **Portafolio** – Muestra una lista personalizada de acciones.  Los usuarios pueden buscar cualquier símbolo y añadirlo a su lista.  Seleccionar un símbolo abre **StockDetail** con:
  * Gráficos interactivos para 1D, 1S, 1M, 3M, YTD, 1A y 2A
  * Máximas / mínimas de 52 semanas, capitalización bursátil, ratio P/E y una breve descripción de la empresa
  * Opciones con un solo toque para solicitar un análisis financiero de IA o un resumen de noticias recientes
  * Un generador de **Informes de Investigación Profunda** donde los usuarios eligen entre 12 criterios – `management`, `competitors`, `outlook`, `risks`, `margins`, `valuation`, `capital_structure`, `research_development`, `revenue_breakdown`, `productivity_metrics`, `m&a_activity` y `supply_chain` – y la función edge devuelve un informe extenso

* **Página de Chat** – Contiene:
  * Un chat general de Perplexity AI que recuerda las categorías favoritas, empresas y conversaciones pasadas del usuario
  * Un botón "Nuevo Chat" para crear discusiones 1-a-1 o grupales con amigos

* **Página de Perfil** – Perfil visible públicamente con avatar, biografía y los comentarios recientes del usuario.  Aquí el usuario puede:
  * Gestionar amigos y solicitudes de amistad entrantes (aceptar / rechazar)
  * Buscar nuevos amigos
  * Editar nombre, nombre de usuario, biografía, empresas favoritas y categorías de noticias preferidas

* **Pestaña de Notificaciones** – Consolida sugerencias de noticias, mensajes de chat no leídos, nuevas solicitudes de amistad y aceptaciones de solicitudes de amistad en un solo feed.

---
## Licencia

```
Copyright © 2025 Adam Blackman.  Todos los derechos reservados.

Esta base de código es propiedad y confidencial.  Se suministra únicamente para evaluación en conexión con el hackathon especificado.  No se otorga licencia, expresa o implícita, para ningún otro uso, divulgación, reproducción o distribución.

Al patrocinador del hackathon y a Devpost se les otorga una licencia no exclusiva y totalmente pagada para revisar, juzgar y promocionar públicamente la presentación según las reglas del evento por un período de tres (3) años.
```
