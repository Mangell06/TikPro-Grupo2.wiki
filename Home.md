

## 🚀 Presentación del proyecto

Este proyecto es una **plataforma tipo Tinder para proyectos** que permite descubrir ideas y personas de forma rápida y sencilla.  
Los usuarios pueden explorar proyectos, mostrar interés y hacer match para empezar a colaborar.

El objetivo es **facilitar la creación de equipos** y conectar personas con intereses similares, sin procesos largos ni complicados.  
La plataforma apuesta por una experiencia **intuitiva, visual y directa**, pensada para centrarse en lo importante: crear proyectos juntos.

LINK VIDEO YOUTUBE:
https://youtu.be/spcjqmqcYH4

<html><head></head><body><h2>1. Look &amp; Feel</h2><h3> 🎨 Paleta de colores

| Color              | Código HEX | Uso en la aplicación |
|--------------------|------------|----------------------|

| **Azul principal** | `#1f3c88`  | Botones principales, títulos y foco en inputs |
| **Azul secundario**| `#4e9af1`  | Hover de botones, acciones secundarias |
| **Azul oscuro**    | `#0f2027`  | Fondo principal (background) |
| **Gris neutro**    | `#555555`  | Labels y texto secundario |
| **Rojo error**     | `#c0392b`  | Mensajes de error y alertas |


<p><strong>Criterio:</strong><br>Paleta basada en tonos azules para transmitir seguridad, profesionalidad y coherencia visual. El rojo se reserva exclusivamente para errores.</p><hr><h3>🔤 Tipografías (2 fonts)</h3><h4>Font principal</h4><p><strong>Segoe UI</strong><br>Uso:</p><ul><li><p>Texto general</p></li><li><p>Formularios</p></li><li><p>Títulos y botones</p></li></ul><p>Motivo: Tipografía moderna, limpia y muy legible en entornos web.</p><hr><h4>Font secundaria</h4><p><strong>Tahoma</strong><br>Uso:</p><ul><li><p>Labels</p></li><li><p>Textos secundarios</p></li><li><p>Mensajes informativos</p></li></ul><p>Motivo: Buena legibilidad en tamaños pequeños y alta compatibilidad.</p><hr><h3>🎯 Objetivo del Look &amp; Feel</h3><p>Definir una interfaz:</p><ul><li><p>Moderna y profesional</p></li><li><p>Visualmente coherente</p></li><li><p>Clara y fácil de usar</p></li><li><p>Consistente en todas las pantallas de la aplicación</p></li></ul></body></html>

## 🚀 DIAGRAMA BD

<img width="1189" height="771" alt="BBDD_Diagrame" src="https://github.com/Mangell06/TikPro-Grupo2/blob/dev/digrama_db.png" />

## 🚀 Instalacion

<p>Clona el repositorio y entra en la carpeta del proyecto:</p> 

<pre><code>git clone https://github.com/Mangell06/TikPro-Grupo2.git cd TikPro-Grupo2 </code></pre> 

<p>Instala todas las dependencias con Composer:</p> 

<pre><code>composer install</code></pre> 

<p>Crea la base de datos y las tablas ejecutando el script SQL:</p> 

<pre><code>mysql -u TU_USUARIO -p < config/bbdd-creation.sql </code></pre> 

<p>Configura las credenciales de conexión en <code>includes/database.php</code>:</p> 

<pre><code>$host = 'localhost'; $db = 'simbiodb'; $user = 'TU_USUARIO'; $pass = 'TU_PASSWORD'; $charset = 'utf8mb4'; </code></pre> 

<p>Asegúrate de que las carpetas de subida y logs tengan permisos de escritura:</p> 

<pre><code>mkdir -p uploads/videos preuploads logs chmod -R 775 uploads videos preuploads logs </code></pre> 

<p>Accede al proyecto desde tu navegador:</p> <pre><code>http://localhost/TikPro-Grupo2/ </code></pre> 

<p><strong>Nota:</strong> Para usar la compresión de videos con PHP-FFMpeg necesitas instalar los binarios de FFmpeg y FFProbe. Sin ellos, la compresión no funcionará.</p>