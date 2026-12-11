# Geometric Integrators

Laboratorio interactivo de integración geométrica, desarrollado como parte de la investigación de pregrado **Análisis de sistemas Hamiltonianos e implementación de integradores que conservan su estructura**.

**Autora:** Karla Arriaza Anavalón — Ingeniería Física, Pontificia Universidad Católica de Chile.  
**Mentor:** Manuel Sánchez Uribe.  
**Programa:** Camina a la Academia, 2026.

## Simulaciones

- [Oscilador armónico y péndulo simple](splitting.html) — Compara seis integradores y observa su efecto sobre la trayectoria, el espacio de fases y el error de energía.
- [Flores en el espacio de fases](phase-space.html) — Explora cómo pequeñas regiones se deforman y cómo su área cambia o se conserva bajo distintos integradores.
- [Péndulo esférico](spherical-pendulum.html) — Compara Euler explícito y punto medio implícito con una trayectoria tridimensional y gráficos de energía.
- [Problema de N cuerpos](n-body.html) — Contrasta AVF y Strang VTV en órbitas gravitacionales, desde Kepler hasta configuraciones personalizadas.
- [Raqueta y eje intermedio](rigid-body.html) — Experimenta con la estabilidad de la rotación de un cuerpo rígido y sus invariantes físicos.

## Uso

Abre `index.html` en un navegador moderno o accede al sitio publicado mediante GitHub Pages. Las simulaciones están implementadas en HTML, CSS y JavaScript, y no requieren instalar paquetes ni un servidor de aplicaciones.

Puedes modificar las condiciones iniciales, los parámetros físicos y las opciones de integración disponibles en cada simulación. Los resultados son herramientas de exploración; la conservación de un invariante no garantiza la exactitud de la trayectoria. La simulación de la raqueta corresponde a una exploración complementaria al informe.

## Publicación con GitHub Pages

Sube los archivos a la raíz de la rama `main`. En Settings → Pages, selecciona Deploy from a branch, `main` y `/ (root)`, y guarda los cambios. El enlace del sitio aparecerá en la sección Pages cuando termine el despliegue.
