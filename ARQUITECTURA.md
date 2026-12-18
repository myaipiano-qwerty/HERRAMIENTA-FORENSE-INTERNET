# Arquitectura preliminar

**Estado: propuesta de diseño; pendiente de investigación y validación.**

## Principios de diseño

La arquitectura deberá priorizar privacidad, modularidad, trazabilidad, seguridad y posibilidad de auditoría. Se evitará recopilar o centralizar datos personales que no sean necesarios.

## Módulos conceptuales

### 1. Interfaz de investigación
Permite introducir consultas, definir el alcance de una búsqueda y revisar los resultados.

### 2. Conectores de fuentes
Módulos independientes para consultar fuentes públicas y servicios compatibles. Cada conector deberá respetar las condiciones de uso, límites técnicos y requisitos legales de la fuente.

### 3. Análisis de contenidos
Herramientas intercambiables para comparar imágenes, vídeo, audio y texto. Los resultados se expresarán como medidas o indicios, no como certezas de identidad o infracción.

### 4. Registro de procedencia
Almacena referencias, fechas de observación, metadatos disponibles y relaciones entre versiones.

### 5. Custodia de evidencias
Gestiona archivos y registros con controles de integridad, acceso y trazabilidad. Se estudiarán opciones locales para que la persona conserve el control de sus datos.

### 6. Generación de informes
Produce informes legibles, exportables y con referencias a las fuentes y métodos utilizados.

### 7. Ayuda informativa
Organiza información general sobre derechos y posibles procedimientos, con límites claros y sin sustituir el criterio profesional.

## Flujo conceptual

1. La persona define qué desea investigar.
2. La herramienta consulta fuentes permitidas.
3. Los resultados se registran con su contexto.
4. Los módulos de análisis identifican coincidencias o indicios.
5. La persona revisa los resultados.
6. Se conservan las evidencias seleccionadas y se genera un informe.

## Cuestiones técnicas pendientes

- Aplicación local, web o arquitectura híbrida.
- Tecnologías de búsqueda y comparación.
- Almacenamiento local y cifrado.
- Gestión de permisos y credenciales.
- Formatos de exportación y preservación.
- Interoperabilidad y estándares de metadatos.
- Pruebas de seguridad, accesibilidad y rendimiento.

No se ha elegido todavía un lenguaje, framework, proveedor ni modelo de IA. Las decisiones deberán justificarse mediante prototipos y evaluación comunitaria.
