# 📄 Carta de Presentación Técnica
## Maria Gabriela Rincón León — Desarrolladora de Software

---

Bogotá / Ocaña, Colombia  
📧 mgrl27061@gmail.com · 🔗 https://github.com/GabrielaRincon06

---

Estimado/a equipo de selección:

Me dirijo a ustedes con el interés de explorar oportunidades de desarrollo de software en su organización. Soy **Ingeniera Mecatrónica** con formación en gestión de proyectos tecnológicos y un enfoque práctico en el desarrollo de software orientado a valor de negocio real.

A lo largo de los últimos meses he construido un portafolio de proyectos funcionales, cada uno orientado a resolver problemas concretos utilizando tecnologías modernas. A continuación presento mis proyectos más representativos y las competencias que demuestran:

---

## 🤖 TalentAI Platform — Sistema Inteligente de Selección de Candidatos

Desarrollé una plataforma web completa para la automatización de procesos de Recursos Humanos. El sistema analiza CVs en formato PDF mediante modelos de lenguaje (LLMs vía **OpenRouter**), orquesta el flujo de datos con **n8n Webhooks**, almacena los registros en **Google Sheets** y permite al equipo de RRHH consultar candidatos desde un **Bot de Telegram**.

**Competencias demostradas:**
- Integración de APIs REST con autenticación (`x-api-key`, tokens de acceso).
- Consumo asíncrono de LLMs y diseño de prompts de sistema estructurados para obtener respuestas JSON válidas.
- Diseño de arquitectura frontend SPA en **JavaScript Vanilla** con estado gestionado via `localStorage` y motor de fallback local para operación offline.
- Prevención activa de **XSS** mediante sanitización de entradas y uso de `textContent` en lugar de `innerHTML` para valores dinámicos.
- Visualización de métricas en tiempo real con **Chart.js**.

---

## ✈️ AeroReservas — SPA de Gestión de Reservas de Vuelos

Diseñé e implementé una **Single Page Application** para la reserva y gestión CRUD de vuelos comerciales. La interfaz se comunica con un backend serverless orquestado en **n8n** mediante acciones parametrizadas (`GET_ALL`, `CREATE`, `UPDATE`, `DELETE`).

**Competencias demostradas:**
- Dominio avanzado de **CSS3 Moderno**: sistema de diseño con variables CSS, layouts responsivos con Flexbox/Grid, skeleton loaders y notificaciones toast desacopladas.
- Arquitectura resiliente: **Modo Demostración Local** que conmuta automáticamente a `localStorage` cuando el webhook no está disponible, garantizando operatividad continua.
- Validación de entradas con **expresiones regulares** y función de escape `escHtml()` para mitigación de XSS.
- Gestión de estado de conexión en tiempo real con indicadores visuales (`Conectado / Offline / Modo Demo`).

---

## 🎓 AcmeSchool Portal — Plataforma Académica Modular

Construí una plataforma de gestión académica modular con autenticación por roles (Administrador / Estudiante), administración de usuarios y exámenes, motor de evaluación con temporizador en tiempo real y módulo estadístico de KPIs (`GestionResultados`).

**Competencias demostradas:**
- Arquitectura **JavaScript Modular** multi-pantalla sin frameworks de routing externos.
- Gestión de sesiones y roles con `sessionStorage` y `localStorage` con aislamiento de datos por usuario.
- Motor de cronómetro regresivo con `setInterval` / `clearInterval` y actualización del DOM en tiempo real.
- README que documenta el alcance pedagógico de la autenticación en cliente y la ruta de migración hacia JWT + Backend en producción.

---

## 📦 CampusTech Inventory System — Gestión de Inventarios en Python

Desarrollé un sistema CLI modular en **Python 3** bajo una **arquitectura de tres capas** (Presentación → Lógica de Negocio → Persistencia). El proyecto implementa manualmente el **Algoritmo de Ordenamiento por Inserción (Insertion Sort)**.

**Competencias demostradas:**
- Diseño modular con separación estricta entre `Main.py`, `Procesamiento.py` y `Persistencia.py`.
- Manejo robusto de errores en I/O con JSON: `JSONDecodeError`, `FileNotFoundError` y validación de tipos de datos en entrada.
- Implementación algorítmica: Insertion Sort con complejidad O(n²) en el peor caso y O(n) en el mejor caso, sin dependencia de métodos integrados.
- Uso de estructuras nativas de Python (`set`, `dict`) para deduplicación y cálculo de distribución por categorías.

---

## 💳 ReporteDeGastosPython — CLI de Finanzas Personales

Herramienta de consola para el seguimiento de gastos con cálculo de períodos dinámicos (diario, semanal, mensual), control de topes presupuestarios por categoría y generación de reportes tabulares con la librería `tabulate`.

**Competencias demostradas:**
- Aritmética de fechas con `datetime.strptime`, `timedelta` y resolución de inicio/fin de mes natural con soporte para transición de año.
- Aislamiento de dependencias con `requirements.txt` y entornos virtuales (`venv`).
- Persistencia incremental de datos estructurados en JSON.

---

## 🛠️ Stack Tecnológico

| Categoría | Tecnologías |
| :--- | :--- |
| **Lenguajes** | JavaScript (ES6+), Python 3, HTML5, CSS3 |
| **Automatización & IA** | n8n Workflows, Webhooks HTTP, OpenRouter LLM API, Telegram Bot API |
| **Persistencia** | Google Sheets API, LocalStorage / SessionStorage, JSON File I/O |
| **Visualización** | Chart.js, tabulate (Python) |
| **Control de Versiones** | Git, GitHub (commits semánticos, `.gitignore`, ramas) |
| **Metodología** | Gestión de proyectos, Scrum / Agile, documentación técnica |

---

## 🎓 Formación

**Ingeniería Mecatrónica** — Especialización en Gestión de Proyectos  
Universidad Francisco de Paula Santander Ocaña — Ocaña, Colombia

La formación en ingeniería me proporciona una mentalidad estructurada para el análisis de sistemas, la descomposición de problemas complejos y la orientación a productos funcionales, ejecutables y confiables.

---

Cada uno de los proyectos mencionados es de código abierto, completamente funcional y puede ser evaluado directamente en mi perfil de GitHub: **https://github.com/GabrielaRincon06**.

Estoy disponible para una entrevista técnica, demostración en vivo de los proyectos o cualquier prueba técnica que su proceso de selección requiera.

Agradezco sinceramente su tiempo y consideración.

---

**Maria Gabriela Rincón León**  
Ingeniera Mecatrónica | Desarrolladora de Software  
📧 mgrl27061@gmail.com · 🔗 https://github.com/GabrielaRincon06
