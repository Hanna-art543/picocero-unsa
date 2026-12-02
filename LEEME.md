# Sistema de Coordinación y Carga Académica · EPIS UNSA (v3)

Prototipo funcional en **un solo archivo `index.html`** (HTML + CSS + JavaScript, sin servidor). Se abre con doble clic o se publica tal cual en GitHub Pages.

## Persistencia
- Los datos (semestres, cursos, matrícula, actividades, encuestas, respuestas, demostraciones, historial y sesión) se guardan en **localStorage**.
- Los sílabos (PDF, DOCX, ODT o TXT) se guardan en **IndexedDB**.
- Se conservan al recargar y al cerrar sesión **en el mismo navegador**. No se comparten entre computadoras porque no hay servidor.
- «Restablecer datos de demostración», en la pantalla de inicio de sesión, borra todo y vuelve a los datos iniciales.

## Archivos de prueba (carpeta `archivos_prueba`)
Estos archivos también están incluidos dentro de `index.html`, así que los botones de ejemplo funcionan sin subirlos.

| Archivo | Para qué sirve |
|---|---|
| `semestre_2026B.txt` | Semestre completo: 4 cursos, 1 curso de otra escuela, 4 docentes, 12 estudiantes con delegados, feriados y evaluaciones. Es el semestre precargado. |
| `semestre_2027A_prueba.txt` | Semestre nuevo para demostrar la creación por carga masiva. |
| `silabo_*.txt` (4) | Sílabos de prueba de 2026-B. El código del curso en el nombre del archivo permite asociarlos automáticamente. |
| `demo_caso_documento.txt` | Caso del documento v2. Debe dar costos 42, 41, 76, 45 y 122, y recomendar el martes. |
| `demo_feriado_y_separacion.txt` | Examen con fecha tentativa en feriado y con la regla de separación G entre exámenes. |

Formato de los .txt: una línea por registro, `TIPO|campo|campo…`, y `#` para comentarios. Los tipos son SEMESTRE, DOCENTE, CURSO, ESTUDIANTE, FERIADO, ACTIVIDAD, PROGRAMAR y PARAM. Cada error se informa con su número de línea.

## Demostración completa con los 4 roles
También se puede seguir con **▶ Demo guiada → Recorrido del ciclo**, que tiene 9 pasos y recuerda el paso en que quedó.

1. **Coordinación** (Dirección de Escuela EPIS) → *Semestres, cursos y sílabos*:
   - En «Carga masiva», pulse **4 sílabos de prueba (2026-B)** y luego **Importar todo**. Los 4 sílabos quedan adjuntos.
   - Opcional: cargue `semestre_2027A_prueba.txt`, que crea el semestre 2027-A, y vuelva a activar 2026-B.
   - Opcional: registre un curso a mano con **Registrar curso**, o cree un semestre con **Nuevo semestre**.
2. **Docente** (William Bornas) → *Mis cursos*: ve IHC y OyM, abre el sílabo y gestiona las actividades (editar, mover fecha, eliminar).
3. **Docente** → *Encuestas*:
   - Pulse **Nueva encuesta** y asóciela a una actividad.
   - Opcional: agregue preguntas de escala, de opción múltiple o de texto libre.
   - Pulse **Publicar**.
4. **Docente** → *Registrar actividad*:
   - Registre una práctica calificada de IHC con peso 4 y fecha tentativa 18/11.
   - Pulse **Calcular** y luego **Confirmar fecha**.
   - Al confirmar, también se puede publicar automáticamente la encuesta de esa actividad.
5. **Docente** → *Demostraciones del algoritmo*:
   - Pulse **Nueva demostración**, elija la fuente (datos registrados o archivo .txt) y el día en que la presentará.
   - Avance, retroceda o use **Reproducir**, y luego **Guardar y salir**.
   - Para comprobar que se guarda, recargue la página, entre de nuevo y pulse **Retomar**: continúa en el mismo paso.
   - En la misma pantalla está el **historial de ejecuciones**.
6. **Delegado** (E01 Andrea Mamani) → *Encuestas*: responde la de IHC Examen parcial 2, que está abierta con la fecha simulada 04/11.
7. **Delegado** → *Seguimiento del curso*:
   - Ve quién respondió y quién falta, sin ver las respuestas.
   - Envía un recordatorio a los pendientes.
   - Ve los resultados agregados, que se muestran desde 3 respuestas.
   - Avisa a sus compañeros si el docente movió una fecha.
8. **Estudiante** (por ejemplo, E07) → *Resumen*: ve el recordatorio y responde la encuesta. En *Mis participaciones* queda su registro.
9. **Docente** → *Encuestas → Resultados*:
   - Ve el promedio, la participación, la distribución, los comentarios y la carga real de ese día en el cronograma.
   - Con **Coordinar cambio de fecha** puede volver a pedir la recomendación.
   - Puede descargar el reporte en .txt.
10. **Coordinación** → *Estado del ciclo y reportes*:
    - Ve las 12 etapas del ciclo, el reporte por curso, las encuestas y las ejecuciones.
    - Pulse **Descargar reporte del ciclo (.txt)**.

## Notas
- El acceso es de demostración y no pide contraseña. Los permisos sí se validan en cada acción: un estudiante no puede crear semestres, un docente solo maneja sus cursos y un estudiante solo responde las encuestas de sus cursos.
- Las encuestas son anónimas. El sistema registra quién participó y guarda las respuestas en orden aleatorio, sin vincularlas al estudiante.
- La «Fecha simulada» de la cabecera controla qué encuestas están abiertas. Se guarda por separado para cada semestre.
