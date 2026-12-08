Viola Studio
​Viola Studio es una aplicación web single-file y offline pensada para escribir, visualizar, reproducir y estudiar partituras para viola con asistencia de digitación en 1.ª posición (music.html). Funciona directamente en el navegador mediante HTML5 Canvas 2D, Web Audio API y localStorage, sin necesidad de servidor ni dependencias externas.
​Características principales
​Pentagrama multicompás interactivo: Muestra múltiples compases apilados verticalmente con soporte para clave de do (alto) y clave de sol, líneas adicionales, alteraciones y creación/selección de notas mediante clic (incluyendo Shift + clic para sostenidos en modo edición).
​Digitación automática y manual para viola: Calcula sugerencias de cuerda (IV do 3, III sol 3, II re 4, I la 4), dedo (0 al aire a 4) y extensiones (º#, ºb) a partir de una tabla de 1.ª posición, permitiendo fijar digitaciones manuales (resaltadas en violeta) o volver al modo automático.
​Carril horizontal sincronizado: Desplaza en tiempo real un carril dividido por cuerdas con marcas de compás y velocidad de scroll ajustable para acompañar la lectura y la ejecución.
​Síntesis de audio y modos de estudio: Reproduce las partituras con un sintetizador basado en Web Audio API (con cuenta previa, control de tempo entre 40 y 200 BPM, atajos de teclado Espacio para pausar/reanudar y Esc para detener) e incluye modo Práctica con bucle por compás.
​Gestión de proyectos en JSON y autoguardado: Permite crear proyectos nuevos, agregar o eliminar compases vacíos, importar/exportar partituras en formato .json (como el ejemplo incluido en el repositorio) y guarda el progreso automáticamente en localStorage.
​Uso rápido
​1. Abrí music.html en cualquier navegador moderno (desde un servidor local o directamente desde el sistema de archivos).
​2. Hacé clic sobre el pentagrama en Modo Edición para agregar notas, o usá Cargar .json para abrir una partitura existente.
​3. Ajustá el Tempo y el Scroll, seleccioná Edición o Práctica (loop compás) y presioná ▶ Play (o la barra espaciadora) para escuchar y seguir el recorrido.