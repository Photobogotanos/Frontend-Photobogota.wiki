# Informe de Pruebas de Accesibilidad y Usabilidad — PhotoBogotá

**Estado:** Completo  
**Normativa / Estándar de Referencia:** ISO/IEC 25010 (Subcaracterística de Accesibilidad) & WCAG 2.1 (Niveles A y AA)  

---

## 1. Objetivo del Documento

Identificar y cuantificar, mediante las métricas de **Google Lighthouse** y herramientas de análisis estático, el nivel de accesibilidad y usabilidad de la aplicación **PhotoBogotá** en sus 32 módulos y roles de usuario, como parte del proceso de evaluación de la calidad de experiencia de usuario (*UX*) y cumplimiento normativo.

---

## 2. Cobertura bajo la Norma ISO/IEC 25010 (SQuaRE)

Las pruebas ejecutadas cubren los pilares de la norma **ISO/IEC 25010** referentes a la **Calidad del Producto de Software (Usabilidad)**:

- **Accesibilidad (ISO/IEC 25010 § 4.3.5):** Evaluación del uso de la aplicación por personas con capacidades diversas o mediante tecnologías de asistencia (contraste de color, etiquetas ARIA, lectores de pantalla).
- **Operabilidad (ISO/IEC 25010 § 4.3.3):** Control de navegación fluida mediante teclado, foco visible en elementos interactivos y estructura semántica HTML.
- **Protección contra errores de usuario (ISO/IEC 25010 § 4.3.4):** Validación accesible de formularios e indicadores de estado visuales/auditivos claros.

---

## 3. Entorno y Configuración de Pruebas

- **Herramienta principal de auditoría:** Google Lighthouse (Motor Chromium)
- **Navegadores de prueba:** Google Chrome, Brave Desktop
- **Herramientas de apoyo en código:** 
  - `react-doctor` (Detección de errores sintácticos y de renderizado accesible en componentes React)
  - `eslint-plugin-jsx-a11y` (Linter para buenas prácticas de accesibilidad en JSX)
  - `SonarQube` (Análisis estático de calidad y accesibilidad)

---

## 4. Resultado General de Accesibilidad y Usabilidad

Tras auditar los 32 módulos de la plataforma, la aplicación **PhotoBogotá** alcanzó un **promedio general de accesibilidad del 87.84%**, manteniéndose en un rango de cumplimiento entre el **79% y el 96%** según el flujo evaluado.

### Múltiples Métricas de Calidad Evaluadas (Promedios Consolidados):

- **Promedio General de Accesibilidad:** **87.84%** *(Rango observado: 79% – 96%)*
- **Promedio General de Rendimiento (Performance):** **58.06%**
- **Promedio General de Buenas Prácticas:** **86.38%**
- **Promedio General de SEO:** **90.94%**
- **Promedio Total Consolidado (Lighthouse):** **81.05%**

---

## 5. Matriz Detallada de Auditoría por Módulo

| Módulo / Vista | Rendimiento | **Accesibilidad** | Buenas Prácticas | SEO | Promedio Módulo |
|---|:---:|:---:|:---:|:---:|:---:|
| Crear cuenta | 39 | **83** | 77 | 91 | 72.50 |
| Iniciar sesión | 37 | **89** | 77 | 91 | 73.50 |
| Quiénes somos | 37 | **90** | 77 | 91 | 73.75 |
| Consultar solicitud | 60 | **93** | 77 | 91 | 80.25 |
| Solicitud socio | 37 | **89** | 77 | 91 | 73.50 |
| Inicio | 34 | **92** | 77 | 91 | 73.50 |
| Visualizador logs | 16 | **89** | 77 | 91 | 68.25 |
| Historial moderación | 57 | **86** | 77 | 91 | 77.75 |
| Moderación admin | 57 | **85** | 77 | 91 | 77.50 |
| Mantenimiento sistema | 35 | **96** | 77 | 91 | 74.75 |
| Crear cuenta admin | 37 | **79** | 77 | 91 | 71.00 |
| Usuarios admin | 58 | **84** | 77 | 91 | 77.50 |
| Eliminación cuentas | 38 | **89** | 77 | 91 | 73.75 |
| Dashboard reportes (Admin) | 35 | **89** | 77 | 91 | 73.00 |
| Perfil moderador | 72 | **86** | 96 | 91 | 86.25 |
| Modificar localidades | 70 | **96** | 96 | 90 | 88.00 |
| Modificar categorías | 70 | **96** | 96 | 90 | 88.00 |
| Solicitud membresía | 97 | **88** | 96 | 91 | 93.00 |
| Dashboard reportes (Moderador) | 74 | **89** | 96 | 91 | 87.50 |
| Notificación reportes | 96 | **87** | 96 | 91 | 92.50 |
| Spot miembro | 64 | **86** | 96 | 91 | 84.25 |
| Crear spot socio | 65 | **89** | 96 | 91 | 85.25 |
| Mi perfil miembro | 67 | **86** | 96 | 91 | 85.00 |
| Mapa miembro | 75 | **87** | 96 | 91 | 87.25 |
| Socio reportes | 63 | **89** | 96 | 91 | 84.75 |
| Socio estadísticas | 51 | **88** | 96 | 91 | 81.50 |
| Socio promociones | 72 | **83** | 96 | 91 | 85.50 |
| Socio locales | 67 | **86** | 96 | 91 | 85.00 |
| Socio perfil notificaciones | 52 | **83** | 96 | 91 | 80.50 |
| Socio perfil | 66 | **86** | 96 | 91 | 84.75 |
| Socio crear spot | 74 | **88** | 96 | 91 | 87.25 |
| Socio mapa | 73 | **87** | 96 | 91 | 86.75 |
| **PROMEDIO GENERAL** | **58.06** | **87.84** | **86.38** | **90.94** | **81.05** |

---

## 6. Conclusiones y Hallazgos

- La accesibilidad se mantiene **estable y consistente (promedio de 87.84%)**, sin registrar caídas críticas por debajo del 79% en ningún flujo del sistema.
- **Módulos con mayor cumplimiento (96%):** *Mantenimiento sistema*, *Modificar localidades* y *Modificar categorías*. Cuentan con un marcado semántico HTML estricto, etiquetas de formulario asociadas e interacción por teclado limpia.
- **Módulo con mayor oportunidad de mejora (79%):** *Crear cuenta admin*. Se requiere mejorar la relación de contraste en ciertos botones secundarios y agregar atributos `aria-describedby` en los campos con validaciones dinámicas.
- El uso de **react-doctor**, **ESLint** y **SonarQube** permitió corregir preventivamente elementos interactivos sin rol explícito (`role="button"`), atributos `alt` faltantes en imágenes dinámicas y la gestión del foco en ventanas modales.

---

## 7. Evidencia y Documentación Adjunta

- **Hoja de Cálculo Oficial de Usabilidad:** [Informe Usabilidad PHOTOBOGOTA](https://docs.google.com/spreadsheets/d/11EVQEbjhJfp8KyW7N7sW0DVHf1mUVmlTnjd1waHrtzY/edit?usp=drive_link)
- **Carpeta Drive con Capturas, Auditorías y Reportes PDF:** [PRUEBAS DE USABILIDAD PB 3311942](https://drive.google.com/drive/folders/1JuFH2s8N7nJwPXqnXSon4i5cVFCrWLp-?usp=sharing)