<div align="center">
  <img src="assets/upcLogo.png" alt="LogoUpc" style="width: 150px; height: 150px;">
</div>
 
<h3 align="center" style="font-size: 30px;">Universidad Peruana de Ciencias Aplicadas</h3>
 
<h3 align="center">Carrera de Ingeniería de Software</h3>
 
<h3 align="center"><b>1ACC0238</b></h3>
 
<h3 align="center"><b>Aplicaciones para Dispositivos Móviles</b></h3>
  
<h4 align="center">NRC</h4>
<h4 align="center"><b>13986</b></h4>
<h3 align="center"><b>Informe del Trabajo Final</b></h3>
  
<h4 align="center">Docente</h4>
<h4 align="center"><b>Kevin Edgar Salazar Ruiz</b></h4>
  
<h4 align="center">Equipo</h4>
<h4 align="center"><b>VitaHealth</b></h4>
  
<h4 align="center">Proyecto</h4>
<h4 align="center"><b>Tata</b></h4>
  
  <br>

<h3 align="center"><b>Integrantes</b></h3>
 
<div align="center">
<br>

| **Código**   | **Apellidos y Nombres**          |
|--------------|-----------------------------------|
| U20241A267   | Alfaro Mallma, Alberto Joaquin   |
| U202415820   | Cabrera Novoa, Leonardo Moises   |
| U20241a195   | Diaz Yurivilca, Sofía            |
| U20231b504   | Morales Venegas, David Joel      |
| U202324623   | Quispe Perez, Eder Edu           |
| U202323350   | Velasquez Laquihuanaco Eduardo David |

</div>
<br>
<h4 align="center"><b>Período 202610</b></h4>
<h4 align="center"><b>Abril 2026</b></h4>


# Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
|---------|-------|-------|-----------------------------|
| AV1 | 16/09/2026 | Eder Edu Quispe Pérez, Sofia Diaz Yurivilca, David Joel Morales Venegas, Leonardo Moises Cabrera Novoa, Joaquín Alberto Alfaro Mallma, Eduardo David Velasquez Laquihuanaco | Para esta primera entrega elaboramos los capítulos I y II del informe: perfiles del equipo, Lean UX Process, segmentos objetivo, competidores, entrevistas, Needfinding, Requirements specification, y el Strategic y Tactical-Level Domain-Driven Design con la arquitectura de software (C4 Model). También incluimos las secciones de Student Outcome, Project Report Collaboration Insights, Conclusiones, Bibliografía y Anexos. |
| TB1 | 09/10/2026 | Eder Edu Quispe Pérez, Sofia Diaz Yurivilca, David Joel Morales Venegas, Leonardo Moises Cabrera Novoa, Joaquín Alberto Alfaro Mallma, Eduardo David Velasquez Laquihuanaco | Para esta segunda entrega incorporamos el capítulo III (Solution UI/UX Design) y el capítulo IV con el Sprint 1: Sprint Planning, Aspect Leaders and Collaborators, Sprint Backlog, Development Evidence, Testing Suite Evidence, Execution Evidence, Services Documentation Evidence, Software Deployment Evidence y Team Collaboration Insights. Se desplegaron el Landing Page en GitHub Pages y el backend en Render con la base de datos en Neon, y se distribuyó la aplicación Android con Firebase App Distribution. También actualizamos el Student Outcome, las Conclusiones, la Bibliografía y los Anexos, y corregimos el capítulo II para alinearlo con el backend implementado. |
| AV2 | 24/11/2026 | Eder Edu Quispe Pérez, Sofia Diaz Yurivilca, David Joel Morales Venegas, Leonardo Moises Cabrera Novoa, Joaquín Alberto Alfaro Mallma, Eduardo David Velasquez Laquihuanaco | Para esta tercera entrega incorporamos al capítulo IV el Sprint 2: Sprint Planning, Aspect Leaders and Collaborators, Sprint Backlog con la trazabilidad de las historias entre Android y Flutter, Development Evidence, Testing Suite Evidence, Execution Evidence, Services Documentation Evidence, Software Deployment Evidence y Team Collaboration Insights. Implementamos la aplicación multiplataforma con Flutter sobre los mismos servicios REST, redesplegamos el backend en Render y atendimos el primer reporte del tester. También elaboramos el diseño de las Validation Interviews con sus registros y la evaluación según heurísticas, y actualizamos el Student Outcome. |
| TB2 | 01/12/2026 | Eder Edu Quispe Pérez, Sofia Diaz Yurivilca, David Joel Morales Venegas, Leonardo Moises Cabrera Novoa, Joaquín Alberto Alfaro Mallma, Eduardo David Velasquez Laquihuanaco | Actualizamos el capítulo IV con la planificación y evidencia disponible del Sprint 3. Revisamos el registro de versiones, el Student Outcome y las conclusiones del proyecto. |



<br>
<br>

# Project Report Collaboration Insights

El Project Report del equipo se encuentra alojado en el repositorio de informes
dentro de la organización de GitHub del equipo:

- **Organización de GitHub:** [https://github.com/orgs/vitaHealth-UPC](https://github.com/orgs/vitaHealth-UPC/repositories)
- **Repositorio del Project Report:** https://github.com/vitaHealth-UPC/project-report
  
El informe se elaboró de manera colaborativa utilizando Git y GitHub como
plataforma de control de versiones. Cada integrante trabajó las secciones
asignadas y registró sus aportes mediante commits al repositorio del informe,
lo cual queda evidenciado en los analíticos de colaboración de GitHub y en el
Registro de Versiones del Informe. A continuación, se describe el desarrollo
de las actividades por cada entrega.

![Foto de la colaboración](./assets/colaborationInsightSprint1.png)

---

# Contenido

## Tabla de contenidos

- [Student Outcome (ver anexo A)](#student-outcome-ver-anexo-a)
- [Objetivos SMART](#objetivos-smart)
- [Capítulo I: Presentación](#capítulo-i-presentación)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.2. Lean UX Process](#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Development and Software Solution Design](#capítulo-ii-requirements-development-and-software-solution-design)
  - [2.1. Competidores](#21-competidores)
    - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
  - [2.3. Needfinding](#23-needfinding)
    - [2.3.1. User Personas](#231-user-personas)
    - [2.3.2. User Task Matrix](#232-user-task-matrix)
    - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
    - [2.3.4. Empathy Mapping](#234-empathy-mapping)
    - [2.3.5. Big Picture EventStorming](#235-big-picture-eventstorming)
    - [2.3.6. Ubiquitous Language](#236-ubiquitous-language)
  - [2.4. Requirements specification](#24-requirements-specification)
    - [2.4.1. User Stories](#241-user-stories)
    - [2.4.2. Impact Mapping](#242-impact-mapping)
    - [2.4.3. Product Backlog](#243-product-backlog)
  - [2.5. Strategic-Level Domain-Driven Design](#25-strategic-level-domain-driven-design)
    - [2.5.1. EventStorming](#251-eventstorming)
      - [2.5.1.1. Candidate Context Discovery](#2511-candidate-context-discovery)
      - [2.5.1.2. Domain Message Flows Modeling](#2512-domain-message-flows-modeling)
      - [2.5.1.3. Bounded Context Canvases](#2513-bounded-context-canvases)
    - [2.5.2. Context Mapping](#252-context-mapping)
    - [2.5.3. Software Architecture](#253-software-architecture)
      - [2.5.3.1. Software Architecture Context Level Diagrams](#2531-software-architecture-context-level-diagrams)
      - [2.5.3.2. Software Architecture Container Level Diagrams](#2532-software-architecture-container-level-diagrams)
      - [2.5.3.3. Software Architecture Deployment Diagrams](#2533-software-architecture-deployment-diagrams)
  - [2.6. Tactical-Level Domain-Driven Design](#26-tactical-level-domain-driven-design)
    - [2.6.1. Bounded Context: Ejecución de tomas](#261-bounded-context-ejecución-de-tomas)
      - [2.6.1.1. Domain Layer](#2611-domain-layer)
      - [2.6.1.2. Interface Layer](#2612-interface-layer)
      - [2.6.1.3. Application Layer](#2613-application-layer)
      - [2.6.1.4. Infrastructure Layer](#2614-infrastructure-layer)
      - [2.6.1.5. Bounded Context Software Architecture Component Level Diagrams](#2615-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.1.6. Bounded Context Software Architecture Code Level Diagrams](#2616-bounded-context-software-architecture-code-level-diagrams)
    - [2.6.2. Bounded Context: Analítica de adherencia](#262-bounded-context-analítica-de-adherencia)
      - [2.6.2.1. Domain Layer](#2621-domain-layer)
      - [2.6.2.2. Interface Layer](#2622-interface-layer)
      - [2.6.2.3. Application Layer](#2623-application-layer)
      - [2.6.2.4. Infrastructure Layer](#2624-infrastructure-layer)
      - [2.6.2.5. Bounded Context Software Architecture Component Level Diagrams](#2625-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.2.6. Bounded Context Software Architecture Code Level Diagrams](#2626-bounded-context-software-architecture-code-level-diagrams)
    - [2.6.3. Bounded Context: Identidad y suscripción](#263-bounded-context-identidad-y-suscripción)
      - [2.6.3.1. Domain Layer](#2631-domain-layer)
      - [2.6.3.2. Interface Layer](#2632-interface-layer)
      - [2.6.3.3. Application Layer](#2633-application-layer)
      - [2.6.3.4. Infrastructure Layer](#2634-infrastructure-layer)
      - [2.6.3.5. Bounded Context Software Architecture Component Level Diagrams](#2635-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.3.6. Bounded Context Software Architecture Code Level Diagrams](#2636-bounded-context-software-architecture-code-level-diagrams)
    - [2.6.4. Bounded Context: Vínculo de cuidado](#264-bounded-context-vínculo-de-cuidado)
      - [2.6.4.1. Domain Layer](#2641-domain-layer)
      - [2.6.4.2. Interface Layer](#2642-interface-layer)
      - [2.6.4.3. Application Layer](#2643-application-layer)
      - [2.6.4.4. Infrastructure Layer](#2644-infrastructure-layer)
      - [2.6.4.5. Bounded Context Software Architecture Component Level Diagrams](#2645-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.4.6. Bounded Context Software Architecture Code Level Diagrams](#2646-bounded-context-software-architecture-code-level-diagrams)
    - [2.6.5. Bounded Context: Gestión del tratamiento](#265-bounded-context-gestión-del-tratamiento)
      - [2.6.5.1. Domain Layer](#2651-domain-layer)
      - [2.6.5.2. Interface Layer](#2652-interface-layer)
      - [2.6.5.3. Application Layer](#2653-application-layer)
      - [2.6.5.4. Infrastructure Layer](#2654-infrastructure-layer)
      - [2.6.5.5. Bounded Context Software Architecture Component Level Diagrams](#2655-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.5.6. Bounded Context Software Architecture Code Level Diagrams](#2656-bounded-context-software-architecture-code-level-diagrams)
    - [2.6.6. Bounded Context: Inventario y reposición](#266-bounded-context-inventario-y-reposición)
      - [2.6.6.1. Domain Layer](#2661-domain-layer)
      - [2.6.6.2. Interface Layer](#2662-interface-layer)
      - [2.6.6.3. Application Layer](#2663-application-layer)
      - [2.6.6.4. Infrastructure Layer](#2664-infrastructure-layer)
      - [2.6.6.5. Bounded Context Software Architecture Component Level Diagrams](#2665-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.6.6. Bounded Context Software Architecture Code Level Diagrams](#2666-bounded-context-software-architecture-code-level-diagrams)
    - [2.6.7. Bounded Context: Seguimiento familiar](#267-bounded-context-seguimiento-familiar)
      - [2.6.7.1. Domain Layer](#2671-domain-layer)
      - [2.6.7.2. Interface Layer](#2672-interface-layer)
      - [2.6.7.3. Application Layer](#2673-application-layer)
      - [2.6.7.4. Infrastructure Layer](#2674-infrastructure-layer)
      - [2.6.7.5. Bounded Context Software Architecture Component Level Diagrams](#2675-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.7.6. Bounded Context Software Architecture Code Level Diagrams](#2676-bounded-context-software-architecture-code-level-diagrams)
    - [2.6.8. Bounded Context: Accesibilidad y preferencias](#268-bounded-context-accesibilidad-y-preferencias)
      - [2.6.8.1. Domain Layer](#2681-domain-layer)
      - [2.6.8.2. Interface Layer](#2682-interface-layer)
      - [2.6.8.3. Application Layer](#2683-application-layer)
      - [2.6.8.4. Infrastructure Layer](#2684-infrastructure-layer)
      - [2.6.8.5. Bounded Context Software Architecture Component Level Diagrams](#2685-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.8.6. Bounded Context Software Architecture Code Level Diagrams](#2686-bounded-context-software-architecture-code-level-diagrams)
    - [2.6.9. Bounded Context: Omisión y escalamiento](#269-bounded-context-omisión-y-escalamiento)
      - [2.6.9.1. Domain Layer](#2691-domain-layer)
      - [2.6.9.2. Interface Layer](#2692-interface-layer)
      - [2.6.9.3. Application Layer](#2693-application-layer)
      - [2.6.9.4. Infrastructure Layer](#2694-infrastructure-layer)
      - [2.6.9.5. Bounded Context Software Architecture Component Level Diagrams](#2695-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.9.6. Bounded Context Software Architecture Code Level Diagrams](#2696-bounded-context-software-architecture-code-level-diagrams)
- [Capítulo III: Solution UI/UX Design](#capítulo-iii-solution-uiux-design)
  - [3.1. Product design](#31-product-design)
    - [3.1.1. Style Guidelines](#311-style-guidelines)
      - [3.1.1.1. General Style Guidelines](#3111-general-style-guidelines)
    - [3.1.2. Information Architecture](#312-information-architecture)
      - [3.1.2.1. Organization Systems](#3121-organization-systems)
      - [3.1.2.2. Labelling Systems](#3122-labelling-systems)
      - [3.1.2.3. SEO Tags and Meta Tags](#3123-seo-tags-and-meta-tags)
      - [3.1.2.4. Searching Systems](#3124-searching-systems)
      - [3.1.2.5. Navigation Systems](#3125-navigation-systems)
    - [3.1.3. Landing Page UI Design](#313-landing-page-ui-design)
      - [3.1.3.1. Landing Page Wireframe](#3131-landing-page-wireframe)
      - [3.1.3.2. Landing Page Mock-up](#3132-landing-page-mock-up)
    - [3.1.4. Mobile Applications UX/UI Design](#314-mobile-applications-uxui-design)
      - [3.1.4.1. Mobile Applications Wireframes](#3141-mobile-applications-wireframes)
      - [3.1.4.2. Mobile Applications Wireflow Diagrams](#3142-mobile-applications-wireflow-diagrams)
      - [3.1.4.3. Mobile Applications Mock-ups](#3143-mobile-applications-mock-ups)
      - [3.1.4.4. Mobile Applications User Flow Diagrams](#3144-mobile-applications-user-flow-diagrams)
      - [3.1.4.5. Mobile Applications Prototyping](#3145-mobile-applications-prototyping)
- [Capítulo IV: Product Implementation & Validation](#capítulo-iv-product-implementation--validation)
  - [4. Product Implementation & Validation](#4-product-implementation--validation)
  - [4.1. Software Configuration Management](#41-software-configuration-management)
    - [4.1.1. Software Development Environment Configuration](#411-software-development-environment-configuration)
    - [4.1.2. Source Code Management](#412-source-code-management)
    - [4.1.3. Source Code Style Guide & Conventions](#413-source-code-style-guide--conventions)
    - [4.1.4. Software Deployment Configuration](#414-software-deployment-configuration)
  - [4.2. Landing Page & Mobile Application Implementation](#42-landing-page--mobile-application-implementation)
    - [4.2.1. Sprint 1](#421-sprint-1)
      - [4.2.1.1. Sprint Planning 1](#4211-sprint-planning-1)
      - [4.2.1.2. Aspect Leaders and Collaborators](#4212-aspect-leaders-and-collaborators)
      - [4.2.1.3. Sprint Backlog 1](#4213-sprint-backlog-1)
      - [4.2.1.4. Development Evidence for Sprint Review](#4214-development-evidence-for-sprint-review)
      - [4.2.1.5. Testing Suite Evidence for Sprint Review](#4215-testing-suite-evidence-for-sprint-review)
      - [4.2.1.6. Execution Evidence for Sprint Review](#4216-execution-evidence-for-sprint-review)
      - [4.2.1.7. Services Documentation Evidence for Sprint Review](#4217-services-documentation-evidence-for-sprint-review)
      - [4.2.1.8. Software Deployment Evidence for Sprint Review](#4218-software-deployment-evidence-for-sprint-review)
      - [4.2.1.9. Team Collaboration Insights during Sprint](#4219-team-collaboration-insights-during-sprint)
    - [4.2.2. Sprint 2](#422-sprint-2)
      - [4.2.2.1. Sprint Planning 2](#4221-sprint-planning-2)
      - [4.2.2.2. Aspect Leaders and Collaborators](#4222-aspect-leaders-and-collaborators)
      - [4.2.2.3. Sprint Backlog 2](#4223-sprint-backlog-2)
      - [4.2.2.4. Development Evidence for Sprint Review](#4224-development-evidence-for-sprint-review)
      - [4.2.2.5. Testing Suite Evidence for Sprint Review](#4225-testing-suite-evidence-for-sprint-review)
      - [4.2.2.6. Execution Evidence for Sprint Review](#4226-execution-evidence-for-sprint-review)
      - [4.2.2.7. Services Documentation Evidence for Sprint Review](#4227-services-documentation-evidence-for-sprint-review)
      - [4.2.2.8. Software Deployment Evidence for Sprint Review](#4228-software-deployment-evidence-for-sprint-review)
      - [4.2.2.9. Team Collaboration Insights during Sprint](#4229-team-collaboration-insights-during-sprint)
    - [4.2.3. Sprint 3](#423-sprint-3)
      - [4.2.3.1. Sprint Planning 3](#4231-sprint-planning-3)
      - [4.2.3.2. Aspect Leaders and Collaborators](#4232-aspect-leaders-and-collaborators)
      - [4.2.3.3. Sprint Backlog 3](#4233-sprint-backlog-3)
      - [4.2.3.4. Development Evidence for Sprint Review](#4234-development-evidence-for-sprint-review)
      - [4.2.3.5. Testing Suite Evidence for Sprint Review](#4235-testing-suite-evidence-for-sprint-review)
      - [4.2.3.6. Execution Evidence for Sprint Review](#4236-execution-evidence-for-sprint-review)
      - [4.2.3.7. Services Documentation Evidence for Sprint Review](#4237-services-documentation-evidence-for-sprint-review)
      - [4.2.3.8. Software Deployment Evidence for Sprint Review](#4238-software-deployment-evidence-for-sprint-review)
      - [4.2.3.9. Team Collaboration Insights during Sprint](#4239-team-collaboration-insights-during-sprint)
  - [4.3. Validation Interviews](#43-validation-interviews)
    - [4.3.1. Diseño de Entrevistas](#431-diseño-de-entrevistas)
    - [4.3.2. Registro de Entrevistas](#432-registro-de-entrevistas)
    - [4.3.3. Evaluaciones según heurísticas](#433-evaluaciones-según-heurísticas)
- [Conclusiones](#conclusiones)
  - [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
    - [Conclusiones del proyecto](#conclusiones-del-proyecto)
    - [Recomendaciones](#recomendaciones)
- [Video About-the-Product](#video-about-the-product)
- [Video App Validation](#video-app-validation)
- [Video About-the-Team](#video-about-the-team)
- [Glosario](#glosario)
- [Bibliografía](#bibliografía)
  - [Dominio de negocio](#dominio-de-negocio)
  - [Métodos, técnicas y enfoques de ingeniería de software](#métodos-técnicas-y-enfoques-de-ingeniería-de-software)
  - [Lenguajes, frameworks y herramientas](#lenguajes-frameworks-y-herramientas)
- [Anexos](#anexos)
  - [Capítulo I](#capítulo-i)
  - [Capítulo II](#capítulo-ii)
  - [Capítulo III](#capítulo-iii)
  - [Capítulo IV](#capítulo-iv)
  - [Videos de Exposiciones](#videos-de-exposiciones)

# Student Outcome

Cada participante del equipo debe sustentar evidencia de cómo las actividades realizadas en el trabajo final han ayudado a desarrollar las dimensiones del student outcome. Por ello en esta sección debe haber una subsección por cada alumno donde éste describa por escrito la relación entre el outcome, sus dimensiones y el trabajo que ha realizado. Esto se complementa con lo reflejado en los testimonios expuestos que forman parte del video About The Team.

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET - EAC - Student Outcome 7**

Criterio: La capacidad de adquirir y aplicar nuevos conocimientos según sea necesario, utilizando estrategias de aprendizaje apropiadas.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 7.

| Criterio específico | Acciones realizadas | Conclusiones |
| --- | --- | --- |
| Actualiza conceptos y conocimientos necesarios para su desarrollo profesional y en especial para su proyecto en soluciones de software. | **Quispe Pérez, Eder Edu**<br>**AV1:** Investigó y aplicó por primera vez la técnica de las 5W's y 2H's para delimitar la problemática, y se capacitó de forma autónoma en la elaboración de Lean UX Canvas y Lean UX Hypothesis Statements como insumo para el Capítulo I.<br>**TB1:** Aprendió y aplicó GitFlow, Semantic Versioning y Conventional Commits en los repositorios de Tata, investigando sus especificaciones oficiales para documentar la sección 4.1.2, y lideró el aspecto de Integración y release del Sprint 1, coordinando los Pull Requests hacia develop y la publicación de la release v1.0.0 de la aplicación Android.<br>**AV2:** Aplicó prácticas de integración continua para revisar compilaciones y pruebas del Sprint 2.<br>**TB2:** Su trabajo en la documentación de gestión del código y de la arquitectura sirve de base para la trazabilidad del informe final.<br><br>**Diaz Yurivilca, Sofia**<br>**AV1:** Aprendió a utilizar UXPressia para la elaboración de User Personas, User Journey Maps y Empathy Maps, aplicando por primera vez estas técnicas de Needfinding en un proyecto real.<br>**TB1:** Investigó y aplicó los sistemas de organización, etiquetado y navegación de la Information Architecture para el Capítulo III y lideró el aspecto de Pruebas del Sprint 1, estudiando JUnit, las pruebas de integración con MockMvc y las pruebas instrumentadas de Jetpack Compose para documentar la Testing Suite Evidence, además de consolidar las Development Evidence for Sprint Review.<br>**AV2:** Aplicó Flutter y BLoC en las vistas de adherencia y revisó su navegación accesible.<br>**TB2:** Aplicó BLoC y consultas REST para presentar resúmenes e historial de adherencia.<br><br>**Morales Venegas, David Joel**<br>**AV1:** Profundizó de manera autónoma en Domain-Driven Design estratégico (EventStorming, Bounded Context Canvas) para participar en la identificación de los Bounded Contexts candidatos del dominio de Tata.<br>**TB1:** Aplicó Kotlin y Jetpack Compose para implementar flujos de acceso, registro y vinculación en Android, y reforzó Spring Boot, contratos REST y pruebas de dominio para los contextos de Adherence Analytics, Identity & Subscription e Intake Execution.<br>**AV2:** Integró recorridos Flutter con los servicios REST y ajustó tratamientos y vínculos a partir de las pruebas.<br>**TB2:** Ajustó horarios prescritos, vinculación de cuidadores e inventario a partir de observaciones de uso.<br><br>**Cabrera Novoa, Leonardo Moises**<br>**AV1:** Investigó el uso de Miro para Big Picture EventStorming y Domain Message Flows Modeling, aplicando por primera vez Domain Storytelling para representar la colaboración entre Bounded Contexts.<br>**TB1:** Aprendió y aplicó Spring Boot, Docker y Jetpack Compose para implementar el Bounded Context Inventory & Replenishment: agregados con value objects, separación de comandos y consultas, comunicación entre contextos mediante el evento de dominio IntakeConfirmed y una pantalla Android modelada por estados. Además, investigó Google Java Style Guide y Kotlin Coding Conventions para documentar las secciones 4.1.3 y 4.1.4.<br>**AV2:** Implementó persistencia local con Drift, confirmación sin conexión y recordatorios locales.<br>**TB2:** Aplicó persistencia con Drift para conservar las referencias de medicamentos y tratamientos al confirmar sin conexión.<br><br>**Alfaro Mallma, Joaquín Alberto**<br>**AV1:** Se capacitó de forma autónoma en C4 Model (Structurizr) para representar los diagramas de Contexto y Contenedores de la arquitectura de software de Tata, integrando los Bounded Contexts identificados en el diseño estratégico.<br>**TB1:** Aprendió a diseñar en Figma los wireframes y mock-ups del Landing Page para desktop y mobile, aplicando Tata Design Foundations y la arquitectura de información definida, y lideró el aspecto de Reporte del Sprint 1, consolidando la documentación, las evidencias y las referencias del informe.<br>**AV2:** Contrastó la documentación de arquitectura y la trazabilidad de historias entre Android y Flutter.<br>**TB2:** Sus fichas de entrevistas del primer segmento aportan un formato de registro para las pruebas de validación del informe final.<br><br>**Velasquez Laquihuanaco, Eduardo David**<br>**AV1:** Investigó patrones de relación de Domain-Driven Design (Customer/Supplier, Conformist, Shared Kernel, Anti-Corruption Layer) para sustentar las decisiones tomadas en el Context Mapping del proyecto.<br>**TB1:** Aprendió y aplicó Spring Boot, OpenAPI con Swagger, Docker, Render y PostgreSQL en Neon para implementar y desplegar el backend de Tata (autenticación mediante PIN, cuenta y sesión del familiar, vinculación de cuidado, medicamentos y tratamientos, y generación de agenda de tomas), documentando los endpoints y la evidencia de despliegue; además redactó las Style Guidelines, los SEO Tags y la configuración del entorno de desarrollo.<br>**AV2:** Integró los flujos de tratamientos, preferencias y seguimiento familiar en Flutter y documentó sus contratos.<br>**TB2:** Aplicó las preferencias de accesibilidad y notificación y desarrolló vistas de seguimiento familiar. | **AV1:** El equipo aplicó Lean UX, Needfinding y DDD al planteamiento del producto.<br>**TB1:** Aplicó lo aprendido al diseño accesible, la arquitectura modular y la implementación nativa.<br>**AV2:** Incorporó Flutter, BLoC y persistencia local sobre los contratos compartidos.<br>**TB2:** Aplicó estos conocimientos al seguimiento de adherencia, las preferencias y la revisión de los recorridos de tratamiento y vinculación. |
| Reconoce la necesidad del aprendizaje permanente para el desempeño profesional y el desarrollo de proyectos en soluciones de software. | **Quispe Pérez, Eder Edu**<br>**AV1:** Reconoció que la validación de los Problem Statements y Hypothesis Statements de Lean UX requerirá, en entregas posteriores, aprender técnicas de análisis cuantitativo de datos de uso que aún no domina.<br>**TB1:** Reconoció que, para sostener la integración del equipo, debe profundizar en la automatización de releases con GitHub Actions y en la revisión de código; como plan, propuso estandarizar desde el Sprint 2 los nombres de ramas y los mensajes de commit en los tres repositorios.<br>**AV2:** Identificó la necesidad de comprobar la disponibilidad del servicio y distinguirla del resultado de CI antes de una entrega.<br>**TB2:** Línea de aprendizaje: la verificación de versiones publicadas e instaladas.<br><br>**Diaz Yurivilca, Sofia**<br>**AV1:** Identificó que necesitará profundizar en frameworks de frontend (Angular o Vue) para implementar en próximas entregas las interfaces accesibles definidas en el diseño de la aplicación.<br>**TB1:** Reconoció que debe ampliar su dominio de pruebas automatizadas de interfaz y de accesibilidad para cubrir los estados de pantalla que el Sprint 1 aún no verifica; como plan, propuso incorporarlas al pipeline de CI durante el Sprint 2.<br>**AV2:** Identificó la necesidad de comprobar la navegación accesible y los estados sin datos al modificar las vistas.<br>**TB2:** Línea de aprendizaje: la evaluación de tendencias y estados vacíos en distintos periodos.<br><br>**Morales Venegas, David Joel**<br>**AV1:** Reconoció que el Spike de reconocimiento de voz (SP-01) exigirá investigar de forma autónoma alternativas de Speech-to-Text en español antes de poder implementarlo.<br>**TB1:** Consolidó el aprendizaje de arquitectura modular, separación por Bounded Context y validación visual de interfaces mediante capturas del emulador, integrando los resultados con la documentación del Sprint 1.<br>**AV2:** Identificó la necesidad de complementar las pruebas automatizadas con recorridos completos en dispositivo.<br>**TB2:** Identificó la necesidad de probar los recorridos de tratamiento y vínculo con ambos roles.<br><br>**Cabrera Novoa, Leonardo Moises**<br>**AV1:** Identificó la necesidad de aprender Kotlin Multiplatform o Flutter para poder construir la aplicación móvil multiplataforma en los siguientes sprints.<br>**TB1:** Reconoció que, para llevar Tata a producción, necesita profundizar en pruebas de interfaz instrumentadas con Jetpack Compose y en la observabilidad de servicios desplegados. Como plan, se propuso agregar en el Sprint 2 pruebas de interfaz para los estados de la pantalla de inventario y ejecutarlas en el pipeline de GitHub Actions del repositorio móvil, en línea con su objetivo SMART de publicar una aplicación móvil propia.<br>**AV2:** Identificó la necesidad de probar sincronización y recordatorios bajo las restricciones de cada dispositivo.<br>**TB2:** Línea de aprendizaje: la verificación de reintentos sin duplicar confirmaciones.<br><br>**Alfaro Mallma, Joaquín Alberto**<br>**AV1:** Reconoció que deberá profundizar en Spring Boot y en el despliegue de servicios REST en la nube para implementar el backend descrito en el diseño de arquitectura.<br>**TB1:** Reconoció que necesita profundizar en las pautas de accesibilidad WCAG 2.1 y en las heurísticas de usabilidad para validar el diseño con adultos mayores en las Validation Interviews, y en la redacción de documentación con referencias académicas en APA 7.<br>**AV2:** Identificó la necesidad de aplicar criterios heurísticos a las tareas observadas y respaldar cada hallazgo con evidencia.<br>**TB2:** Línea de aprendizaje: el análisis de observaciones de uso mediante heurísticas.<br><br>**Velasquez Laquihuanaco, Eduardo David**<br>**AV1:** Identificó que necesitará investigar mecanismos de ejecución en segundo plano en aplicaciones móviles (Spike SP-03) para que los recordatorios de Tata funcionen de forma confiable.<br>**TB1:** Reconoció que debe profundizar en la seguridad de las APIs (gestión de credenciales y consentimiento) y en la observabilidad del backend desplegado; como plan, propuso revisar en el Sprint 2 los controles de acceso de los endpoints y el registro de errores del servicio.<br>**AV2:** Identificó la necesidad de revisar juntos los cambios de contratos REST y su efecto en ambos clientes.<br>**TB2:** Línea de aprendizaje: las pruebas de preferencias de accesibilidad y notificación en dispositivo. | **AV1:** El equipo identificó temas de aprendizaje en voz, patrones y ejecución en segundo plano.<br>**TB1:** Reconoció la necesidad de profundizar en accesibilidad, pruebas y despliegue.<br>**AV2:** Identificó la importancia de comprobar los recorridos completos en dispositivo.<br>**TB2:** Identificó como áreas de aprendizaje la verificación de la distribución, el comportamiento sin conexión y la evaluación de uso. |


---

# Objetivos SMART

Cada integrante del equipo formula a continuación un plan con al menos dos objetivos SMART orientados a su desarrollo profesional una vez finalizada la carrera.

### Quispe Pérez, Eder Edu
1. Obtener, dentro de los 12 meses posteriores a la titulación, una certificación intermedia en desarrollo backend con Java/Spring Boot, dedicando 5 horas semanales de estudio, con el fin de fortalecer mi perfil para roles de Ingeniería de Software backend.
2. Participar en al menos 2 proyectos de código abierto relacionados con Python o C++ durante el primer año de ejercicio profesional, para consolidar buenas prácticas de colaboración en equipos distribuidos.

### Diaz Yurivilca, Sofia
1. Especializarme en diseño de interfaces (UX/UI Frontend), completando una certificación en Angular o React dentro de los 10 meses posteriores a la titulación, dedicando 4 horas semanales de práctica.
2. Liderar el desarrollo frontend de al menos un proyecto profesional real durante mi primer año de trabajo, aplicando principios de accesibilidad e internacionalización aprendidos en este curso.

### Morales Venegas, David Joel
1. Obtener una certificación en ciberseguridad (por ejemplo, CompTIA Security+ o equivalente) dentro de los 12 meses posteriores a la titulación, invirtiendo 6 horas semanales de preparación.
2. Aplicar en un entorno profesional, durante el primer año de egresado, prácticas de seguridad en el diseño de arquitecturas de software (Anti-Corruption Layer, autenticación segura), documentando al menos un caso de aplicación real.

### Cabrera Novoa, Leonardo Moises
1. Desarrollar y publicar, dentro de los 12 meses posteriores a la titulación, al menos una aplicación móvil propia (Android o multiplataforma) en una tienda de aplicaciones, aplicando Domain-Driven Design.
2. Completar una certificación en Kotlin Multiplatform o Flutter dentro de los 9 meses posteriores a la titulación, dedicando 5 horas semanales de estudio.

### Alfaro Mallma, Joaquín Alberto
1. Obtener una certificación profesional en arquitectura de software (por ejemplo, en AWS o Azure Architect Associate) dentro de los 12 meses posteriores a la titulación, dedicando 5 horas semanales de estudio.
2. Ejercer el rol de arquitecto de soluciones o tech lead en al menos un proyecto profesional durante los primeros 18 meses de ejercicio, aplicando C4 Model y DDD como herramientas de diseño.

### Velasquez Laquihuanaco, Eduardo David
1. Completar, dentro de los 10 meses posteriores a la titulación, una certificación en la nube (Azure Developer Associate), dedicando 4 horas semanales de estudio, para fortalecer mi perfil fullstack.
2. Participar como desarrollador fullstack en al menos 2 proyectos profesionales durante mi primer año de egresado, aplicando patrones de integración entre Bounded Contexts aprendidos en este curso.

---

# Capítulo I: Presentación

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

VitaHealth es una startup peruana de salud digital que desarrolla Tata, una aplicación móvil enfocada en el cuidado remoto de adultos mayores, especialmente en la adherencia al tratamiento médico. Nace de un problema cotidiano en Lima: muchas familias tienen padres o abuelos que viven solos o pasan largas horas sin compañía, sin una forma confiable de saber si tomaron su medicación a tiempo.

Tata conecta dos experiencias en una sola app: una interfaz simple y accesible para el adulto mayor (confirmación por voz o un solo toque) y un panel de monitoreo para el familiar, quien recibe notificaciones inmediatas si una toma no fue confirmada. Incorpora reconocimiento de voz para reducir la barrera tecnológica y un modelo de detección de patrones que anticipa horarios con mayor riesgo de olvido.

Con Tata, VitaHealth busca dar tranquilidad a la familia y autonomía al adulto mayor, alineándose con el ODS 3 (Salud y Bienestar).

### 1.1.2. Perfiles de integrantes del equipo

<table> <tr> <td width="150"><img src="assets/EDU_FOTO.jpg" width="130"/></td> <td>

Eder Edu Quispe Pérez - Código: U202324623 - Carrera: Ingeniería de Software

Me llamo Eder Edu Quispe Pérez, soy estudiante de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC), manejo lenguajes como Python y C++, y en mi tiempo libre me gusta ver películas y series

</td> </tr> <tr> <td width="150"><img src="assets/Sofia.png" width="130"/></td> <td>

Diaz Yurivilca, Sofia - Código: U20241A195 - Carrera: Ingenieria de Software

Soy estudiante de sexto ciclo en la carrera de ingenieria de software y estoy en esta  carrera porque me entusiasma la programación soy una persona dedicada y cumplo con mis deberes, mas me gusta el frontend. Y mi objetivo con mi grupo es salir adelanto y dar toda mi ayuda.
</td> </tr> <tr> <td width="150"><img src="assets/DAVID_FOTO.jpg" width="130"/></td> <td>

Morales Venegas, David Joel - Código: U20231B504 - Carrera: Ingeniería de Software

Estudiante de Ingeniería de Software con conocimientos medios en programación y desarrollo. Tengo interés en redes, ciberseguridad y desarrollo de software, y experiencia académica trabajando en proyectos en equipo.
</td> </tr> <tr> <td width="150"><img src="assets/Foto_Leonardo.png" width="130"/></td> <td>

Cabrera Novoa, Leonardo Moises - Código: U202415820 - Carrera: Ingeniería de Software

Estudiante de Sexto Ciclo de la Carrera de Ingeniería de Software. Tengo experiencia media en C++, C# y Javascript, y tengo interes en el desarrollo de aplicaciones web y moviles.

</td> </tr> <tr> <td width="150"><img src="assets/Foto_Joaquin.png" width="130"/></td> <td>

Alfaro Mallma, Alberto Joaquín - Código: U20241A67 - Carrera: Ingeniería de Software

Estudiante de la Carrera de Ingeniería de Software . Tengo experiencia en C++, C#, Java/Spring Boot, Angular, Vue.js y Node.js, con enfoque en desarrollo web fullstack.

</td> </tr> <tr> <td width="150"><img src="assets/EDUARDO_FOTO.jpeg" width="130"/></td> <td>

Eduardo Velasquez Laquihuanaco - Código: U202323350 Carrera: Ingeniería de Software

En cuanto a desarrollo frontend, mis principales conocimientos incluyen HTML, CSS, TypeScript y el framework Angular. En el lado del backend, manejo Java con Spring Boot y Node.js, además de bases de datos como MySQL, PostgreSQL y MongoDB, junto con conocimientos básicos en la nube (Azure).

Entre las habilidades que puedo aportar al equipo destacan mi responsabilidad, capacidad de trabajo en equipo y buena organización para cumplir con los plazos de entrega.

</td> </tr> </table>

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

#### Aplicación de la técnica 5W's y 2H's

**Who (¿Quién?)**
El problema afecta principalmente a dos segmentos interdependientes: los adultos mayores de 68 a 85 años que residen en Lima Metropolitana, viven solos o permanecen largas horas sin compañía, y sus familiares de 35 a 55 años, quienes trabajan y no pueden supervisar de manera presencial y constante el cumplimiento del tratamiento médico de sus padres o abuelos.

**What (¿Qué?)**
La ausencia de un mecanismo confiable que permita confirmar, en tiempo real, si el adulto mayor tomó su medicación según lo indicado, y que a su vez informe oportunamente al familiar ante una posible omisión. Los mecanismos actuales (pastilleros físicos, alarmas, llamadas telefónicas) recuerdan la hora de la toma, pero no certifican su cumplimiento ni permiten una reacción oportuna.

**Where (¿Dónde?)**
El problema se ubica en los hogares de familias limeñas donde el adulto mayor vive solo o permanece sin compañía directa durante buena parte del día, mientras el familiar responsable de su cuidado se encuentra en su centro de trabajo o en otra ubicación física distinta.

**When (¿Cuándo?)**
La problemática se manifiesta de forma recurrente y diaria, en los horarios establecidos para cada toma de medicación, y se intensifica particularmente durante las horas laborales de los familiares, periodo en el que la supervisión presencial resulta inviable.

**Why (¿Por qué?)**
Ocurre debido a una combinación de factores demográficos y sociales: el crecimiento sostenido de la población adulta mayor en el Perú, el incremento de hogares unipersonales encabezados por personas de 60 años a más, y las responsabilidades laborales de los familiares, que reducen su disponibilidad para el acompañamiento y verificación manual. A ello se suma que buena parte de este segmento presenta baja alfabetización digital, lo que limita la adopción de soluciones tecnológicas convencionales.

**How (¿Cómo?)**
Actualmente, los familiares intentan mitigar el problema mediante llamadas telefónicas de verificación, mensajes de texto o visitas esporádicas, mecanismos que resultan poco escalables, generan carga mental adicional y no garantizan una respuesta oportuna ante una toma omitida.

**How much (¿Cuánto?)**
Según proyecciones del INEI al 2024, los adultos mayores representan el 13.9% de la población total del país (4,747,803 personas). En Lima Metropolitana, el 25.3% de los hogares con jefe de 60 años a más son unipersonales (2.3 puntos porcentuales más que el año anterior), y el 91.1% de los adultos mayores cuenta con algún seguro de salud, lo que evidencia necesidades de salud activas con acompañamiento diario limitado. Asimismo, el 46.2% de los hogares de Lima Metropolitana tiene al menos un adulto mayor entre sus miembros, dimensionando la magnitud del segundo segmento afectado.

#### Descripción de la problemática

Las familias limeñas que tienen a su cargo adultos mayores en tratamiento médico enfrentan una brecha entre la necesidad de garantizar la adherencia al tratamiento y la imposibilidad de supervisarla de manera constante y presencial. Esta brecha se origina en la creciente proporción de adultos mayores que viven solos o pasan largas horas sin compañía, y en las responsabilidades laborales de sus familiares, que les impiden verificar oportunamente el cumplimiento de la medicación.

Las alternativas actuales pastilleros físicos, alarmas de celular y llamadas de verificación cumplen una función de recordatorio, pero no ofrecen confirmación confiable de la toma ni permiten una intervención oportuna ante un posible olvido. A esto se añade que las soluciones digitales convencionales suelen presentar interfaces complejas, poco accesibles para adultos mayores con baja alfabetización digital, lo que limita su adopción autónoma.

**Objetivos que delimitan el alcance de la solución propuesta:**
- Ofrecer al adulto mayor un mecanismo de confirmación de medicación simple y accesible (un solo toque o reconocimiento de voz), que minimice la carga cognitiva de uso.
- Brindar al familiar visibilidad remota y en tiempo real sobre el cumplimiento del tratamiento, mediante notificaciones ante tomas no confirmadas.
- Anticipar posibles olvidos mediante el análisis de patrones de comportamiento en las tomas registradas.

**Restricciones que delimitan el alcance del proyecto:**
- La validación inicial se circunscribe a familias de Lima Metropolitana.
- El segmento de adultos mayores considerado se limita al rango etario de 68 a 85 años.
- El segmento de familiares considerado se limita al rango etario de 35 a 55 años, con vínculo directo de cuidado sobre el adulto mayor.
- La solución no reemplaza la supervisión médica profesional; se orienta exclusivamente al soporte de adherencia y monitoreo remoto.

### 1.2.2. Lean UX Process
#### 1.2.2.1. Lean UX Problem Statements

VitaHealth se plantea como una startup peruana de salud digital enfocada en facilitar el cuidado remoto de adultos mayores y mejorar el seguimiento de la adherencia a sus tratamientos médicos. Su primera solución, Tata, busca conectar a los adultos mayores con sus familiares o cuidadores mediante una experiencia móvil sencilla, accesible y orientada al monitoreo de la medicación.

Actualmente, el seguimiento de los tratamientos médicos de adultos mayores depende frecuentemente de mecanismos como pastilleros físicos, alarmas, recordatorios de celulares o llamadas realizadas por los familiares. Estas alternativas pueden ayudar a recordar una hora determinada, pero no ofrecen necesariamente una forma confiable de conocer si el adulto mayor confirmó la toma ni permiten al familiar reaccionar oportunamente ante una posible omisión.

Esta problemática es especialmente relevante en familias limeñas donde los adultos mayores pueden vivir solos o permanecer largas horas sin compañía debido a las responsabilidades laborales de sus hijos u otros familiares. La distancia y la falta de supervisión constante generan incertidumbre sobre el cumplimiento de la medicación y obligan a los familiares a realizar verificaciones manuales mediante llamadas o mensajes.

Asimismo, las soluciones digitales convencionales pueden presentar dificultades para los adultos mayores debido a interfaces complejas, botones pequeños, exceso de información o la necesidad de escribir y realizar múltiples pasos para completar una acción. Estas barreras pueden dificultar que el adulto mayor utilice de manera autónoma una herramienta digital destinada a apoyar su tratamiento.

Lo que las soluciones actuales no abordan adecuadamente es la combinación entre accesibilidad para el adulto mayor y supervisión remota para el familiar. Existe una oportunidad de ofrecer una experiencia que permita al adulto mayor confirmar sus medicamentos de manera sencilla, mientras que el familiar obtiene visibilidad sobre el cumplimiento del tratamiento y recibe información oportuna cuando se presenta una posible omisión.

Tata abordará esta brecha mediante una aplicación móvil con una interfaz simplificada para el adulto mayor, recordatorios personalizados y mecanismos de confirmación mediante un solo toque o reconocimiento de voz. Paralelamente, el familiar contará con un panel de monitoreo, historial de adherencia y notificaciones push ante tomas que no hayan sido confirmadas dentro del periodo establecido. Además, el análisis de los registros permitirá identificar patrones de retraso u omisión y generar alertas o recordatorios reforzados en momentos de mayor riesgo.

Nuestro enfoque inicial estará dirigido a adultos mayores de 68 a 85 años que viven solos o pasan largas horas sin compañía, y a sus familiares de 35 a 55 años que trabajan y necesitan supervisar remotamente la medicación de sus familiares. La validación inicial se enfocará en familias de Lima que enfrenten esta problemática.

Sabremos que Tata está teniendo éxito cuando los adultos mayores puedan utilizar la aplicación de manera recurrente para confirmar sus medicamentos con poca o ninguna asistencia, mientras que los familiares incrementen su confianza en el seguimiento del tratamiento, reduzcan la necesidad de realizar verificaciones manuales y utilicen las alertas y reportes para actuar oportunamente ante posibles olvidos.

¿Cómo puede Tata ayudar a los adultos mayores a gestionar y confirmar su medicación de manera simple y accesible, y al mismo tiempo permitir que sus familiares supervisen remotamente el cumplimiento del tratamiento y se anticipen a posibles olvidos, sin incrementar la complejidad del cuidado diario?

#### 1.2.2.2. Lean UX Assumptions

Business Assumptions:<br>
> * Creemos que las familias limeñas con adultos mayores en tratamiento médico crónico están dispuestas a pagar por una solución digital que les brinde tranquilidad sobre la adherencia de sus familiares al tratamiento.
> * Creemos que un modelo freemium con suscripción mensual para el familiar (plan premium con reportes y alertas avanzadas) es viable en el mercado peruano de salud digital.
> * Creemos que clínicas, farmacias o aseguradoras de salud constituyen un canal de distribución B2B2C viable para escalar la adopción de Tata.

Business Outcome Assumptions:<br>
> *	Creemos que lograremos una tasa de retención mensual mayor al 60% entre los familiares suscritos al plan premium.<br>
> *	Creemos que alcanzaremos 500 familias activas usando Tata en un lapso de 6 meses desde el lanzamiento.<br>
> * Creemos que incrementaremos en un 30% la conversión de usuarios freemium a premium gracias a las funcionalidades de anticipación de olvidos.

User Assumptions:<br>
> *	Creemos que los adultos mayores (68-85 años) que viven solos o pasan largas horas sin compañía representan un segmento con necesidad real de una herramienta simple de confirmación de medicación.<br>
> * Creemos que los familiares (hijos e hijas de 35-55 años) que trabajan y no pueden estar físicamente presentes representan el segmento con mayor disposición a pagar por monitoreo remoto.<br>
> * Creemos que los adultos mayores presentan baja alfabetización digital, por lo que requieren interfaces con mínima carga cognitiva (voz o un solo toque).

User Benefits Assumptions:<br>
> * Creemos que los familiares reducirán su carga mental y el tiempo invertido en seguimiento manual gracias al panel de monitoreo.<br>
> * Creemos que los adultos mayores obtendrán mayor autonomía y sensación de independencia al no depender de llamadas constantes de verificación.<br>
> * Creemos que los familiares podrán anticiparse a posibles olvidos gracias al modelo de detección de patrones de riesgo.

Feature Assumptions:<br>
> * Creemos que un modelo de detección de patrones que anticipe horarios de mayor riesgo de olvido permitirá enviar recordatorios reforzados en esos momentos críticos.<br>
> *	Creemos que la incorporación de reportes históricos de adherencia (semanales/mensuales) en el panel del familiar incentivará la conversión al plan premium.<br>
> * Creemos que un panel de monitoreo en tiempo real para el familiar, con notificaciones push inmediatas, aumentará la confianza y el uso recurrente de la app.

#### 1.2.2.3. Lean UX Hypothesis Statements

> * Creemos que lograremos incrementar la adherencia al tratamiento médico de los usuarios adultos mayores de Tata, si los adultos mayores de 68 a 85 años con baja alfabetización digital logran confirmar sus tomas de medicación sin fricción ni ayuda de terceros, con una interfaz de confirmación por voz o un solo toque.<br>
> *	Creemos que lograremos alcanzar 500 familias activas usando Tata en 6 meses, si los adultos mayores con baja alfabetización digital logran registrar sus confirmaciones de medicación sin interactuar con pantallas complejas, con un módulo de reconocimiento de voz integrado a la app.<br>
> *	Creemos que lograremos una tasa de retención mensual mayor al 60% entre los familiares suscritos, si los familiares de 35 a 55 años que no pueden estar físicamente presentes obtienen tranquilidad emocional al recibir notificaciones inmediatas sobre la toma de medicación, con un panel de monitoreo en tiempo real con notificaciones push inmediatas.<br>

#### 1.2.2.4. Lean UX Canvas

<table>
  <tr>
    <td valign="top">
      <strong>Business problem</strong>
      <br><br>
      Las familias de Lima con adultos mayores que viven solos o pasan muchas horas sin compañía tienen dificultades para verificar si cumplen correctamente su tratamiento médico.
      <br><br>
      Las alternativas actuales, como alarmas, pastilleros o llamadas, ayudan a recordar una toma, pero no permiten confirmar su cumplimiento de forma confiable ni actuar a tiempo ante una omisión.
      <br><br>
      Además, muchas soluciones digitales presentan barreras de uso para adultos mayores con baja alfabetización digital.
    </td>
    <td rowspan="2" valign="top">
      <strong>Solution ideas</strong>
      <br><br>
      - Aplicación móvil con interfaz simplificada para adultos mayores
      <br><br>
      - Confirmación de medicamentos con un solo toque o reconocimiento de voz
      <br><br>
      - Recordatorios personalizados de medicación
      <br><br>
      - Panel de monitoreo para familiares o cuidadores
      <br><br>
      - Notificaciones push ante tomas no confirmadas
      <br><br>
      - Reportes históricos de adherencia
      <br><br>
      - Detección de patrones de riesgo de olvido
    </td>
    <td valign="top">
      <strong>Business Outcomes</strong>
      <br><br>
      - Alcanzar una retención mensual mayor al 60% en familiares suscritos al plan premium
      <br><br>
      - Alcanzar 500 familias activas en los primeros 6 meses
      <br><br>
      - Incrementar en 30% la conversión de usuarios freemium a premium
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>Users and customers</strong>
      <br><br>
      - Adultos mayores de 68 a 85 años que viven solos o pasan largas horas sin compañía
      <br><br>
      - Adultos mayores con baja alfabetización digital
      <br><br>
      - Familiares de 35 a 55 años que trabajan y no pueden supervisar presencialmente
      <br><br>
      - Cuidadores o familiares responsables del seguimiento de la medicación
    </td>
    <td valign="top">
      <strong>User benefits</strong>
      <br><br>
      - Mayor autonomía para el adulto mayor
      <br><br>
      - Menor dependencia de llamadas constantes
      <br><br>
      - Reducción de la carga mental del familiar
      <br><br>
      - Mejor visibilidad del cumplimiento del tratamiento
      <br><br>
      - Posibilidad de anticiparse a olvidos
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>Hypotheses</strong>
      <br><br>
      - Creemos que aumentaremos la adherencia al tratamiento si los adultos mayores pueden confirmar sus medicamentos mediante una interfaz simple con voz o un solo toque.
      <br><br>
      - Creemos que aumentaremos la retención de los familiares si estos pueden anticiparse a olvidos mediante detección de patrones y recordatorios reforzados.
      <br><br>
      - Creemos que incrementaremos la conversión a premium si los familiares reciben reportes históricos de adherencia.
      <br><br>
      - Creemos que lograremos una retención mensual superior al 60% si los familiares reducen la incertidumbre mediante monitoreo en tiempo real y notificaciones push.
    </td>
    <td valign="top">
      <strong>What’s the most important thing we need to learn first?</strong>
      <br><br>
      Si los adultos mayores con baja alfabetización digital pueden usar de manera autónoma el flujo de confirmación de medicamentos mediante un solo toque o reconocimiento de voz.
    </td>
    <td valign="top">
      <strong>What’s the least amount of work we need to do to learn the next most important thing?</strong>
      <br><br>
      Crear un prototipo interactivo del flujo de recordatorio y confirmación de medicamentos y probarlo con adultos mayores del segmento objetivo para observar si comprenden la tarea y la completan sin ayuda.
    </td>
  </tr>
</table>

## 1.3. Segmentos objetivo

- **Segmento 1:** Adultos mayores
  
  A nivel nacional, este grupo representa el 13.9% de la población total del país, totalizando 4 millones 747,803 personaes según proyecciones del INEI al 2024. En Lima Metropolitana, uno de cada cuatro adultos mayores vivía solo en 2024, especificamente el 25.3% de los hogares con jefe de 60 años a más son unipersonales, cifra que aumentó 2,3 puntos pocentuales respecto al año anterior. Además, el 91.1% cuenta con algún seguro de salud, lo que evidencia una población con necesidades de salud activas pero con acompañamiento limitado en el dia a dia.

- **Segmento 2:** Familiares o cuidadores de adultos mayores

  El 46.2% de los hogares en Lima Metropolitana tiene al menos un adulto mayor entre sus miembros, lo que representa un número considerable de familias que enfrentan el reto de balancear su vida laboral con el cuidado o supervisión remota de un adulto mayor, especialmente cuando este vive solo o pasa el día sin compañía directa.

<br>
<br>

# Capítulo II: Requirements Development and Software Solution Design
## 2.1. Competidores

Para el análisis competitivo de Tata se identificaron tres soluciones digitales relacionadas con el cuidado remoto y la adherencia al tratamiento médico de personas mayores. Se consideraron competidores directos cuyo nucleo del producto sea el recordatorio de medicación con alertas al cuidador, así como un competidor indirecto orientado a la coordinación familiar del cuidado en general.

**Competidor 1: Medisafe** <br>
Aplicación de recordatorio de medicamentos con más de 10 millones de usuarios a nivel global. Permite programar dosis, registrar la toma y, mediante su función "Medfriend", notificar a un familiar cuando una dosis fue omitida. Cuenta con un plan gratuito limitado y un plan premium mensual/anual con reportes de adherencia ilimitados.

**Competidor 2: MyTherapy** <br>
Aplicación gratuita desarrollada por la empresa alemana smartpatient GmbH, orientada a recordatorios de medicación y diario de salud (síntomas, mediciones). No requiere suscripción de pago y opera bajo estándares de privacidad GDPR, pero su función de monitoreo remoto para un familiar es limitada frente a soluciones especializadas en cuidado a distancia.

**Competidor 3: Caring Village** <br>
Plataforma de coordinación de cuidado familiar que integra listas de tareas, calendario compartido, almacenamiento de documentos y recordatorios de medicación básicos dentro de un "círculo de cuidado" con múltiples cuidadores. Su enfoque es más amplio que la sola adherencia a medicamentos, por lo que no está optimizada para la simplicidad de uso que requiere un adulto mayor con baja alfabetización digital.

### 2.1.1. Análisis competitivo

<table>
  <tr>
    <th colspan="2" style="background-color: #f6f8fa; text-align: left;">¿Por qué llevar a cabo este análisis?</th>
    <td colspan="4">Se busca contrastar la propuesta de valor de Tata frente a soluciones existentes de recordatorio de medicación y coordinación de cuidado, identificando vacíos que Tata puede cubrir, particularmente en la combinación de accesibilidad para el adulto mayor y anticipación de olvidos mediante detección de patrones.</td>
  </tr>

  <tr align="center">
    <th width="12%">Perfil / Criterio</th>
    <th width="18%">Subcriterio</th>
    <th width="17.5%">
      <img src="./assets/Tata.png" alt="Tata Logo" width="50"><br>
      <b>Tata (VitaHealth)</b>
    </th>
    <th width="17.5%">
      <img src="./assets/Medisafe.png" alt="Medisafe Logo" width="50"><br>
      <b>Medisafe</b>
    </th>
    <th width="17.5%">
      <img src="./assets/MyTheraphy.jpg" alt="MyTherapy Logo" width="50"><br>
      <b>MyTherapy</b>
    </th>
    <th width="17.5%">
      <img src="./assets/CaringVillage.png" alt="Caring Village Logo" width="50"><br>
      <b>Caring Village</b>
    </th>
  </tr>

  <tr>
    <td colspan="2"><b>Overview  Perfil</b></td>
    <td>Aplicación móvil enfocada en la adherencia a medicamentos para adultos mayores con baja alfabetización digital, mediante confirmación por voz o un solo toque, y un panel de monitoreo en tiempo real para la familia.</td>
    <td>Aplicación de recordatorio de medicación con función de alerta al cuidador (Medfriend) ante dosis omitidas.</td>
    <td>Aplicación gratuita de recordatorio de medicación y diario de salud, sin foco específico en cuidadores remotos.</td>
    <td>Plataforma de coordinación del cuidado familiar con múltiples cuidadores, calendario y tareas compartidas.</td>
  </tr>

  <tr>
    <td colspan="2"><b>Ventaja competitiva / ¿Qué valor ofrece a los clientes?</b></td>
    <td>Interfaz ultra simplificada (voz/un toque) diseñada para adultos mayores + anticipación de olvidos mediante detección de patrones.</td>
    <td>Amplia base de usuarios y robusta base de datos sobre interacciones entre medicamentos.</td>
    <td>Gratuita sin límites, enfoque integral en salud (no solo enfocado en medicación).</td>
    <td>Coordinación entre varios cuidadores familiares, no solo un contacto de alerta.</td>
  </tr>

  <tr>
    <td rowspan="2" align="center" style="vertical-align: middle;"><b>Perfil de Marketing</b></td>
    <td><b>Mercado objetivo</b></td>
    <td>Familias limeñas con adultos mayores de 68-85 años que viven solos o con poca compañía.</td>
    <td>Usuarios individuales a nivel global con tratamientos crónicos, con opción de compartir información con un familiar.</td>
    <td>Personas que gestionan su propia medicación y buscan una alternativa gratuita.</td>
    <td>Familias con múltiples cuidadores que coordinan el cuidado integral de un adulto mayor.</td>
  </tr>
  <tr>
    <td><b>Estrategias de marketing</b></td>
    <td>Cercanía local, alianzas estratégicas con clínicas, farmacias y aseguradoras (canal B2B2C).</td>
    <td>Marketing digital masivo y posicionamiento orgánico/pagado en app stores globales.</td>
    <td>Posicionamiento por gratuidad y cumplimiento estricto de privacidad (GDPR).</td>
    <td>Posicionamiento en comunidades de cuidadores familiares (blogs, guías de soporte).</td>
  </tr>

  <tr>
    <td rowspan="3" align="center" style="vertical-align: middle;"><b>Perfil de Producto</b></td>
    <td><b>Productos & Servicios</b></td>
    <td>Aplicación móvil (adulto mayor + familiar) + reconocimiento de voz + detección de patrones de olvido.</td>
    <td>Aplicación móvil de recordatorios + seguimiento de interacciones + reportes de adherencia.</td>
    <td>Aplicación móvil de recordatorios + diario de salud + sincronización con Apple Health / Google Fit.</td>
    <td>Aplicación móvil de coordinación de cuidado + recordatorios básicos + almacenamiento de documentos.</td>
  </tr>
  <tr>
    <td><b>Precios & Costos</b></td>
    <td>Modelo freemium con suscripción mensual para el familiar (plan premium).</td>
    <td>Gratuito (limitado a 2 medicamentos) / Premium a USD 4.99 mensual o USD 39.99 anual.</td>
    <td>Gratis, sin muro de pago.</td>
    <td>Gratis.</td>
  </tr>
  <tr>
    <td><b>Canales de distribución (Web y/o Móvil)</b></td>
    <td>Aplicación móvil nativa (Android/iOS) + Sitio web (Landing Page).</td>
    <td>Aplicación móvil (iOS/Android).</td>
    <td>Aplicación móvil (iOS/Android).</td>
    <td>Aplicación móvil (iOS/Android) + versión web.</td>
  </tr>
  
  <tr>
    <td rowspan="4" align="center" style="vertical-align: middle;"><b>Análisis SWOT</b></td>
    <td><b>Fortalezas</b></td>
    <td>Interfaz diseñada específicamente para baja alfabetización digital (voz/un toque); detección de patrones de olvido como diferenciador único.</td>
    <td>Base de usuarios masiva (+10M) y robustez en el seguimiento de interacciones medicamentosas.</td>
    <td>Gratuidad total sin muro de pago; buen posicionamiento en privacidad de datos (cumplimiento GDPR).</td>
    <td>Coordinación entre múltiples cuidadores familiares, no solo un contacto único de alerta.</td>
  </tr>
  <tr>
    <td><b>Debilidades</b></td>
    <td>Startup nueva sin base de usuarios ni reconocimiento de marca; recursos limitados frente a aplicaciones consolidadas.</td>
    <td>Interfaz no optimizada para adultos mayores con baja alfabetización digital; versión gratuita limitada a 2 medicamentos.</td>
    <td>Monitoreo remoto para el familiar limitado; sin función de anticipación de olvidos.</td>
    <td>Enfoque generalista que diluye la especialización en medicación; no diseñada para uso autónomo del adulto mayor.</td>
  </tr>
  <tr>
    <td><b>Oportunidades</b></td>
    <td>Mercado peruano de salud digital para adultos mayores poco atendido; alianzas B2B2C con clínicas y aseguradoras.</td>
    <td>Expansión a mercados latinoamericanos no explotados.</td>
    <td>Ampliar funciones dirigidas al cuidador a futuro.</td>
    <td>Integrar funciones más específicas de salud y seguimiento clínico.</td>
  </tr>
  <tr>
    <td><b>Amenazas</b></td>
    <td>Aplicaciones globales gratuitas que reducen la disposición a pagar; posible entrada de competidores locales con mayor respaldo.</td>
    <td>Soluciones locales más simples y económicas orientadas específicamente al segmento de adultos mayores.</td>
    <td>Al ser gratuita, presiona a Tata a justificar claramente el valor monetario de su modelo freemium.</td>
    <td>Aplicaciones especializadas como Tata, con foco exclusivo en medicación, pueden captar al segmento que busca esa profundidad.</td>
  </tr>
</table>

### 2.1.2. Estrategias y tácticas frente a competidores

Para posicionar a **Tata** de manera sólida frente a las alternativas del mercado, se establecen estrategias específicas según el perfil de cada competidor, complementadas con una táctica transversal de adquisición local:

* **Frente a Medisafe (Diferenciación por accesibilidad extrema):** Mientras Medisafe se enfoca en el seguimiento clínico avanzado y un alto volumen de usuarios, Tata centrará su propuesta en eliminar barreras de uso. Se aplicará un testeo continuo de la interfaz de confirmación por voz y un solo toque con adultos mayores reales del segmento objetivo, evitando la sobrecarga de funciones que dificulta la adopción autónoma en plataformas complejas.

* **Frente a MyTherapy (Posicionamiento por valor agregado vs. gratuidad):** Ante la ventaja de gratuidad total de MyTherapy, Tata no competirá por precio, sino por el valor diferencial de la detección de patrones de olvido y el panel de monitoreo familiar en tiempo real. Esta propuesta se comunicará claramente en la Landing Page y la app para justificar el modelo *freemium*.

* **Frente a Caring Village (Especialización exclusiva):** Dado que Caring Village se orienta a la coordinación general del cuidado (calendario, tareas y documentos), Tata mantendrá su foco exclusivo en la adherencia a medicamentos. Esta táctica evita la dispersión funcional y atiende de forma directa el problema central identificado en la investigación.

* **Táctica transversal de adquisición (Canal B2B2C local):** Se establecerán alianzas estratégicas con clínicas geriátricas y farmacias en Lima Metropolitana para acelerar la captura de usuarios a través de un canal local que ninguno de los tres competidores internacionales aprovecha actualmente.

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

Para cada segmento objetivo se diseñó una guía de entrevista semiestructurada. Esta se compone de preguntas principales que abordan directamente los objetivos de la investigación y preguntas complementarias que permiten profundizar según las respuestas del entrevistado.

El diseño busca recolectar información de ambos segmentos sobre:
* **Datos demográficos y contexto:** Género, edad, distrito de residencia, estado civil, composición familiar y ocupación.
* **Perfil cualitativo:** Personalidad, habilidades, afinidad por marcas, influencias y dispositivos preferidos.
* **Comportamiento digital:** Canales digitales de interacción y uso de asistentes o comandos de voz.
* **Dominio del problema:** Objetivos, frustraciones y antecedentes o biografía relevante vinculada a la adherencia a la medicación y el cuidado remoto.

---

#### Guía de entrevista - Segmento Adulto Mayor

**Preguntas demográficas y de contexto** <br>
**1.** ¿Podría contarme un poco sobre usted: su edad, distrito donde vive y con quién vive actualmente? <br>
**2.** ¿A qué se dedicaba antes de jubilarse, y cómo describiría un día típico suyo actualmente? <br>

**Preguntas sobre el problema (medicación)** <br>
**3.** ¿Qué medicamentos toma actualmente y con qué frecuencia? <br>
**4.** ¿Cómo recuerda usted la hora en que debe tomar cada medicamento? <br>
**5.** ¿Le ha pasado alguna vez olvidarse de tomar un medicamento? ¿Qué ocurrió después? <br>
**6.** ¿Alguien de su familia le pregunta o verifica si tomó sus medicamentos? ¿Cómo lo hace (llamada, visita, mensaje)? <br>

**Preguntas sobre tecnología** <br>
**7.** ¿Qué tipo de celular usa (básico o smartphone) y qué aplicaciones usa con más frecuencia? <br>
**8.** ¿Ha usado alguna vez comandos de voz en su celular (como asistentes de voz)? ¿Cómo fue esa experiencia? <br>
**9.** ¿Qué le resulta difícil o incómodo al usar aplicaciones nuevas en su celular? <br>

**Preguntas sobre frustraciones y objetivos** <br>
**10.** ¿Qué es lo que más le preocupa en relación con su salud y su tratamiento médico? <br>
**11.** ¿Qué le gustaría que fuera más fácil en su día a día respecto al cuidado de su salud? <br>

---

#### Guía de entrevista - Segmento Familiar

**Preguntas demográficas y de contexto** <br>
**1.** ¿Podría contarme sobre usted: edad, distrito donde vive, ocupación y composición de su familia? <br>
**2.** ¿Con qué frecuencia ve o se comunica con su familiar adulto mayor? <br>

**Preguntas sobre el problema (supervisión remota)** <br>
**3.** ¿Cómo se entera usted si su familiar tomó su medicación en el horario indicado? <br>
**4.** ¿Qué hace cuando no está seguro de si la tomó (llama, envía mensaje, pide a alguien que lo visite)? <br>
**5.** ¿Cuánto tiempo diría que le toma, en promedio, hacer este tipo de seguimiento a la semana? <br>
**6.** Cuénteme sobre alguna vez en la que se enteró tarde de que su familiar no tomó su medicamento. ¿Qué pasó? <br>

**Preguntas sobre tecnología** <br>
**7.** ¿Qué aplicaciones usa habitualmente en su celular (redes sociales, mensajería, salud)? <br>
**8.** ¿Ha usado alguna aplicación para el cuidado de un familiar? ¿Cuál y qué le pareció? <br>
**9.** ¿Qué tan cómodo se siente configurando alertas o notificaciones en aplicaciones móviles? <br>

**Preguntas sobre frustraciones y objetivos** <br>
**10.** ¿Qué es lo que más le genera ansiedad o preocupación respecto al cuidado de su familiar a distancia? <br>
**11.** Si pudiera tener una herramienta ideal para este problema, ¿qué es lo primero que le gustaría que le mostrara o le avisara? <br>

### 2.2.2. Registro de entrevistas

Las entrevistas se realizaron con representantes de los dos segmentos objetivo de Tata. El propósito fue conocer cómo gestionan actualmente la medicación, qué dificultades aparecen durante este proceso y cómo intervienen los familiares cuando el seguimiento se realiza a distancia.

Para cada participante se registraron sus datos principales, una captura de la sesión, la duración de la entrevista y el enlace de acceso. Además, se elaboró un resumen descriptivo con los aspectos más relevantes obtenidos durante la conversación.

## Segmento 1: Adultos mayores

Este segmento está conformado por adultos mayores que siguen uno o más tratamientos y gestionan directamente sus medicamentos. Las entrevistas buscan conocer sus rutinas actuales, las dificultades que experimentan para recordar o confirmar una toma y su relación con el uso de dispositivos móviles.

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 1</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <img src="assets/segmento-1-entrevista-1-manuel-torres.png" alt="Entrevista del segmento 1, participante 1" width="900">
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de la entrevista</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Manuel Alberto Torres Huamaní</td>
      <td><strong>Tratamiento o medicación</strong></td>
      <td>Losartán (mañana) y amlodipino (tarde) para hipertensión; celecoxib 200mg ante dolor de columna; atorvastatina para colesterol</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>64 años</td>
      <td><strong>Gestión actual de las tomas</strong></td>
      <td>Sigue una rutina informal (mañana/tarde) sin recordatorio fijo; frecuentemente no recuerda si ya tomó la dosis</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>San Martín de Porres</td>
      <td><strong>Apoyo familiar</strong></td>
      <td>Su único hijo (vive en Los Olivos) lo llama o envía mensajes de forma esporádica para recordarle, sin frecuencia fija</td>
    </tr>
    <tr>
      <td><strong>Ocupación o situación actual</strong></td>
      <td>Jubilado (ex mecánico y conductor); vive solo, es viudo</td>
      <td><strong>Contexto digital</strong></td>
      <td>Smartphone gama media (Honor); usa WhatsApp y Facebook; usa apps de pago de recibos (agua/luz/teléfono) pero evita apps nuevas o complejas; no usa comandos de voz pero los conoce y les tiene buena disposición</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Duración:</strong> Aproximadamente 12 minutos</td>
      <td colspan="2">
        <strong>URL de grabación:</strong>
        <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQCWQkzyIJcIRY1bHwUpqqfJAUrFoa-oQ_5i2FY5wuGr_VQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Aa1By5">https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQCWQkzyIJcIRY1bHwUpqqfJAUrFoa-oQ_5i2FY5wuGr_VQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Aa1By5</a>
      </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de la entrevista</strong>
        <p>Manuel Alberto Torres Huamaní es un adulto mayor de 64 años, viudo, residente en San Martín de Porres. Vive solo, ya que su único hijo reside en el distrito de Los Olivos y lo visita principalmente los fines de semana, según su disponibilidad laboral. Trabajó la mayor parte de su vida como mecánico y conductor; actualmente no realiza actividad laboral por limitaciones físicas asociadas a la edad, y su rutina diaria se centra en caminatas cortas y permanecer en casa.</p>
        <p>Es hipertenso y toma losartán en la mañana y amlodipino en la tarde; adicionalmente maneja dolor de columna con celecoxib 200mg ante episodios de dolor, y atorvastatina para el control del colesterol. No cuenta con un método fijo de recordatorio: sigue una rutina informal asociada a los momentos del día, pero reconoce olvidarse con frecuencia de si ya tomó una dosis, dándose cuenta generalmente solo cuando aparecen síntomas físicos (dolor de cabeza asociado al antihipertensivo, mareos asociados a la atorvastatina).</p>
        <p>El apoyo familiar existente es esporádico: su hijo lo llama o le escribe ocasionalmente para recordarle tomar su medicación, pero sin una frecuencia constante debido a sus propias responsabilidades laborales y familiares. Manuel expresa que, al vivir solo, no existe alguien presente que note si algo sale mal.</p>
        <p>En cuanto a tecnología, usa un smartphone gama media (Honor) y limita su uso principalmente a WhatsApp y Facebook para comunicarse con familiares y conocidos. Utiliza aplicaciones de pago de servicios (agua, luz, teléfono) por necesidad, pero evita explorar aplicaciones nuevas que perciba como complejas. No ha usado comandos de voz personalmente, pero los conoce por observar a personas más jóvenes de su entorno, y expresa una actitud favorable hacia esta forma de interacción, ya que la percibe como más práctica que escribir.</p>
        <p>Su principal preocupación de salud es sufrir un evento grave (menciona explícitamente el riesgo de un infarto) por no medicarse correctamente mientras vive solo, sin nadie que lo note a tiempo. Señala además la preocupación de convertirse en una carga para su familia. Como necesidad ideal, describe un mecanismo de aviso simple lo compara con un timbre que no dependa de la disponibilidad de un familiar para recordarle su medicación.</p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 2</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <img src="assets/entrevistarosario.jpeg" alt="Entrevista del segmento 1, participante 2" width="900">
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de la entrevista</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Rosario Santolalla</td>
      <td><strong>Tratamiento o medicación</strong></td>
      <td>Medicamentos para las crisis de migraña y un medicamento nocturno para poder descansar y dormir.</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>72 años</td>
      <td><strong>Gestión actual de las tomas</strong></td>
      <td>Tiene en cuenta las pastillas que debe tomar cuando presenta una crisis. En ocasiones ha olvidado el medicamento nocturno.</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>Callao</td>
      <td><strong>Apoyo familiar</strong></td>
      <td>Sus hijas conocen sus medicamentos y están pendientes de lo que debe tomar. Se comunican mediante llamadas o de manera presencial</td>
    </tr>
    <tr>
      <td><strong>Ocupación o situación actual</strong></td>
      <td>Jubilada; actualmente se dedica a las labores del hogar</td>
      <td><strong>Contexto digital</strong></td>
      <td>Utiliza principalmente WhatsApp. No tiene experiencia con comandos de voz y algunas aplicaciones nuevas le resultan difíciles cuando no conoce bien cómo funcionan.</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Duración:</strong> 06:35 </td>
      <td colspan="2">
        <strong>URL de grabación:</strong>
        <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a195_upc_edu_pe/IQBdCy6U5C1ZSpFyAyOY_7FkAXMOTn4f9aqEPRm3X95WfmI?e=WsgaQA">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a195_upc_edu_pe/IQBdCy6U5C1ZSpFyAyOY_7FkAXMOTn4f9aqEPRm3X95WfmI?e=WsgaQA</a>
      </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de la entrevista</strong>
        <p>Rosario Santolalla Solano (72 años, jubilada, distrito del Callao) vive actualmente con sus hijas. Antes de jubilarse trabajaba como facturadora y actualmente se dedica principalmente a las labores del hogar. Su día a día consiste en realizar sus actividades como ama de casa. En cuanto a su tratamiento, utiliza medicamentos principalmente para controlar sus crisis de migraña y también cuenta con un medicamento que toma por las noches para poder descansar y dormir.
Para recordar sus medicamentos, tiene en cuenta las pastillas que necesita cuando presenta una crisis de migraña. Mencionó que en algunas ocasiones ha olvidado tomar su medicamento nocturno, lo que ocasiona que pase la noche sin poder dormir. Sus hijas conocen los medicamentos que consume y se mantienen al tanto de lo que debe tomar, realizando el seguimiento mediante llamadas o estando pendientes de ella debido a sus necesidades de salud.
En cuanto a su contexto digital, utiliza principalmente WhatsApp. No ha utilizado comandos de voz en su celular y manifestó que algunas aplicaciones nuevas pueden resultarle difíciles cuando no está suficientemente informada sobre cómo funcionan, llegando incluso a cerrarlas o anularlas. Sin embargo, mostró interés en contar con herramientas nuevas que pueda tener a la mano para verificar información y conocer mejor qué debe hacer. Su principal preocupación está relacionada con las crisis de migraña y la necesidad de tener su medicación disponible cuando estas aparecen. Como funcionalidad ideal, le gustaría contar con un programa que le proporcione herramientas e información sobre sus crisis de migraña, de manera que pueda conocer más sobre su condición y tener esta información fácilmente disponible.
</p>
      </td>
    </tr>
  </tbody>
</table>

## Segmento 2: Familiares o cuidadores

Este segmento está conformado por familiares o cuidadores que realizan algún tipo de seguimiento a un adulto mayor, especialmente cuando no pueden acompañarlo presencialmente durante todo el día. Las entrevistas buscan comprender cómo obtienen información sobre la medicación, qué dificultades encuentran y qué situaciones generan mayor preocupación durante el cuidado a distancia.

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 1</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <img src="assets/segmento-2-valeri-rojas.png" alt="Entrevista del segmento 2, participante 1" width="900">
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de seguimiento</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Valeri Rojas</td>
      <td><strong>Adulto mayor acompañado</strong></td>
      <td>Abuela (enfermedad: diabetes)</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>22 años</td>
      <td><strong>Frecuencia de contacto</strong></td>
      <td>Diaria (vive en el mismo hogar que su abuela)</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>Los Olivos</td>
      <td><strong>Seguimiento actual</strong></td>
      <td>Le pregunta directamente si ya tomó sus medicamentos; si no está en casa, la llama para verificar. Dedica en promedio 10 minutos a la semana a este seguimiento.</td>
    </tr>
    <tr>
      <td><strong>Ocupación</strong></td>
      <td>Estudiante universitaria</td>
      <td><strong>Contexto digital</strong></td>
      <td>Usa habitualmente WhatsApp, Instagram y TikTok. Nunca ha usado una app específica para el cuidado de un familiar; se siente cómoda configurando alertas y notificaciones en apps móviles. Su abuela no usa WhatsApp, solo llamadas.</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Duración:</strong>4:50</td>
      <td colspan="2">
        <strong>URL de grabación:</strong>
        <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202324623_upc_edu_pe/IQAGYnZf_FOeSpr13EuOgvBGAWiWci6cX4I-SBPDGk_tv34?e=S8sHJi&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D">https://upcedupe-my.sharepoint.com/:v:/g/personal/u202324623_upc_edu_pe/IQAGYnZf_FOeSpr13EuOgvBGAWiWci6cX4I-SBPDGk_tv34?e=S8sHJi&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D</a>
      </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de la entrevista</strong>
        <p>
          Valeri (22 años, estudiante universitaria, distrito de Los Olivos) vive con sus padres y su abuela, quien tiene diabetes y requiere seguimiento constante de su medicación. Al vivir juntas, la ve y conversa con ella todos los días, y su método actual de seguimiento es preguntarle directamente si ya tomó sus medicamentos o, si no está en casa, llamarla para confirmarlo. Este seguimiento le toma en promedio unos 10 minutos a la semana. Relató un episodio en el que la familia asumió que su abuelita ya había tomado el medicamento y luego se dieron cuenta de que no fue así, lo que generó preocupación y llevó a reforzar las indicaciones del doctor. Su principal fuente de ansiedad es no enterarse a tiempo cuando está fuera de casa y su abuelita olvida tomar la medicación, dado que está relacionada a su condición de diabetes. En cuanto a contexto digital, usa a diario WhatsApp, Instagram y TikTok, nunca ha probado una aplicación de cuidado familiar, y se siente cómoda configurando alertas o notificaciones. Como funcionalidad ideal, mencionó que le gustaría recibir un aviso cuando su abuelita ya tomó sus medicamentos y una alerta si se olvida o se retrasa, señalando que esto sería especialmente útil porque su abuelita no usa WhatsApp, solo llamadas.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 2: Sebastián Vásquez</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <img src="assets/segmento-2-entrevista-2-sebastian-vasquez.png" alt="Entrevista a Sebastián Vásquez" width="900">
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de seguimiento</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Sebastián Vásquez</td>
      <td><strong>Adulto mayor acompañado</strong></td>
      <td>Su abuelo</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>26 años</td>
      <td><strong>Frecuencia de contacto</strong></td>
      <td>Una visita semanal y alrededor de dos llamadas o videollamadas por semana</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>Magdalena, Lima</td>
      <td><strong>Seguimiento actual</strong></td>
      <td>Pregunta directamente a su abuelo y normalmente confía en su respuesta</td>
    </tr>
    <tr>
      <td><strong>Ocupación</strong></td>
      <td>Estudiante y supervisor de un pequeño proyecto de software</td>
      <td><strong>Contexto digital</strong></td>
      <td>Utiliza smartphone, WhatsApp, Telegram, banca móvil, Yape, TikTok y llamadas telefónicas</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Duración:</strong> 14:29</td>
      <td colspan="2">
        <strong>URL de grabación:</strong>
        <a href="https://drive.google.com/file/d/1vmsmti_gVNPKoTYMcTZnCLLsb_3lQmc5/view?usp=drive_link">https://drive.google.com/file/d/1vmsmti_gVNPKoTYMcTZnCLLsb_3lQmc5/view?usp=drive_link</a>
      </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de la entrevista</strong>
        <p>Sebastián tiene 26 años, vive en Magdalena y combina sus estudios con un trabajo que realiza desde casa. Vive solo y se encarga de acompañar a su abuelo debido a que ambos son actualmente los integrantes de su familia que se encuentran en Lima. Su abuelo sufrió una caída aproximadamente dos años atrás y quedó con molestias permanentes en la espalda, por lo que realiza ejercicios de rehabilitación y utiliza medicamentos para el dolor y vitaminas.</p>
        <p>Intenta visitarlo al menos una vez por semana y también mantiene contacto mediante llamadas o videollamadas, aunque señala que su abuelo presenta poca familiaridad con la tecnología. En relación con los medicamentos, Sebastián no dispone de un mecanismo de seguimiento constante. Normalmente pregunta si realizó la toma y debe confiar en la respuesta que recibe, incluso cuando percibe cierta duda.</p>
        <p>Durante la entrevista recordó una situación en la que su abuelo afirmó inicialmente haber tomado sus medicamentos, pero después de varias preguntas reconoció que no lo había hecho. Aunque no ocurrió una consecuencia inmediata, la situación generó preocupación dentro de la familia. Sebastián considera conveniente recibir información que reduzca esta incertidumbre y evite depender de consultas constantes para conocer si una toma fue realizada.</p>
        <p>Su preocupación por el cuidado a distancia también incluye la posibilidad de que su abuelo vuelva a sufrir un accidente cuando se encuentra solo. Al referirse a una herramienta ideal, mencionó que le resultaría útil conocer algunas actividades básicas del adulto mayor y disponer de un mecanismo sencillo de solicitud de ayuda ante una emergencia.</p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 3</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <img src="assets/Entrevista-02.png" alt="Entrevista del segmento 2, participante 2" width="900">
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de seguimiento</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Marvi Alarcón</td>
      <td><strong>Adulto mayor acompañado</strong></td>
      <td>Su abuela</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>20 años</td>
      <td><strong>Frecuencia de contacto</strong></td>
      <td>Aproximadamente 2 o 3 veces por mes en persona; cuando no puede visitarla se comunica por llamada o mensaje.</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>Comas</td>
      <td><strong>Seguimiento actual</strong></td>
      <td>Le pregunta directamente por llamada o mensaje y trata de recordarle los horarios de medicación. Si no contesta o quedan dudas, contacta a otro familiar cercano para verificar. Dedica en promedio entre 1 y 2 horas a la semana a este seguimiento.</td>
    </tr>
    <tr>
      <td><strong>Ocupación</strong></td>
      <td>Estudiante de Psicología</td>
      <td><strong>Contexto digital</strong></td>
      <td>Usa habitualmente WhatsApp y llamadas para comunicarse con su familia, además de Instagram y YouTube. Nunca ha usado una app específica para el cuidado de un familiar; se siente cómoda configurando alarmas, recordatorios y notificaciones.</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Duración:</strong> 05:00</td>
      <td colspan="2">
        <strong>URL de grabación:</strong>
        <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202324623_upc_edu_pe/IQDpr5ILeBtnSK32ysEfc-RAASL3mfonRwH_TXRCBz-wZF8?e=IYbQDm&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D">https://upcedupe-my.sharepoint.com/:v:/g/personal/u202324623_upc_edu_pe/IQDpr5ILeBtnSK32ysEfc-RAASL3mfonRwH_TXRCBz-wZF8?e=IYbQDm&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D</a>
      </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de la entrevista</strong>
        <p>
          Marvi (20 años, estudiante de Psicología, distrito de Comas) vive con sus padres y su hermano, mientras que su abuela vive en otro lugar. La visita aproximadamente 2 o 3 veces al mes y, cuando no puede hacerlo en persona, se comunica por llamada o mensaje. Su método actual de seguimiento es preguntarle directamente si tomó su medicación y recordarle los horarios; cuando no está segura o su abuela no contesta, contacta a otro familiar cercano para que verifique. Este seguimiento le toma entre 1 y 2 horas a la semana, dependiendo de cuántos medicamentos debe tomar su abuela. Relató un episodio en el que su abuela olvidó una dosis por estar realizando otras actividades, y ella se enteró varias horas después, lo que le generó preocupación al no saber cuánto tiempo había pasado, y tuvo que comunicarse con otro familiar para decidir qué hacer. En cuanto a contexto digital, usa WhatsApp y llamadas para hablar con su familia, además de Instagram y YouTube para otros fines; nunca ha usado una aplicación de cuidado familiar, pero se siente cómoda configurando alarmas, recordatorios y notificaciones, y preferiría una app de cuidado dedicada que sea sencilla y sin demasiadas opciones. Su principal fuente de ansiedad es no saber si su abuela tomó correctamente sus medicamentos o si le ocurrió algo, ya que al estar lejos siente que no siempre puede reaccionar rápidamente. Como funcionalidad ideal, mencionó que le gustaría que la app le avise si su familiar tomó o no el medicamento en el horario establecido, y que le llegue una alerta cuando se olvide de tomarlo, para poder saber rápidamente si todo está bien.
        </p>
      </td>
    </tr>
  </tbody>
</table>


<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 4</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <img src="assets/entrevistaleo.jpeg" alt="Entrevista del segmento 2, participante 4" width="900">
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de seguimiento</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Leonardo López</td>
      <td><strong>Adulto mayor acompañado</strong></td>
      <td>Su abuela</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>23 años</td>
      <td><strong>Frecuencia de contacto</strong></td>
      <td>Frecuente, principalmente cuando está en casa.</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>Callao</td>
      <td><strong>Seguimiento actual</strong></td>
      <td>Pregunta directamente si su familiar tomó la medicación y le recuerda durante la tarde</td>
    </tr>
    <tr>
      <td><strong>Ocupación</strong></td>
      <td>Estudiante de Ingenieria de Sistemas</td>
      <td><strong>Contexto digital</strong></td>
      <td>Usa WhatsApp, Instagram, Facebook y YouTube. Se siente cómodo configurando alertas y notificaciones.</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Duración:</strong> 03:47 </td>
      <td colspan="2">
        <strong>URL de grabación:</strong>
        <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a195_upc_edu_pe/IQCTICYc0qcaTJq-wuA0bfsPARkNXpr37NWUhfkv5UahKdA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=srf1cK">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a195_upc_edu_pe/IQCTICYc0qcaTJq-wuA0bfsPARkNXpr37NWUhfkv5UahKdA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=srf1cK</a>
      </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de la entrevista</strong>
        <p> Leonardo López (23 años, estudiante, reside en el Callao) vive con su abuela, su mamá y su papá. Mantiene una comunicación frecuente con su familiar adulto mayor, principalmente cuando se encuentra en casa. Su método actual de seguimiento consiste en preguntarle directamente a su abuela si tomó sus medicamentos y recordarle durante la tarde que debe tomarlos. Este seguimiento le toma aproximadamente 10 minutos al día, dependiendo de si su familiar ha tomado o no sus medicamentos.
Relató que en varias ocasiones su abuela olvidó tomar sus pastillas, especialmente durante la noche mientras estaban comiendo, y se enteraron del olvido después de la comida, momento en el que su abuela terminó tomando la medicación. Debido a estas situaciones, actualmente consideran necesario recordarle cada cierto tiempo durante la tarde. En cuanto a su contexto digital, utiliza principalmente WhatsApp, Instagram, Facebook y YouTube. Nunca ha utilizado una aplicación específica para el cuidado de un familiar, pero se siente cómodo configurando alertas y notificaciones en aplicaciones móviles.
Su principal preocupación respecto al cuidado de su familiar es que no siga una buena alimentación, que olvide tomar sus medicamentos o que no se cuide adecuadamente en general. Como funcionalidad ideal, le gustaría contar con una herramienta que permita saber de alguna manera cuándo su familiar ha tomado sus pastillas y que pueda notificarle esta información, brindándole mayor seguridad sobre el cumplimiento de la medicación.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 5: Matías Carrillo</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <img src="assets/segmento-2-entrevista-5-matias-carrillo.png" alt="Entrevista a Matías Carrillo" width="900">
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de seguimiento</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Matías Carrillo</td>
      <td><strong>Adulto mayor acompañado</strong></td>
      <td>Su abuela (enfermedades: artritis e hipertensión)</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>25 años</td>
      <td><strong>Frecuencia de contacto</strong></td>
      <td>Dos visitas semanales y llamadas casi a diario</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>San Miguel</td>
      <td><strong>Seguimiento actual</strong></td>
      <td>Pregunta directamente a su abuela por llamada o en persona y normalmente confía en su respuesta; si la nota dudosa o no contesta, la vuelve a llamar más tarde o pide a otro familiar que se acerque. Dedica en promedio entre 40 minutos y 1 hora a la semana a este seguimiento.</td>
    </tr>
    <tr>
      <td><strong>Ocupación</strong></td>
      <td>Diseñador gráfico freelance</td>
      <td><strong>Contexto digital</strong></td>
      <td>Utiliza smartphone, WhatsApp, Instagram y Yape con frecuencia. Nunca ha usado una app específica para el cuidado de un familiar; se siente muy cómodo configurando alertas y recordatorios, ya que los usa habitualmente para su trabajo.</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Duración:</strong> 5:03</td>
      <td colspan="2">
        <strong>URL de grabación:</strong>
        <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a267_upc_edu_pe/IQCvb0DcKq0PSL6IAvUGOXn9AVWJqkj8WyzFVrpEdhryL7k?e=wSH7II&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D">https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a267_upc_edu_pe/IQCvb0DcKq0PSL6IAvUGOXn9AVWJqkj8WyzFVrpEdhryL7k?e=wSH7II&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D</a>
      </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de la entrevista</strong>
        <p>Matías Carrillo tiene 25 años, vive en San Miguel con sus padres y trabaja como diseñador gráfico freelance, lo que le da un horario flexible para acompañar a su abuela, quien vive sola a pocas cuadras de su casa y padece artritis e hipertensión. La visita dos veces por semana y la llama casi a diario para preguntarle por su estado. Su método actual de seguimiento consiste en preguntarle directamente, por llamada o en persona, si ya tomó sus medicamentos; cuando la nota dudosa al responder o no logra contactarla, la vuelve a llamar más tarde o pide a otro familiar que se acerque a verificar. Este seguimiento le toma entre 40 minutos y una hora a la semana.</p>
        <p>Relató un episodio en el que su abuela le confirmó por teléfono haber tomado su pastilla para la presión, pero al visitarla al día siguiente notó que la pastilla del día anterior seguía en el pastillero, dándose cuenta casi 24 horas después de que en realidad no la había tomado. En cuanto a su contexto digital, utiliza con frecuencia WhatsApp, Instagram y Yape, nunca ha usado una aplicación de cuidado familiar, pero se siente muy cómodo configurando alertas y recordatorios, pues los usa habitualmente en su trabajo.</p>
        <p>Su principal fuente de ansiedad es que, dado el riesgo asociado a la hipertensión de su abuela, un olvido de medicación no es un asunto menor, y al vivir sola, un evento grave podría no ser detectado a tiempo. Como funcionalidad ideal, mencionó que le gustaría recibir un aviso automático que confirme si su abuela tomó su medicación en el horario correspondiente o si se le pasó la hora, para reducir la necesidad de llamarla constantemente y solo intervenir cuando realmente sea necesario.</p>
      </td>
    </tr>
  </tbody>
</table>

### 2.2.3. Análisis de entrevistas

El análisis de las entrevistas se organizó por segmento objetivo. Primero se identificaron los principales hallazgos obtenidos de cada participante y luego se contrastaron sus respuestas para reconocer características comunes.

Las características fueron clasificadas como objetivas o subjetivas y su recurrencia será expresada mediante frecuencias y porcentajes. Estos resultados servirán como base para la definición y ajuste de los User Persona de Tata.

## Segmento 1: Adultos mayores

##### Hallazgos por entrevista

<table>
  <thead>
    <tr>
      <th>Entrevista</th>
      <th>Características objetivas</th>
      <th>Características subjetivas</th>
      <th>Hallazgo principal</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Entrevista N.° 1</td>
      <td>Tiene 64 años, es jubilado (ex mecánico y conductor), es viudo y vive solo en San Martín de Porres. Sigue tratamiento para hipertensión (losartán y amlodipino), dolor de columna (celecoxib) y colesterol (atorvastatina), sin un recordatorio fijo. Usa WhatsApp y Facebook, y recibe apoyo esporádico de su único hijo, quien vive en otro distrito.</td>
      <td>Le preocupa sufrir un evento grave de salud por no medicarse correctamente al vivir solo y sin nadie que lo note a tiempo. Evita aplicaciones nuevas o que percibe como complejas, aunque tiene buena disposición hacia los comandos de voz. Le gustaría contar con un mecanismo de aviso simple, similar a un timbre, que no dependa de la disponibilidad de un familiar.</td>
      <td>Vivir solo y sin un método fijo de recordatorio lo lleva a olvidar frecuentemente si ya tomó una dosis, dándose cuenta solo cuando aparecen síntomas físicos; necesita un aviso simple e independiente del contacto esporádico con su familiar.</td>
    </tr>
    <tr>
      <td>Entrevista N.° 2</td>
      <td>Tiene 72 años, es jubilada y vive en el Callao con sus hijas. Utiliza medicamentos para las crisis de migraña y uno de ellos lo toma por las noches para poder dormir. Usa principalmente WhatsApp y recibe apoyo de sus hijas para el seguimiento de su medicación.</td>
      <td>Le preocupa principalmente cuando presenta una crisis de migraña. Considera que algunas aplicaciones nuevas son difíciles de utilizar cuando no conoce su funcionamiento. Le gustaría tener herramientas accesibles e información disponible sobre su tratamiento y las crisis de migraña.</td>
      <td>Necesita una herramienta sencilla y fácil de consultar que le permita acceder a información sobre sus crisis de migraña y recordar o verificar las indicaciones de su medicación.</td>
    </tr>
  </tbody>
</table>

##### Características representativas del segmento

<table>
  <thead>
    <tr>
      <th>Tipo</th>
      <th>Característica</th>
      <th>Evidencia</th>
      <th>Frecuencia</th>
      <th>Porcentaje</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Objetiva</td>
      <td>Utiliza WhatsApp como principal canal de comunicación digital</td>
      <td>Entrevistas N.° 1 y N.° 2</td>
      <td>2/2</td>
      <td>100%</td>
    </tr>
    <tr>
      <td>Objetiva</td>
      <td>Ha olvidado alguna vez tomar una dosis de su medicación</td>
      <td>Entrevistas N.° 1 y N.° 2</td>
      <td>2/2</td>
      <td>100%</td>
    </tr>
    <tr>
      <td>Subjetiva</td>
      <td>Considera difíciles de utilizar las aplicaciones nuevas o que no comprende bien cómo funcionan</td>
      <td>Entrevistas N.° 1 y N.° 2</td>
      <td>2/2</td>
      <td>100%</td>
    </tr>
    <tr>
      <td>Subjetiva</td>
      <td>Manifiesta interés o buena disposición hacia una herramienta simple que le facilite el recordatorio o seguimiento de su medicación</td>
      <td>Entrevistas N.° 1 y N.° 2</td>
      <td>2/2</td>
      <td>100%</td>
    </tr>
  </tbody>
</table>

##### Conclusión del segmento 1

Las dos entrevistas registradas hasta el momento para este segmento muestran que los adultos mayores gestionan tratamientos crónicos (hipertensión, dolor de columna, colesterol y crisis de migraña) sin un método fijo de recordatorio, apoyándose en rutinas informales asociadas a los momentos del día. Ambos participantes reportan haber olvidado alguna toma, dándose cuenta generalmente por consecuencias indirectas (síntomas físicos o no poder dormir) más que por un mecanismo de verificación propio. El nivel de apoyo familiar disponible varía: mientras que Manuel vive solo y solo cuenta con recordatorios esporádicos de su hijo, Rosario vive con sus hijas y recibe un acompañamiento más cercano; en ambos casos, sin embargo, el adulto mayor sigue siendo responsable directo de reconocer y ejecutar su toma. En cuanto al contexto digital, ambos utilizan WhatsApp como principal herramienta y evitan aplicaciones nuevas que perciban como complejas, lo que confirma la necesidad de que la interacción con Tata sea extremadamente simple y de baja carga cognitiva. Asimismo, ambos expresan apertura hacia mecanismos de aviso o consulta sencillos (un aviso tipo timbre, información accesible sobre su condición), lo que valida el enfoque de confirmación de toma mediante un toque o por voz que propone la solución. Esta conclusión se ampliará una vez se incorpore la Entrevista N.° 3 pendiente de este segmento.

#### Segmento 2: Familiares o cuidadores

##### Hallazgos por entrevista

<table>
  <thead>
    <tr>
      <th>Entrevista</th>
      <th>Características objetivas</th>
      <th>Características subjetivas</th>
      <th>Hallazgo principal</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Entrevista N.° 1: Valeri Rojas</td>
      <td>22 años, vive en Los Olivos con sus padres y su abuela (con diabetes), estudiante universitaria. Vive en el mismo hogar que su abuela y la ve/conversa con ella todos los días.</td>
      <td>Considera que preguntar directamente no siempre es suficiente: hubo una ocasión en que la familia asumió que su abuela ya había tomado el medicamento y luego se dieron cuenta de que no fue así. Valora recibir un aviso automático de la toma y una alerta ante olvidos o retrasos, sobre todo porque su abuela no usa WhatsApp, solo llamadas.</td>
      <td>Incluso viviendo bajo el mismo techo, el seguimiento depende de la memoria y honestidad de las respuestas del adulto mayor, lo que puede generar falsas certezas sobre si la medicación fue tomada.</td>
    </tr>
    <tr>
      <td>Entrevista N.° 2: Sebastián Vásquez</td>
      <td>26 años, vive en Magdalena, estudia y trabaja desde casa. Acompaña a su abuelo y mantiene contacto mediante visitas, llamadas y videollamadas.</td>
      <td>Considera poco confiable depender únicamente de la respuesta de su abuelo para comprobar una toma. Valora recibir información sin realizar verificaciones constantes.</td>
      <td>El seguimiento a distancia genera incertidumbre porque no existe un mecanismo confiable para conocer si la medicación fue cumplida.</td>
    </tr>
    <tr>
      <td>Entrevista N.° 3: Marvi Alarcón</td>
      <td>20 años, vive en Comas con sus padres y hermano, estudiante de Psicología. Acompaña a su abuela, a quien visita 2 o 3 veces al mes y contacta por llamada o mensaje el resto del tiempo.</td>
      <td>Le genera ansiedad no saber si su abuela tomó correctamente sus medicamentos o si le ocurrió algo, sintiendo que al estar lejos no siempre puede reaccionar rápido. Cuando tiene dudas, recurre a otro familiar cercano para verificar. Preferiría una app de cuidado dedicada, simple y sin demasiadas opciones.</td>
      <td>La distancia física alarga el tiempo de reacción ante un posible olvido y obliga a depender de terceros para confirmar la toma, generando incertidumbre prolongada.</td>
    </tr>
<tr>
      <td>Entrevista N.° 4: Leonardo López</td>
      <td>Tiene 23 años y vive con su abuela, mamá y papá. Mantiene contacto frecuente con su familiar adulto mayor. Actualmente realiza el seguimiento preguntándole si tomó sus medicamentos y recordándole los horarios. Utiliza WhatsApp, Instagram, Facebook y YouTube.</td>
      <td>Le preocupa que su abuela no siga una buena alimentación, olvide tomar sus medicamentos o no se cuide adecuadamente. Considera importante poder saber con certeza si tomó sus pastillas y se siente cómodo configurando alertas y notificaciones.</td>
      <td>Necesita una herramienta que permita confirmar si su familiar tomó su medicación y enviarle una notificación, reduciendo la incertidumbre y facilitando el seguimiento a distancia.</td>
    </tr>
        <tr>
  <td>Entrevista N.° 5: Matías Carrillo</td>
  <td>25 años, vive en San Miguel con sus padres, diseñador gráfico freelance con horario flexible. Acompaña a su abuela, a quien visita dos veces por semana y contacta por llamada casi a diario el resto del tiempo.</td>
  <td>Considera que, dado el riesgo asociado a la hipertensión de su abuela, un olvido de medicación no es menor, y al vivir sola un evento grave podría no detectarse a tiempo. Cuando tiene dudas sobre una toma, recurre a otro familiar cercano para verificar. Se siente muy cómodo configurando alertas y recordatorios.</td>
  <td>Incluso con contacto casi diario, confiar en la respuesta verbal del adulto mayor generó una falsa certeza sobre el cumplimiento de una toma, descubierta casi un día después.</td>
</tr>
  </tbody>
</table>

##### Características representativas del segmento

<table>
  <thead>
    <tr>
      <th>Tipo</th>
      <th>Característica</th>
      <th>Evidencia</th>
      <th>Frecuencia</th>
      <th>Porcentaje</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Objetiva</td>
      <td>El seguimiento se realiza mediante visitas y comunicación remota</td>
      <td>Entrevistas N.° 2, N.° 3 y N.° 5</td>
      <td>3/5</td>
      <td>60%</td>
    </tr>
    <tr>
      <td>Objetiva</td>
      <td>El familiar utiliza habitualmente aplicaciones móviles</td>
      <td>Entrevistas N.° 1, N.° 2, N.° 3, N.° 4 y N.° 5</td>
      <td>5/5</td>
      <td>100%</td>
    </tr>
    <tr>
      <td>Subjetiva</td>
      <td>Existe incertidumbre sobre el cumplimiento de la medicación</td>
      <td>Entrevistas N.° 1, N.° 2, N.° 3, N.° 4 y N.° 5</td>
      <td>5/5</td>
      <td>100%</td>
    </tr>
    <tr>
      <td>Subjetiva</td>
      <td>Se valora recibir información sin realizar verificaciones constantes</td>
      <td>Entrevistas N.° 1, N.° 2, N.° 3, N.° 4 y N.° 5</td>
      <td>5/5</td>
      <td>100%</td>
    </tr>
    <tr>
      <td>Subjetiva</td>
      <td>Existe preocupación por el cuidado del adulto mayor cuando se encuentra solo</td>
      <td>Entrevistas N.° 1, N.° 2, N.° 3 y N.° 5</td>
      <td>4/5</td>
      <td>80%</td>
    </tr>
  </tbody>
</table>

##### Conclusión del segmento 2

Las cinco entrevistas registradas para este segmento evidencian un patrón consistente: el seguimiento de la medicación depende casi exclusivamente de la comunicación directa con el adulto mayor ya sea presencial, por llamada o por mensaje y de la confianza en su respuesta, sin un mecanismo objetivo que confirme el cumplimiento. Los cinco entrevistados relataron al menos un episodio concreto en el que esta dependencia generó una falsa certeza o un descubrimiento tardío de una toma omitida (Valeri, Sebastián, Marvi, Leonardo y Matías), lo que confirma que preguntar directamente no es un método confiable, incluso cuando existe convivencia en el mismo hogar o contacto casi diario. La forma de contacto varía según la cercanía física: quienes conviven con el adulto mayor (Valeri, Leonardo) realizan un seguimiento diario e informal, mientras que quienes no conviven con él (Sebastián, Marvi, Matías) dependen de visitas periódicas y llamadas, lo que amplía el tiempo de reacción ante un posible olvido. Todos los participantes usan aplicaciones móviles con soltura y se sienten cómodos configurando alertas y notificaciones, lo que respalda la viabilidad de una solución móvil para este segmento. Asimismo, todos coinciden en preferir recibir información o notificaciones automáticas antes que depender de verificaciones constantes, y la mayoría expresa preocupación explícita por la seguridad del adulto mayor cuando se encuentra solo. En conjunto, estos hallazgos evidencian la necesidad de un mecanismo de monitoreo remoto confiable que reemplace la dependencia actual de la comunicación verbal y reduzca la incertidumbre del cuidador.

## 2.3. Needfinding

A partir de la información recolectada en el proceso de entrevistas y del análisis competitivo desarrollado previamente, el equipo procedera a realizar el Needfinding, con el objetivo de construir una comprensión profunda y estructurada de los dos segmentos objetivo de Tata. Esta sección incluye la elaboración de los User Personas que representan a cada segmento, el User Task Matrix que consolida las tareas relevantes que estos realizan, los User Journey Maps en su versión As-Is, los Empathy Maps por cada arquetipo, el Big Picture EventStorming del dominio del negocio, y el glosario de Ubiquitous Language que unifica el vocabulario del equipo en torno al dominio del problema.

### 2.3.1. User Personas

**Segmento 1: Adultos mayores**
<p align="center">
  <img src="assets/User_Persona1.png" alt="user_persona_valentina" width="500"/>
</p>

**Segmento 2: Familiares o cuidadores de adultos mayores**
<p align="center">
  <img src="assets/User_Persona2.png" alt="user_persona_andrea" width="500"/>
</p>

### 2.3.2. User Task Matrix

#### Segmento 1: Adultos mayores

<div align="center"> <table> <thead> <tr> <th>Tarea</th> <th>Frecuencia</th> <th>Importancia</th> </tr> </thead> <tbody> <tr> <td>Recordar los medicamentos que debe tomar</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Identificar cuándo debe tomar un medicamento</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Tener sus medicamentos disponibles cuando los necesita</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Tomar sus medicamentos durante una crisis de salud</td> <td>Sometimes</td> <td>High</td> </tr> <tr> <td>Tomar el medicamento indicado antes de dormir</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Recordar si ya realizó una toma</td> <td>Sometimes</td> <td>High</td> </tr> <tr> <td>Consultar a sus familiares sobre aspectos relacionados con sus medicamentos</td> <td>Sometimes</td> <td>Medium</td> </tr> <tr> <td>Informar a sus familiares sobre su estado de salud</td> <td>Sometimes</td> <td>Medium</td> </tr> <tr> <td>Buscar información sobre sus problemas de salud</td> <td>Sometimes</td> <td>Medium</td> </tr> <tr> <td>Aprender a utilizar nuevas herramientas para el cuidado de su salud</td> <td>Rarely</td> <td>Medium</td> </tr> </tbody> </table> </div>

#### Segmento 2: Familiares o cuidadores de adultos mayores

<div align="center"> <table> <thead> <tr> <th>Tarea</th> <th>Frecuencia</th> <th>Importancia</th> </tr> </thead> <tbody> <tr> <td>Comunicarse con el adulto mayor para conocer su estado de salud</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Preguntar al adulto mayor si tomó sus medicamentos</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Recordar al adulto mayor que debe tomar sus medicamentos</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Verificar que el adulto mayor haya tomado sus medicamentos</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Realizar seguimiento del tratamiento del adulto mayor</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Detectar cuando el adulto mayor olvida una toma</td> <td>Sometimes</td> <td>High</td> </tr> <tr> <td>Recordar periódicamente los horarios de medicación</td> <td>Often</td> <td>High</td> </tr> <tr> <td>Consultar directamente al adulto mayor cuando existe duda sobre una toma</td> <td>Sometimes</td> <td>Medium</td> </tr> <tr> <td>Dedicar tiempo diario al seguimiento de la medicación</td> <td>Often</td> <td>Medium</td> </tr> <tr> <td>Preocuparse por el cuidado general del adulto mayor cuando no está presente</td> <td>Often</td> <td>High</td> </tr> </tbody> </table> </div>

#### Análisis del User Task Matrix

Las tareas con mayor frecuencia e importancia para el segmento de adultos mayores están relacionadas con recordar y realizar correctamente sus tomas de medicamentos. Destacan recordar los medicamentos que debe tomar, identificar cuándo debe tomarlos, tenerlos disponibles y realizar las tomas correspondientes, principalmente calificadas como Often y High. La entrevista evidencia que el cumplimiento de la medicación puede estar relacionado con su bienestar, especialmente en situaciones como las crisis de migraña o la toma de medicamentos durante la noche. Asimismo, existe una necesidad de contar con herramientas sencillas que puedan ser comprendidas y utilizadas sin generar dificultades.

Para el segmento de familiares o cuidadores, las tareas de mayor frecuencia e importancia son preguntar si el adulto mayor tomó sus medicamentos, recordarle que debe tomarlos, verificar que la toma se haya realizado y realizar seguimiento del tratamiento. Estas tareas muestran que actualmente el familiar depende principalmente de la comunicación directa con el adulto mayor para conocer si cumplió con su medicación. Además, el entrevistado indicó que dedica aproximadamente 10 minutos diarios a realizar este tipo de seguimiento.

Una de las principales coincidencias entre ambos segmentos es que ambos participan en el cumplimiento y seguimiento de la medicación. El adulto mayor realiza las acciones relacionadas directamente con sus medicamentos, mientras que el familiar participa mediante recordatorios, preguntas y verificación. Por ello, una misma situación puede generar una tarea para ambos usuarios: mientras el adulto mayor necesita recordar y realizar una toma, el familiar necesita comprobar que esta se haya realizado.

La principal diferencia se encuentra en el rol que desempeña cada segmento dentro del proceso. El adulto mayor es quien ejecuta directamente la toma y necesita una forma sencilla de recordar sus medicamentos y horarios. En cambio, el familiar o cuidador cumple un rol de supervisión, dedicando tiempo a comunicarse con el adulto mayor y verificar que el tratamiento se esté siguiendo correctamente.

Finalmente, las tareas identificadas muestran que existe una necesidad de reducir la dependencia de la comunicación verbal para comprobar las tomas. Mientras que actualmente el familiar debe preguntar directamente al adulto mayor y confiar en su respuesta, el adulto mayor necesita una manera sencilla de indicar que ya realizó su toma. Esta relación entre ambos segmentos es fundamental para TATA, ya que permite plantear una solución que facilite el cumplimiento del tratamiento para el adulto mayor y, al mismo tiempo, reduzca la incertidumbre del familiar.

### 2.3.3. User Journey Mapping

#### Segmento 1: Adultos mayores

![journeymap1.png](assets/journeymap1.png)

#### Segmento 2: Familiares o cuidadores de adultos mayores

![journeymap2.png](assets/journeymap2.png)

### 2.3.4. Empathy Mapping

#### Segmento 1: Adultos mayores

![empathymap1.png](assets/empathymap1.png)

#### Segmento 2: Familiares o cuidadores de adultos mayores

![empathymap2.png](assets/empathymap2.png)

### 2.3.5. Big Picture EventStorming

El Big Picture EventStorming permitió representar de forma general cómo se desarrolla el dominio de Tata, desde el registro y la vinculación de los usuarios hasta el seguimiento de las tomas, la generación de alertas y el análisis de la adherencia. El modelo se construyó principalmente a partir de eventos de dominio expresados como hechos ya ocurridos y organizados según su secuencia dentro del negocio.

Para facilitar su lectura, el dominio se dividió en cuatro grupos principales: **Cuenta y cuidado**, **Tratamiento y toma**, **Omisión, seguimiento y analítica**, y **Continuidad y accesibilidad**. Los eventos principales se representaron mediante notas naranjas, mientras que las barras verticales identifican eventos pivote que marcan cambios relevantes dentro del flujo. También se incorporaron puntos problemáticos para mantener visibles situaciones que requieren mayor análisis o validación durante el desarrollo del proyecto.

![Big Picture EventStorming de Tata](assets/big-picture-eventstorming.png)

*Figura. Big Picture EventStorming de Tata.*

#### Cuenta y cuidado

Este flujo representa la incorporación inicial de los usuarios al ecosistema de Tata y el establecimiento de la relación de cuidado. Comienza con la creación y verificación de la cuenta del familiar o cuidador, continúa con su habilitación y la activación del plan correspondiente.

Posteriormente, se registra el perfil del adulto mayor y se genera el mecanismo de vinculación entre ambas partes. El flujo culmina cuando se registra el consentimiento y se confirma el vínculo de cuidado. Este último evento resulta importante porque permite continuar con la configuración y seguimiento del tratamiento asociado al adulto mayor.

Los eventos pivote permiten distinguir momentos relevantes dentro del proceso, como la habilitación de la cuenta y la confirmación del vínculo. Asimismo, los puntos problemáticos asociados permiten mantener visibles aspectos que todavía pueden requerir validación, como la seguridad del proceso de vinculación y el consentimiento del adulto mayor.

![Cuenta y cuidado](assets/big-picture-cuenta-cuidado.png)

*Figura. Flujo de cuenta y cuidado.*

#### Tratamiento y toma

Este grupo describe el flujo principal relacionado con la configuración del tratamiento y la ejecución cotidiana de una toma. Inicialmente se registra el tratamiento, el medicamento, la dosis, el horario y los recordatorios necesarios. Cuando la configuración se encuentra completa, el tratamiento pasa a un estado activo y Tata puede calcular las próximas tomas programadas.

Al acercarse el horario establecido, se envía el recordatorio y se abre una ventana para que el adulto mayor registre la confirmación. A partir de este punto aparecen dos resultados principales. Si la toma es confirmada, se registra el evento correspondiente y se actualiza el historial diario. Si no existe confirmación dentro del periodo esperado, el flujo continúa hacia el proceso de gestión de omisiones.

La separación entre **Tratamiento activado** y los eventos correspondientes a una toma concreta permite distinguir la configuración general del tratamiento de su ejecución diaria. De igual forma, la bifurcación entre una toma confirmada y una toma no confirmada representa uno de los principales cambios de comportamiento dentro del dominio.

![Tratamiento y toma](assets/big-picture-tratamiento-toma.png)

*Figura. Flujo de tratamiento y toma.*

#### Omisión, seguimiento y analítica

Este flujo representa lo que ocurre cuando una toma permanece sin confirmación y requiere atención adicional. Tata puede emitir un recordatorio reforzado y mantener abierta una ventana de tolerancia. Si el periodo definido finaliza sin una confirmación, la toma se registra como omitida y se genera una alerta dirigida al familiar o cuidador.

La alerta puede continuar mediante los canales configurados y, cuando corresponde, iniciar un proceso de escalamiento. Posteriormente, el familiar recibe información sobre la situación y puede realizar el seguimiento correspondiente. De esta forma, Tata no se limita a recordar una toma, sino que también permite informar al responsable del cuidado cuando se produce una situación relevante.

Los registros generados durante las tomas también alimentan el análisis de adherencia. Con el historial acumulado se pueden consolidar periodos de seguimiento, calcular indicadores e identificar patrones recurrentes, como horarios en los que aparecen retrasos u omisiones con mayor frecuencia. A partir de estos resultados, Tata puede mostrar recomendaciones orientadas a mejorar la continuidad del tratamiento.

![Omisión, seguimiento y analítica](assets/big-picture-omision-seguimiento-analitica.png)

*Figura. Flujo de omisión, seguimiento y analítica.*

#### Continuidad y accesibilidad

Este último grupo reúne dos capacidades complementarias del dominio: la accesibilidad de la experiencia y la continuidad del tratamiento.

En cuanto a la accesibilidad, el usuario puede adaptar determinados aspectos de interacción de acuerdo con sus necesidades. Entre los eventos considerados se encuentran el ajuste del tamaño del texto, la habilitación de la confirmación por voz y el almacenamiento de las preferencias de accesibilidad. Estas configuraciones buscan reducir las barreras de interacción para adultos mayores con distintos niveles de familiaridad con dispositivos móviles.

Por otro lado, el flujo de continuidad considera el seguimiento de la disponibilidad de medicamentos. Tata puede recalcular el stock restante y detectar cuándo la cantidad disponible comienza a ser insuficiente. A partir de ello se puede emitir un recordatorio de reabastecimiento e iniciar el registro de la reposición. Una vez confirmada y registrado el nuevo lote, la agenda de tomas puede actualizarse para mantener la continuidad del tratamiento.

Aunque ambos flujos responden a necesidades diferentes, se incluyen dentro de esta vista general porque complementan el objetivo principal de Tata: facilitar una gestión de la medicación que pueda mantenerse en el tiempo y que resulte accesible para el adulto mayor.

![Continuidad y accesibilidad](assets/big-picture-continuidad-accesibilidad.png)

*Figura. Flujos de continuidad y accesibilidad.*

En conjunto, el Big Picture EventStorming permitió identificar una secuencia global que parte de la incorporación y vinculación de los usuarios, continúa con la configuración y ejecución del tratamiento y se extiende hacia el manejo de omisiones, el seguimiento familiar, el análisis de la adherencia y la continuidad del tratamiento. Esta vista general sirve como base para profundizar posteriormente en los procesos del dominio mediante el EventStorming desarrollado en la sección de Strategic-Level Domain-Driven Design.

Enlace a la versión del Big Picture EventStorming: [https://miro.com/app/board/uXjVHq5Jc9w=/](https://miro.com/app/board/uXjVHq5Jc9w=/)

#### 2.3.6. Ubiquitous Language

El Ubiquitous Language se definió a partir de los conceptos identificados durante el análisis del dominio y el desarrollo del EventStorming. Su propósito es establecer un vocabulario común entre los integrantes del equipo y reducir interpretaciones diferentes sobre los elementos que forman parte de Tata. Los términos se redactan en inglés, incluyendo su equivalente en español entre paréntesis, mientras que la definición correspondiente se mantiene en español.

Debido a que un mismo término puede adquirir un significado particular según el contexto en el que se utiliza, el vocabulario se organizó de acuerdo con los Bounded Contexts identificados. Esto permite mantener definiciones precisas dentro de cada parte del dominio y facilita la posterior especificación de reglas, eventos y relaciones.

##### Identidad y suscripción

| Término | Definición |
| --- | --- |
| Account (Cuenta) | Registro de acceso de un usuario en Tata. |
| User (Usuario) | Persona autenticada que utiliza la aplicación. |
| Account status (Estado de cuenta) | Condición que indica si la cuenta se encuentra habilitada. |
| Plan (Plan) | Conjunto de funcionalidades asociado a una modalidad de uso. |
| Subscription (Suscripción) | Relación vigente entre una cuenta y un plan. |
| Consent (Consentimiento) | Autorización registrada para el uso de datos y funcionalidades relacionadas con el cuidado. |
| Verified email (Correo verificado) | Correo cuya propiedad fue confirmada por el usuario. |

##### Vínculo de cuidado

| Término | Definición |
| --- | --- |
| Older adult (Adulto mayor) | Persona cuyo tratamiento es acompañado mediante Tata. |
| Family member (Familiar) | Persona cercana que consulta y acompaña el seguimiento del adulto mayor. |
| Caregiver (Cuidador) | Usuario autorizado para supervisar información relacionada con el adulto mayor. |
| Care link (Vínculo de cuidado) | Relación autorizada entre un cuidador y un adulto mayor. |
| Linking code (Código de vinculación) | Código temporal utilizado para iniciar la asociación entre usuarios. |
| Consent (Consentimiento) | Aceptación del adulto mayor para establecer la relación de cuidado. |
| Emergency contact (Contacto de emergencia) | Información de contacto disponible para situaciones que requieren mayor atención. |

##### Gestión del tratamiento

| Término | Definición |
| --- | --- |
| Treatment (Tratamiento) | Conjunto de reglas que define cómo debe administrarse un medicamento. |
| Medication (Medicamento) | Producto asociado a una pauta de tratamiento. |
| Dose (Dosis) | Cantidad indicada para una toma. |
| Frequency (Frecuencia) | Periodicidad con la que debe realizarse una toma. |
| Intake time (Horario de toma) | Hora programada para administrar una dosis. |
| Instructions (Instrucciones) | Indicaciones asociadas a la administración del medicamento. |
| Reminder (Recordatorio) | Aviso programado relacionado con una toma futura. |
| Active treatment (Tratamiento activo) | Tratamiento completo y habilitado para generar tomas programadas. |

##### Ejecución de tomas

| Término | Definición |
| --- | --- |
| Intake (Toma) | Instancia concreta de una dosis programada. |
| Next intake (Próxima toma) | Siguiente toma pendiente según la programación vigente. |
| Scheduled intake (Toma programada) | Toma asociada a una fecha y hora determinadas. |
| Confirmation window (Ventana de confirmación) | Intervalo disponible para registrar la confirmación de una toma. |
| Confirmation (Confirmación) | Registro realizado por el usuario para indicar que completó una toma. |
| Voice confirmation (Confirmación por voz) | Confirmación registrada a partir de una frase reconocida por el sistema. |
| Tap confirmation (Confirmación por toque) | Confirmación registrada mediante una interacción táctil. |
| Daily history (Historial diario) | Registro de las tomas y sus estados correspondientes a un día. |

##### Omisión y escalamiento

| Término | Definición |
| --- | --- |
| Unconfirmed intake (Toma no confirmada) | Toma que no posee una confirmación dentro de la ventana inicial. |
| Grace period (Tolerancia) | Tiempo adicional disponible antes de considerar una omisión. |
| Pending (Pendiente) | Estado temporal previo a determinar que una toma fue omitida. |
| Omission (Omisión) | Toma que permanece sin confirmación después de finalizar el periodo permitido. |
| Alert (Alerta) | Aviso generado para comunicar una situación que requiere atención del cuidador. |
| Escalation (Escalamiento) | Incremento del nivel de atención cuando una situación continúa sin respuesta. |
| Omission case (Caso de omisión) | Seguimiento de una omisión desde su detección hasta su cierre. |

##### Seguimiento familiar

| Término | Definición |
| --- | --- |
| Family summary (Resumen familiar) | Vista consolidada del estado reciente del adulto mayor. |
| Follow-up (Seguimiento) | Conjunto de acciones realizadas por el familiar o cuidador para acompañar al adulto mayor. |
| Older adult status (Estado del adulto) | Situación reciente obtenida a partir de las tomas, confirmaciones y alertas disponibles. |
| Alert (Alerta) | Situación presentada al familiar porque requiere su atención. |
| Caregiver note (Nota del cuidador) | Registro textual asociado a una intervención o situación observada. |
| Contact (Contacto) | Canal disponible para comunicarse con el adulto mayor. |
| Intervention (Intervención) | Acción realizada por el cuidador ante un estado, alerta o necesidad de seguimiento. |

##### Accesibilidad y preferencias

| Término | Definición |
| --- | --- |
| Text size (Tamaño de texto) | Escala visual aplicada a los textos de la aplicación. |
| Contrast (Contraste) | Nivel de diferenciación visual aplicado a los elementos de la interfaz. |
| Reduced motion (Reducción de movimiento) | Preferencia que disminuye animaciones y transiciones de la aplicación. |
| Voice confirmation (Confirmación por voz) | Preferencia que habilita el uso de la voz como mecanismo de confirmación de una toma. |
| Reading assistance (Ayuda de lectura) | Soporte destinado a facilitar la comprensión del contenido presentado. |
| Quiet hours (Horario de silencio) | Intervalo en el que se restringen determinadas notificaciones no críticas. |
| Notification channel (Canal de notificación) | Medio habilitado para recibir avisos. |
| Preferences (Preferencias) | Conjunto de configuraciones asociadas a la experiencia de un usuario. |

##### Analítica de adherencia

| Término | Definición |
| --- | --- |
| Adherence (Adherencia) | Grado de cumplimiento del tratamiento durante un periodo determinado. |
| Adherence rate (Tasa de adherencia) | Porcentaje de tomas cumplidas respecto de las tomas esperadas durante un periodo. |
| Late intake (Toma tardía) | Toma confirmada después de su horario previsto, pero dentro del periodo considerado válido. |
| Omission (Omisión) | Toma que no fue confirmada dentro del periodo establecido. |
| Time pattern (Patrón horario) | Tendencia recurrente asociada a determinadas franjas de tiempo. |
| Omission risk (Riesgo de omisión) | Estimación de la posibilidad de que se produzcan futuras omisiones. |
| Insight (Insight) | Hallazgo obtenido a partir del análisis del historial de adherencia. |
| Recommendation (Recomendación) | Consejo orientativo generado a partir de los resultados del análisis. |

##### Inventario y reposición

| Término | Definición |
| --- | --- |
| Inventory (Inventario) | Cantidad disponible de un medicamento. |
| Remaining stock (Stock restante) | Número de unidades disponibles en un momento determinado. |
| Low stock (Stock bajo) | Estado alcanzado cuando las unidades disponibles llegan al umbral establecido. |
| Replenishment threshold (Umbral de reposición) | Cantidad mínima que provoca la generación de un aviso de reabastecimiento. |
| Batch (Lote) | Conjunto de unidades incorporadas al inventario durante una reposición. |
| Replenishment request (Solicitud de reposición) | Registro de la necesidad de reabastecer un medicamento. |
| Continuity (Continuidad) | Condición en la que el tratamiento puede mantenerse sin interrupciones por falta de medicamento. |
| Restocking (Reabastecimiento) | Incremento del stock disponible después de una reposición. |

Algunos términos aparecen en más de un contexto, como **Consent (Consentimiento)**, **Voice confirmation (Confirmación por voz)**, **Omission (Omisión)** y **Alert (Alerta)**. Esta repetición responde a que su significado depende de la responsabilidad del contexto. Por ejemplo, una omisión (omission) representa el estado de una toma no confirmada dentro de **Omisión y escalamiento**, mientras que en **Analítica de adherencia** se utiliza como un dato histórico para calcular indicadores y detectar patrones. Mantener estas diferencias permite utilizar el mismo vocabulario de manera consistente sin mezclar responsabilidades entre los modelos del dominio.

## 2.4. Requirements specification

Durante la etapa de investigación, el equipo pudo confirmar algo que ya se intuía desde el planteamiento inicial del proyecto: muchos adultos mayores tienen dificultades para llevar un control constante de su medicación, y sus familiares, al no vivir con ellos o no tener cómo verificarlo, terminan preocupados sin una forma real de saber si todo está bien. A partir de esos hallazgos, en esta sección se definen los requisitos de **Tata**, buscando que cada funcionalidad responda a una necesidad concreta detectada en las entrevistas y no simplemente a una idea aislada del equipo.
 
Para ordenar este trabajo, la sección se divide en cuatro partes:
 
- **To-Be Scenario Mapping**, donde se compara cómo se vive hoy el problema (As-Is) frente a cómo debería sentirse la experiencia una vez que la app esté funcionando (To-Be).
- **User Stories**, con las funcionalidades descritas desde la perspectiva de cada usuario, tanto el adulto mayor como el familiar que lo acompaña.
- **Impact Map**, que conecta el objetivo del negocio con los actores y los cambios de comportamiento que se busca lograr en ellos.
- **Product Backlog**, donde finalmente se ordenan y priorizan las historias de usuario e historias técnicas que se van a desarrollar.

### 2.4.1. User Stories

A partir de los requisitos identificados durante la investigación y el modelado del dominio, el equipo tradujo las necesidades de los segmentos objetivo en historias de usuario agrupadas en Epics. Las historias consideran las funciones destinadas al adulto mayor, al familiar o cuidador y al visitante del Landing Page.

También se incorporaron Technical Stories para las capacidades que no presentan una interacción directa con el usuario final, como servicios REST, procesamiento automático, almacenamiento local e integraciones externas. Finalmente, se definieron Spike Stories para aquellas funcionalidades que requieren reducir incertidumbre técnica antes de su implementación.

Cada User Story y Technical Story mantiene el formato Story ID, User, Priority y Epic. La descripción sigue la estructura Como, quiero, para y los criterios de aceptación utilizan Given, When y Then mediante sus equivalentes Dado, Cuando y Entonces.

#### Epics identificadas

| Epic ID | Nombre | Descripción breve |
| --- | --- | --- |
| EPIC-01 | Autenticación y Vinculación de Cuentas | Gestiona las cuentas del familiar y adulto mayor, su acceso, verificación y relación de cuidado. |
| EPIC-02 | Gestión de Medicamentos y Tratamientos | Permite registrar medicamentos y definir la pauta que determina dosis, frecuencia, horarios e instrucciones. |
| EPIC-03 | Recordatorios y Confirmación de Tomas | Gestiona la agenda de tomas, recordatorios, ventanas de confirmación y registro de cumplimiento. |
| EPIC-04 | Monitoreo, Alertas y Seguimiento Familiar | Permite al familiar conocer el estado de las tomas, recibir alertas relevantes y registrar acciones de seguimiento. |
| EPIC-05 | Analítica de Adherencia y Patrones | Consolida el historial de tomas, calcula adherencia e identifica tendencias recurrentes. |
| EPIC-06 | Accesibilidad y Preferencias | Permite adaptar la experiencia a las necesidades del usuario y configurar determinadas preferencias de interacción. |
| EPIC-07 | Inventario y Reposición | Permite controlar la disponibilidad de medicamentos y registrar su reposición. |
| EPIC-08 | Planes y Suscripción | Gestiona el plan asociado al familiar y las funcionalidades disponibles según la suscripción. |
| EPIC-09 | Landing Page y Captación | Presenta Tata, su propuesta de valor, funcionalidades, planes y medios para continuar con el producto. |

#### User Stories

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-01</td><td>Adulto mayor</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Ingreso simplificado a la aplicación</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero ingresar a la aplicación mediante un PIN corto, para acceder sin recordar una contraseña compleja.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el adulto mayor tiene un perfil habilitado y todavía no cuenta con un PIN, cuando registra cuatro dígitos válidos, entonces el sistema guarda su credencial de acceso.<br>
2. Dado que el adulto mayor posee un PIN registrado, cuando ingresa el valor correcto, entonces el sistema inicia su sesión.<br>
3. Dado que se producen intentos incorrectos consecutivos, cuando se alcanza el límite configurado, entonces el sistema restringe temporalmente nuevos intentos.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-02</td><td>Familiar</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Vinculación con la cuenta del adulto mayor</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero vincular mi cuenta con la de un adulto mayor mediante un código, para realizar su seguimiento desde mi cuenta.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un adulto mayor registrado, cuando se solicita una vinculación, entonces el sistema genera un código temporal asociado a su perfil.<br>
2. Dado que el familiar ingresa un código vigente, cuando el adulto mayor acepta la vinculación, entonces el sistema registra la relación de cuidado.<br>
3. Dado que el código ha expirado o ya fue utilizado, cuando se intenta utilizar nuevamente, entonces el sistema rechaza la vinculación.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-03</td><td>Familiar</td><td>Alta</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Registro de un nuevo medicamento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero registrar un medicamento del adulto mayor, para incorporarlo a su tratamiento.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el familiar se encuentra vinculado al adulto mayor, cuando registra los datos obligatorios de un medicamento, entonces el sistema almacena el medicamento asociado al adulto.<br>
2. Dado que falta información obligatoria, cuando el familiar intenta registrar el medicamento, entonces el sistema rechaza la operación.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-04</td><td>Familiar</td><td>Media</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Edición y desactivación de un medicamento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero modificar o desactivar un medicamento registrado, para mantener actualizado el tratamiento sin perder su historial.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un medicamento activo, cuando el familiar modifica sus datos, entonces el sistema conserva la nueva información para las programaciones futuras.<br>
2. Dado que existe un medicamento activo, cuando el familiar lo desactiva, entonces no se generan nuevas tomas y se conserva el historial previo.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-05</td><td>Adulto mayor</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Recordatorio de toma de medicamento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero recibir un recordatorio cuando corresponde una toma, para disminuir la posibilidad de olvidarla.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe una toma programada, cuando se alcanza su horario, entonces el sistema genera el recordatorio correspondiente.<br>
2. Dado que la toma ya fue confirmada antes de la ejecución del recordatorio, cuando llega el horario programado, entonces el sistema evita generar un recordatorio innecesario.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-06</td><td>Adulto mayor</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Confirmación accesible de una toma</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero confirmar una toma mediante una acción sencilla por toque o por voz, para registrar su realización sin escribir información.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe una toma pendiente, cuando el adulto mayor confirma mediante interacción táctil, entonces el sistema registra la toma como confirmada.<br>
2. Dado que existe una toma pendiente, cuando una confirmación de voz es reconocida y validada, entonces el sistema registra la toma como confirmada.<br>
3. Dado que la toma ya fue confirmada, cuando se intenta confirmarla nuevamente, entonces el sistema evita crear un segundo registro.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-07</td><td>Familiar</td><td>Alta</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Alerta ante una toma no confirmada</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero recibir una alerta cuando una toma permanece sin confirmar o es registrada como omitida, para intervenir cuando sea necesario.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que una toma supera el periodo de confirmación establecido, cuando el sistema detecta la falta de respuesta, entonces genera una alerta asociada al adulto mayor.<br>
2. Dado que una toma es registrada como omitida, cuando existe un familiar vinculado con notificaciones habilitadas, entonces el sistema solicita el envío de la alerta correspondiente.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-08</td><td>Familiar</td><td>Media</td><td>EPIC-05</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Resumen semanal de adherencia</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero consultar un resumen semanal de adherencia, para comprender el nivel general de cumplimiento del tratamiento.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existen tomas programadas durante el periodo, cuando el familiar consulta el resumen semanal, entonces el sistema calcula las tomas confirmadas, tardías y omitidas.<br>
2. Dado que no existen tomas durante el periodo, cuando se solicita el resumen, entonces el sistema informa que no existen datos suficientes para calcular adherencia.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-09</td><td>Familiar</td><td>Media</td><td>EPIC-05</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Alerta de patrón de olvido recurrente</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero conocer cuando se detecta un patrón recurrente de omisiones, para revisar los recordatorios y realizar un seguimiento más oportuno.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el historial cumple el criterio configurado de recurrencia, cuando el sistema analiza las tomas, entonces registra un patrón asociado al horario o medicamento correspondiente.<br>
2. Dado que existe un patrón identificado, cuando el familiar consulta sus insights, entonces el sistema presenta la información que sustenta el hallazgo.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-10</td><td>Familiar</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Registro de cuenta del familiar</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero crear una cuenta en Tata, para administrar el seguimiento de un adulto mayor.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el familiar proporciona los datos requeridos, cuando confirma el registro, entonces el sistema crea una cuenta pendiente de verificación.<br>
2. Dado que el correo ya pertenece a una cuenta existente, cuando se intenta registrar nuevamente, entonces el sistema evita crear una cuenta duplicada.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-11</td><td>Familiar</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Verificación del correo del familiar</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero verificar mi correo, para habilitar mi cuenta y continuar con el proceso de vinculación.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe una cuenta pendiente, cuando el familiar utiliza una verificación vigente, entonces el sistema registra el correo como verificado.<br>
2. Dado que la verificación ha expirado, cuando se intenta utilizar, entonces el sistema rechaza la operación y permite solicitar una nueva.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-12</td><td>Familiar</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Registro del perfil del adulto mayor</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero registrar los datos básicos del adulto mayor, para preparar su perfil de cuidado dentro de Tata.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el familiar posee una cuenta habilitada, cuando registra los datos requeridos del adulto mayor, entonces el sistema crea su perfil.<br>
2. Dado que se proporciona un contacto de emergencia válido, cuando se completa el perfil, entonces el sistema lo asocia al adulto mayor.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-13</td><td>Adulto mayor</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consentimiento para establecer el vínculo de cuidado</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero aceptar la relación de cuidado con un familiar, para autorizar el acceso a la información necesaria para mi seguimiento.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe una solicitud de vinculación vigente, cuando el adulto mayor registra su aceptación, entonces el sistema almacena el consentimiento asociado.<br>
2. Dado que no existe consentimiento registrado, cuando el familiar intenta acceder al seguimiento del adulto, entonces el sistema mantiene restringido dicho acceso.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-14</td><td>Familiar</td><td>Alta</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Creación de un tratamiento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero crear un tratamiento para el adulto mayor, para agrupar los medicamentos y pautas que debe seguir.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un vínculo activo, cuando el familiar crea un tratamiento, entonces el sistema lo asocia al adulto mayor.<br>
2. Dado que el tratamiento aún no contiene una pauta completa, cuando se crea, entonces permanece inactivo hasta completar su configuración.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-15</td><td>Familiar</td><td>Alta</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Definición de dosis y frecuencia</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero definir la dosis y frecuencia de un medicamento, para representar correctamente su pauta de administración.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un medicamento dentro de un tratamiento, cuando se registra una dosis y frecuencia válidas, entonces el sistema conserva la pauta.<br>
2. Dado que la información proporcionada es incompleta, cuando se intenta guardar la pauta, entonces el sistema rechaza la configuración.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-16</td><td>Familiar</td><td>Alta</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Configuración de horarios e instrucciones</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero definir los horarios e instrucciones de un medicamento, para que cada toma contenga la información necesaria.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe una pauta registrada, cuando el familiar añade uno o más horarios, entonces el sistema los asocia al medicamento.<br>
2. Dado que se registran instrucciones complementarias, cuando se genera una toma, entonces estas permanecen asociadas a la programación correspondiente.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-17</td><td>Familiar</td><td>Alta</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Configuración de recordatorios</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero configurar los recordatorios de un tratamiento, para establecer cómo se avisará al adulto mayor antes de una toma.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un tratamiento configurado, cuando el familiar habilita sus recordatorios, entonces el sistema registra la configuración correspondiente.<br>
2. Dado que los recordatorios son modificados, cuando existen tomas futuras, entonces la nueva configuración se aplica a las programaciones pendientes.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-18</td><td>Familiar</td><td>Alta</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Activación y pausa de un tratamiento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero activar o pausar un tratamiento, para controlar cuándo debe generar nuevas tomas.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que un tratamiento contiene la información obligatoria, cuando el familiar lo activa, entonces el sistema permite generar sus tomas futuras.<br>
2. Dado que el tratamiento está activo, cuando el familiar lo pausa, entonces el sistema deja de generar nuevas tomas sin eliminar el historial existente.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-19</td><td>Familiar</td><td>Media</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta del detalle de un tratamiento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero consultar la pauta completa de un tratamiento, para verificar la configuración vigente del adulto mayor.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un tratamiento registrado, cuando el familiar consulta su detalle, entonces el sistema proporciona medicamentos, dosis, frecuencia, horarios, instrucciones y estado.<br>
2. Dado que el tratamiento no pertenece a un adulto mayor vinculado al familiar, cuando se intenta consultarlo, entonces el sistema rechaza el acceso.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-20</td><td>Adulto mayor</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta de la próxima toma</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero conocer cuál es mi próxima toma, para saber qué medicamento debo tomar y cuándo.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existen tomas futuras, cuando el adulto mayor consulta su próxima toma, entonces el sistema devuelve la más cercana según la programación.<br>
2. Dado que no existen tomas pendientes, cuando se realiza la consulta, entonces el sistema informa que no hay una próxima toma programada.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-21</td><td>Adulto mayor</td><td>Media</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta del detalle de una toma</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero consultar los datos de una toma, para recordar la dosis y las instrucciones asociadas.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe una toma programada, cuando se consulta su detalle, entonces el sistema proporciona medicamento, dosis, horario e instrucciones disponibles.<br>
2. Dado que la toma ya posee un estado, cuando se consulta, entonces el sistema informa si está pendiente, confirmada, tardía u omitida.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-22</td><td>Adulto mayor</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Recordatorio reforzado por falta de confirmación</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero recibir un nuevo recordatorio cuando una toma continúa pendiente, para tener otra oportunidad de recordar la medicación.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el primer recordatorio fue enviado y la toma continúa pendiente, cuando se alcanza el intervalo configurado, entonces el sistema genera un recordatorio reforzado.<br>
2. Dado que la toma ya fue confirmada, cuando llega el momento del refuerzo, entonces el sistema no genera otro recordatorio.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-23</td><td>Adulto mayor</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Confirmación dentro del periodo de tolerancia</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero poder confirmar una toma durante el periodo de tolerancia, para registrar correctamente una toma realizada con retraso.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que la hora programada ya pasó y la tolerancia continúa vigente, cuando se registra la confirmación, entonces el sistema clasifica la toma según el retraso correspondiente.<br>
2. Dado que el periodo permitido terminó y la toma fue registrada como omitida, cuando se intenta una confirmación posterior, entonces el sistema no reemplaza automáticamente la omisión.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-24</td><td>Adulto mayor</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta de agenda diaria de tomas</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero consultar las tomas programadas para el día, para conocer mi rutina de medicación.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existen tomas en la fecha consultada, cuando el adulto mayor solicita su agenda, entonces el sistema devuelve las tomas ordenadas cronológicamente.<br>
2. Dado que algunas tomas ya poseen un resultado, cuando se consulta la agenda, entonces cada toma conserva su estado correspondiente.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-25</td><td>Familiar</td><td>Alta</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta del estado reciente del adulto mayor</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero consultar el estado reciente de las tomas del adulto mayor, para conocer su situación sin tener que llamarlo constantemente.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un vínculo de cuidado activo, cuando el familiar consulta el estado del adulto, entonces el sistema proporciona la próxima toma y los últimos resultados registrados.<br>
2. Dado que existe una alerta activa, cuando se consulta el estado, entonces el sistema incluye la situación pendiente de atención.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-26</td><td>Familiar</td><td>Alta</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta del historial reciente de tomas</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero revisar las tomas recientes del adulto mayor, para identificar confirmaciones, retrasos u omisiones.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existen tomas registradas, cuando el familiar consulta el historial reciente, entonces el sistema devuelve las tomas con fecha, medicamento y estado.<br>
2. Dado que no existen registros dentro del periodo solicitado, cuando se realiza la consulta, entonces el sistema informa la ausencia de resultados.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-27</td><td>Familiar</td><td>Alta</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta del detalle de una alerta</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero consultar el detalle de una alerta, para comprender qué toma requiere mi atención.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe una alerta asociada a una toma, cuando el familiar consulta su detalle, entonces el sistema proporciona medicamento, horario, estado y motivo de la alerta.<br>
2. Dado que la alerta presenta acciones de seguimiento registradas, cuando se consulta nuevamente, entonces el sistema conserva la información correspondiente.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-28</td><td>Familiar</td><td>Media</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Configuración de preferencias de notificación</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero seleccionar qué avisos deseo recibir, para mantener un seguimiento útil sin recibir notificaciones innecesarias.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el familiar posee un vínculo activo, cuando modifica las categorías de notificación permitidas, entonces el sistema guarda sus preferencias.<br>
2. Dado que ocurre un evento no habilitado por el familiar y no corresponde a una alerta crítica, cuando se evalúa el envío, entonces el sistema respeta la preferencia configurada.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-29</td><td>Familiar</td><td>Media</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Contacto con el adulto mayor ante una alerta</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero utilizar el contacto registrado del adulto mayor cuando existe una alerta, para comunicarme con él y verificar la situación.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un contacto disponible, cuando el familiar decide comunicarse ante una alerta, entonces el sistema proporciona el canal de contacto correspondiente.<br>
2. Dado que no existe información de contacto válida, cuando se solicita la acción, entonces el sistema informa que el contacto no se encuentra disponible.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-30</td><td>Familiar</td><td>Baja</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Registro de una nota de seguimiento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero registrar una nota sobre una intervención, para conservar información relevante sobre el seguimiento realizado.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un vínculo activo, cuando el familiar registra una nota válida, entonces el sistema la almacena con la fecha y el usuario responsable.<br>
2. Dado que existe una nota registrada, cuando se consulta el seguimiento correspondiente, entonces la nota permanece disponible.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-31</td><td>Familiar</td><td>Media</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Actualización del seguimiento de una alerta</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero registrar que una alerta fue atendida, para diferenciar las situaciones resueltas de aquellas que todavía requieren intervención.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe una alerta abierta, cuando el familiar registra una intervención, entonces el sistema actualiza su seguimiento.<br>
2. Dado que la situación se considera atendida, cuando el familiar registra su cierre, entonces la alerta deja de aparecer como pendiente sin eliminar su historial.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-32</td><td>Familiar</td><td>Media</td><td>EPIC-05</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta del historial de adherencia</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero consultar la adherencia de distintos periodos, para observar cómo evoluciona el cumplimiento del tratamiento.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe historial suficiente, cuando el familiar selecciona un periodo válido, entonces el sistema calcula los indicadores correspondientes.<br>
2. Dado que se consultan periodos diferentes, cuando existen registros para ambos, entonces cada resultado se calcula utilizando únicamente las tomas de su periodo.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-33</td><td>Familiar</td><td>Media</td><td>EPIC-05</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Identificación de tomas tardías y omitidas</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero distinguir las tomas tardías y omitidas dentro del historial, para comprender mejor dónde aparecen dificultades de adherencia.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que una toma se confirma después del horario programado pero dentro del periodo permitido, cuando se procesa su resultado, entonces el sistema la clasifica como tardía.<br>
2. Dado que una toma termina el periodo permitido sin confirmación, cuando se procesa su estado, entonces el sistema la clasifica como omitida.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-34</td><td>Familiar</td><td>Media</td><td>EPIC-05</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Recomendaciones a partir de patrones de adherencia</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero recibir recomendaciones orientativas a partir de patrones de adherencia, para mejorar la forma en que realizo el seguimiento.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un patrón con evidencia suficiente, cuando el sistema genera una recomendación, entonces esta se relaciona con recordatorios, horarios o seguimiento y no modifica indicaciones médicas.<br>
2. Dado que no existe evidencia suficiente, cuando se ejecuta el análisis, entonces el sistema evita presentar una recomendación concluyente.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-35</td><td>Adulto mayor</td><td>Media</td><td>EPIC-06</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Ajuste del tamaño de texto</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero aumentar el tamaño del texto, para leer la información con mayor facilidad.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el adulto mayor modifica el tamaño de texto permitido, cuando guarda la preferencia, entonces el sistema conserva el valor seleccionado.<br>
2. Dado que existe una preferencia guardada, cuando el usuario vuelve a utilizar la aplicación, entonces el sistema aplica dicha configuración.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-36</td><td>Adulto mayor</td><td>Media</td><td>EPIC-06</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Activación de mayor contraste</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero utilizar una configuración de mayor contraste, para distinguir mejor la información presentada.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que la configuración de contraste está disponible, cuando el adulto mayor la activa, entonces el sistema conserva la preferencia.<br>
2. Dado que la preferencia se encuentra activa, cuando el usuario inicia una nueva sesión, entonces el sistema mantiene la configuración.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-37</td><td>Adulto mayor</td><td>Baja</td><td>EPIC-06</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Reducción de movimiento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero reducir animaciones y movimientos no esenciales, para utilizar Tata con menos distracciones visuales.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el usuario habilita la reducción de movimiento, cuando el sistema presenta transiciones no esenciales, entonces utiliza una alternativa reducida.<br>
2. Dado que la preferencia fue guardada, cuando el usuario vuelve a ingresar, entonces el sistema mantiene la configuración seleccionada.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-38</td><td>Adulto mayor</td><td>Media</td><td>EPIC-06</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Activación de ayuda de lectura</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como adulto mayor, quiero disponer de ayuda para comprender la información relevante de mis tomas, para reducir dificultades de lectura.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que la ayuda de lectura está habilitada, cuando existe contenido compatible, entonces el sistema proporciona el apoyo correspondiente.<br>
2. Dado que la ayuda se encuentra deshabilitada, cuando se consulta la misma información, entonces el sistema mantiene el comportamiento estándar.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-39</td><td>Familiar</td><td>Media</td><td>EPIC-06</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Configuración de horario de silencio y canales</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero definir horarios de silencio y canales de aviso, para adaptar las notificaciones no críticas a mi disponibilidad.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el familiar configura un horario de silencio válido, cuando se genera un aviso no crítico dentro de dicho periodo, entonces el sistema respeta la configuración.<br>
2. Dado que el familiar habilita o deshabilita un canal disponible, cuando se genera una notificación compatible, entonces el sistema utiliza únicamente los canales permitidos.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-40</td><td>Familiar</td><td>Media</td><td>EPIC-07</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Registro de inventario inicial</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero registrar la cantidad disponible de un medicamento, para comenzar a controlar su stock.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un medicamento activo, cuando el familiar registra una cantidad inicial válida, entonces el sistema crea su inventario.<br>
2. Dado que se intenta registrar una cantidad inválida, cuando se procesa la operación, entonces el sistema rechaza el valor.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-41</td><td>Familiar</td><td>Media</td><td>EPIC-07</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta de stock restante</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero conocer el stock restante de un medicamento, para estimar cuándo será necesario reponerlo.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un inventario registrado, cuando el familiar consulta el medicamento, entonces el sistema proporciona la cantidad restante calculada.<br>
2. Dado que existe una pauta activa, cuando se consulta el stock, entonces el sistema puede estimar los días de disponibilidad a partir de la información registrada.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-42</td><td>Familiar</td><td>Alta</td><td>EPIC-07</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Aviso de stock bajo</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero recibir un aviso cuando un medicamento se aproxima al umbral de reposición, para evitar interrupciones por falta de stock.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el stock alcanza o queda por debajo del umbral configurado, cuando el sistema recalcula el inventario, entonces genera un aviso de reposición.<br>
2. Dado que el stock vuelve a superar el umbral después de una reposición, cuando se recalcula el inventario, entonces el sistema deja de considerarlo bajo.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-43</td><td>Familiar</td><td>Media</td><td>EPIC-07</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Registro de reposición de medicamento</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero registrar una reposición y la cantidad incorporada, para actualizar el inventario disponible.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un medicamento con inventario, cuando el familiar registra una reposición válida, entonces el sistema incrementa el stock disponible.<br>
2. Dado que la reposición incluye información de un nuevo lote, cuando se confirma el registro, entonces el sistema conserva dicha información junto con el movimiento.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-44</td><td>Familiar</td><td>Baja</td><td>EPIC-08</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta del plan actual</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero consultar el plan asociado a mi cuenta, para conocer las funcionalidades disponibles en Tata.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que la cuenta posee un plan asociado, cuando el familiar consulta su suscripción, entonces el sistema proporciona el plan y su estado.<br>
2. Dado que una funcionalidad depende del plan contratado, cuando se consulta la suscripción, entonces el sistema informa si dicha capacidad se encuentra disponible.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-45</td><td>Familiar</td><td>Media</td><td>EPIC-08</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Activación o cambio de suscripción</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como familiar, quiero seleccionar o cambiar mi plan, para utilizar la modalidad de Tata que mejor se adapte a mis necesidades.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existen planes disponibles, cuando el familiar selecciona uno válido, entonces el sistema registra la suscripción asociada a su cuenta.<br>
2. Dado que la suscripción cambia de plan, cuando la operación es confirmada, entonces el sistema actualiza las capacidades asociadas.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-46</td><td>Visitante</td><td>Alta</td><td>EPIC-09</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta de la propuesta de valor de Tata</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como visitante, quiero conocer el problema que aborda Tata y sus principales beneficios, para evaluar si la solución es relevante para mi familia.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el visitante accede al Landing Page, cuando se carga el contenido principal, entonces se presenta la propuesta de valor de Tata.<br>
2. Dado que el visitante revisa la información del producto, cuando continúa explorando el contenido, entonces puede reconocer a qué segmentos está dirigida la solución.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-47</td><td>Visitante</td><td>Media</td><td>EPIC-09</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Consulta de funcionalidades principales</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como visitante, quiero conocer las principales funcionalidades de Tata, para comprender cómo facilita la adherencia y el seguimiento familiar.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el visitante consulta la información del producto, cuando revisa sus funcionalidades, entonces se presentan las capacidades principales de Tata.<br>
2. Dado que existen funcionalidades destinadas a diferentes segmentos, cuando son descritas, entonces el contenido diferencia las relacionadas con el adulto mayor y el familiar.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-48</td><td>Visitante</td><td>Media</td><td>EPIC-09</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Comparación de planes disponibles</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como visitante, quiero conocer las alternativas de suscripción de Tata, para comparar sus beneficios antes de registrarme.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existen planes disponibles, cuando el visitante consulta la información comercial, entonces se muestran sus principales diferencias.<br>
2. Dado que una funcionalidad pertenece únicamente a una modalidad específica, cuando se comparan los planes, entonces dicha diferencia queda identificada.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-49</td><td>Visitante</td><td>Alta</td><td>EPIC-09</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Continuación hacia registro o contacto</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como visitante, quiero disponer de una forma de continuar hacia el registro, descarga o contacto, para comenzar a utilizar Tata o solicitar más información.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el visitante decide continuar con Tata, cuando selecciona una alternativa disponible, entonces el sistema lo dirige al destino correspondiente.<br>
2. Dado que una alternativa externa no se encuentra disponible, cuando se intenta acceder a ella, entonces el sistema evita dirigir al visitante hacia un recurso inválido.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>US-50</td><td>Visitante</td><td>Alta</td><td>EPIC-09</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Acceso adaptable al Landing Page</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como visitante, quiero consultar el Landing Page desde distintos tamaños de pantalla, para acceder a la información sin perder contenido relevante.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que el visitante utiliza un dispositivo móvil o de escritorio, cuando accede al Landing Page, entonces el contenido permanece disponible y comprensible.<br>
2. Dado que el visitante navega mediante teclado o tecnologías de asistencia compatibles, cuando interactúa con elementos funcionales, entonces puede acceder a las acciones disponibles.
</td></tr>
</table>

#### Technical Stories

Las Technical Stories representan capacidades que soportan las funcionalidades del producto sin corresponder directamente a una interacción de los segmentos objetivo. Cuando una historia expone un servicio REST, los criterios consideran los principales escenarios de request y response.

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-01</td><td>Developer</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Servicio de autenticación mediante PIN</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero implementar la validación del PIN del adulto mayor, para autenticar sus solicitudes de manera controlada.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un request con una credencial válida, cuando se procesa la autenticación, entonces el servicio responde 200 y genera una sesión válida.<br>
2. Dado un request con una credencial incorrecta, cuando se procesa la autenticación, entonces el servicio responde 401 y no genera una sesión.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-02</td><td>Developer</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> API de vinculación de cuidado</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero implementar las operaciones necesarias para crear y validar una vinculación entre familiar y adulto mayor, para mantener la relación de cuidado.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un código vigente y un consentimiento válido, cuando se confirma la vinculación, entonces la API persiste la relación y responde con el recurso creado.<br>
2. Dado un código inválido o expirado, cuando se solicita la vinculación, entonces la API rechaza la operación sin crear la relación.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-03</td><td>Developer</td><td>Alta</td><td>EPIC-02</td></tr>
<tr><td colspan="4"><strong>Title:</strong> API de medicamentos y tratamientos</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero proporcionar operaciones REST para medicamentos y tratamientos, para persistir la configuración administrada desde la aplicación del familiar.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un request válido de creación, cuando se registra un medicamento o tratamiento, entonces la API persiste el recurso y responde 201.<br>
2. Dado un recurso existente, cuando se solicita su actualización o desactivación, entonces la API conserva el cambio y responde correctamente.<br>
3. Dado un identificador inexistente, cuando se intenta modificar el recurso, entonces la API responde 404.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-04</td><td>Developer</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> API de confirmación de tomas</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero implementar una operación que registre la confirmación de una toma, para actualizar su estado de forma idempotente.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un request válido para una toma pendiente, cuando se registra la confirmación, entonces la API actualiza su estado y responde 200.<br>
2. Dado que la toma ya posee una confirmación, cuando se recibe nuevamente la misma operación, entonces la API evita crear un registro duplicado.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-05</td><td>Developer</td><td>Alta</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Proceso automático de tomas sin confirmar</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero ejecutar un proceso que evalúe las tomas pendientes, para identificar vencimientos, registrar omisiones y generar los eventos correspondientes.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que una toma supera el periodo permitido sin confirmación, cuando el proceso automático la evalúa, entonces actualiza su estado según las reglas vigentes.<br>
2. Dado que la misma toma ya fue procesada, cuando el proceso vuelve a ejecutarse, entonces no genera una segunda omisión ni una segunda transición equivalente.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-06</td><td>Developer</td><td>Alta</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Integración del servicio de notificaciones push</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero integrar un servicio de notificaciones push, para entregar recordatorios y alertas a los dispositivos registrados.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existe un dispositivo registrado y un evento notificable, cuando se solicita el envío, entonces la integración entrega la solicitud al proveedor configurado.<br>
2. Dado que el proveedor rechaza el envío o el dispositivo ya no es válido, cuando se procesa la respuesta, entonces el sistema registra el resultado sin interrumpir el proceso principal.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-07</td><td>Developer</td><td>Alta</td><td>EPIC-01</td></tr>
<tr><td colspan="4"><strong>Title:</strong> API de cuenta y sesión del familiar</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero implementar el registro, verificación e inicio de sesión del familiar, para proporcionar acceso autenticado a sus recursos.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un request de registro válido, cuando se procesa, entonces la API crea la cuenta pendiente de verificación.<br>
2. Dadas credenciales válidas de una cuenta habilitada, cuando se solicita iniciar sesión, entonces la API genera una sesión válida.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-08</td><td>Developer</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Servicio de generación de agenda de tomas</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero generar las tomas futuras a partir de los tratamientos activos, para mantener la agenda de medicación actualizada.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un tratamiento activo con una pauta válida, cuando se procesa la programación, entonces el servicio genera las tomas futuras correspondientes.<br>
2. Dado que una pauta cambia, cuando se regenera la programación, entonces se actualizan únicamente las tomas futuras que todavía no poseen un resultado definitivo.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-09</td><td>Developer</td><td>Alta</td><td>EPIC-04</td></tr>
<tr><td colspan="4"><strong>Title:</strong> API de resumen familiar e historial</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero proporcionar el estado reciente, historial y alertas del adulto mayor, para soportar las consultas de seguimiento del familiar.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un vínculo activo, cuando se consulta el resumen del adulto mayor, entonces la API responde con sus datos recientes autorizados.<br>
2. Dado que el solicitante no posee un vínculo válido, cuando intenta consultar dichos datos, entonces la API rechaza el acceso.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-10</td><td>Developer</td><td>Media</td><td>EPIC-05</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Servicio de cálculo de adherencia y detección de patrones</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero analizar el historial de tomas, para calcular indicadores e identificar patrones de adherencia.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un periodo con tomas registradas, cuando se ejecuta el cálculo, entonces el servicio obtiene indicadores a partir de confirmaciones, retrasos y omisiones.<br>
2. Dado que el historial cumple los criterios configurados de recurrencia, cuando se procesa el análisis, entonces el servicio registra el patrón identificado.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-11</td><td>Developer</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Integración de reconocimiento de voz</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero integrar el mecanismo seleccionado de reconocimiento de voz, para convertir una confirmación hablada en información utilizable por Tata.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un audio válido, cuando se procesa mediante la alternativa seleccionada, entonces la integración devuelve la transcripción y la información disponible sobre su reconocimiento.<br>
2. Dado que la entrada no puede reconocerse con suficiente confiabilidad, cuando finaliza el procesamiento, entonces el sistema no registra automáticamente una toma como confirmada.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-12</td><td>Developer</td><td>Media</td><td>EPIC-07</td></tr>
<tr><td colspan="4"><strong>Title:</strong> API de inventario y reposición</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero proporcionar operaciones de inventario y reposición, para mantener el stock asociado a cada medicamento.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado un medicamento válido, cuando se registra un inventario o una reposición, entonces la API persiste el movimiento y actualiza el stock.<br>
2. Dado que el stock alcanza el umbral configurado, cuando se recalcula la disponibilidad, entonces el servicio genera la condición de stock bajo.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-13</td><td>Developer</td><td>Alta</td><td>EPIC-03</td></tr>
<tr><td colspan="4"><strong>Title:</strong> Almacenamiento local y sincronización de información esencial</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero conservar localmente la información necesaria para la experiencia móvil y sincronizarla cuando exista conectividad, para mantener continuidad ante interrupciones temporales de red.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que la aplicación pierde conectividad después de haber sincronizado información esencial, cuando el usuario consulta dichos datos, entonces la aplicación puede recuperar la información local disponible.<br>
2. Dado que existen cambios pendientes y se restablece la conectividad, cuando se ejecuta la sincronización, entonces el sistema procesa los cambios evitando duplicados.
</td></tr>
</table>

<table>
<tr><th>Story ID</th><th>User</th><th>Priority</th><th>Epic</th></tr>
<tr><td>TS-14</td><td>Developer</td><td>Media</td><td>EPIC-08</td></tr>
<tr><td colspan="4"><strong>Title:</strong> API de planes y suscripciones</td></tr>
<tr><td colspan="4"><strong>Description</strong><br>Como developer, quiero gestionar planes y suscripciones mediante el backend, para determinar las capacidades disponibles para cada cuenta.</td></tr>
<tr><td colspan="4"><strong>Acceptance Criteria</strong><br>
1. Dado que existen planes configurados, cuando se consulta el catálogo, entonces la API responde con sus características vigentes.<br>
2. Dada una cuenta con una suscripción válida, cuando se consulta su estado, entonces la API proporciona el plan y las capacidades asociadas.
</td></tr>
</table>

#### Spike Stories

##### Spike 1: Investigación de reconocimiento de voz para confirmación de tomas

**Contexto**

La confirmación mediante voz busca reducir la necesidad de interacción táctil o escritura para el adulto mayor. El equipo necesita determinar qué alternativa proporciona una integración viable y un nivel de reconocimiento suficiente en español.

**Spike Story**

Como equipo de desarrollo, quiero investigar y prototipar alternativas de reconocimiento de voz, para seleccionar una opción viable para la confirmación de tomas.

**Criterios de Aceptación**

1. Dado que existen distintas alternativas de reconocimiento de voz, cuando se investigan al menos dos opciones, entonces el equipo documenta sus ventajas, restricciones, costos y requisitos de integración.
2. Dado que se selecciona una alternativa candidata, cuando se desarrolla un prototipo, entonces este procesa distintas frases de confirmación en español.
3. Dado que se completan las pruebas, cuando el equipo analiza sus resultados, entonces registra la alternativa recomendada y sus limitaciones.

**Timebox:** 8 horas.

##### Spike 2: Investigación de detección de patrones de olvido

**Contexto**

Tata busca identificar tendencias recurrentes dentro del historial de tomas. Antes de implementar esta capacidad es necesario determinar si un enfoque estadístico basado en reglas o una técnica de clasificación sencilla resulta adecuada para el alcance del proyecto.

**Spike Story**

Como equipo de desarrollo, quiero investigar y prototipar alternativas para detectar patrones de omisión, para seleccionar un enfoque comprensible y viable para Tata.

**Criterios de Aceptación**

1. Dado que existen distintas alternativas de análisis, cuando se comparan al menos un enfoque basado en reglas y otro basado en clasificación, entonces se documentan sus diferencias y complejidad.
2. Dado un conjunto de datos de prueba con confirmaciones y omisiones, cuando se ejecuta el prototipo, entonces este identifica los patrones conocidos incluidos en los datos.
3. Dado que se obtienen resultados, cuando se finaliza el análisis, entonces el equipo registra el enfoque recomendado y sus limitaciones.

**Timebox:** 8 horas.

##### Spike 3: Investigación de recordatorios y ejecución en segundo plano

**Contexto**

Los recordatorios constituyen una capacidad central de Tata y deben continuar funcionando bajo las restricciones propias de los sistemas operativos móviles. El equipo necesita evaluar cómo manejar programaciones y notificaciones cuando la aplicación no se encuentra activa.

**Spike Story**

Como equipo de desarrollo, quiero investigar los mecanismos disponibles para programar recordatorios y ejecutar tareas necesarias en segundo plano, para seleccionar una estrategia confiable para las aplicaciones móviles de Tata.

**Criterios de Aceptación**

1. Dado que Android y la alternativa multiplataforma presentan mecanismos distintos de ejecución en segundo plano, cuando se revisa su documentación, entonces se registran restricciones y alternativas aplicables.
2. Dado que se selecciona una estrategia candidata, cuando se realiza una prueba con la aplicación cerrada, entonces el equipo documenta el comportamiento observado.
3. Dado que finalizan las pruebas, cuando se comparan los resultados, entonces se registra la estrategia recomendada para el proyecto.

**Timebox:** 8 horas.

### 2.4.2. Impact Mapping

El Impact Mapping permitió relacionar los objetivos de negocio de Tata con los cambios esperados en el comportamiento de sus segmentos objetivo. Para ello se utilizaron los User Persona definidos previamente, identificando los impactos que pueden contribuir al cumplimiento de cada objetivo, los entregables necesarios para producir dichos impactos y las User Stories relacionadas.

#### Impact Mapping: Doña Carmen Rodríguez

El primer Impact Map corresponde al segmento de adultos mayores y utiliza a Doña Carmen Rodríguez como User Persona. El objetivo se orienta a reducir las tomas que permanecen sin confirmar mediante recordatorios, consulta de la agenda, mecanismos accesibles de confirmación y configuraciones que faciliten el uso de la aplicación.

![Impact Mapping de Doña Carmen Rodríguez](assets/impact-mapping-dona-carmen-rodriguez.png)

*Figura. Impact Mapping correspondiente al User Persona Doña Carmen Rodríguez.*

El mapa muestra que el cumplimiento del objetivo no depende de una sola funcionalidad. Los recordatorios buscan disminuir los olvidos, mientras que la agenda permite anticipar las próximas tomas. La confirmación accesible facilita registrar la acción realizada y las configuraciones de accesibilidad reducen las barreras de interacción que podrían dificultar el uso autónomo de Tata.

#### Impact Mapping: Diego Dani Mendoza

El segundo Impact Map corresponde al segmento de familiares o cuidadores y utiliza a Diego Dani Mendoza como User Persona. En este caso, el objetivo se concentra en incrementar el uso del seguimiento remoto y disminuir la dependencia de verificaciones manuales constantes.

![Impact Mapping de Diego Dani Mendoza](assets/impact-mapping-diego-dani-mendoza.png)

*Figura. Impact Mapping correspondiente al User Persona Diego Dani Mendoza.*

En este mapa, los impactos se concentran en reducir la incertidumbre del familiar durante el seguimiento remoto. El resumen y el historial permiten consultar información sin depender exclusivamente de llamadas, mientras que las alertas facilitan identificar situaciones que requieren atención. La analítica complementa este seguimiento mediante la identificación de retrasos, omisiones y patrones recurrentes que pueden orientar futuras acciones.

### 2.4.3. Product Backlog

El Product Backlog de Tata organiza los requisitos funcionales y técnicos identificados para el producto. La prioridad se estableció considerando primero el valor que cada funcionalidad proporciona a los segmentos objetivo y no únicamente el orden técnico requerido para su implementación.

Las estimaciones utilizan Story Points de 1, 2, 3, 5 y 8. La columna Sprint representa una asignación inicial que podrá revisarse posteriormente durante los Sprint Planning según la capacidad del equipo, los resultados de las iteraciones previas y las dependencias encontradas durante el desarrollo.

Las historias correspondientes al Landing Page se incluyen desde el Sprint 1. Las Technical Stories y Spike Stories se mantienen dentro del mismo Product Backlog porque representan trabajo necesario para habilitar funcionalidades del producto o reducir incertidumbre técnica.

| # Orden | Story ID | Título | Epic | Story Points | Sprint |
| ---: | --- | --- | --- | ---: | --- |
| 1 | US-05 | Recordatorio de toma de medicamento | EPIC-03 | 3 | Sprint 1 |
| 2 | US-06 | Confirmación accesible de una toma | EPIC-03 | 5 | Sprint 2 |
| 3 | US-03 | Registro de un nuevo medicamento | EPIC-02 | 5 | Sprint 1 |
| 4 | US-02 | Vinculación con la cuenta del adulto mayor | EPIC-01 | 5 | Sprint 1 |
| 5 | US-07 | Alerta ante una toma no confirmada | EPIC-04 | 5 | Sprint 2 |
| 6 | US-25 | Consulta del estado reciente del adulto mayor | EPIC-04 | 3 | Sprint 2 |
| 7 | US-14 | Creación de un tratamiento | EPIC-02 | 3 | Sprint 1 |
| 8 | US-15 | Definición de dosis y frecuencia | EPIC-02 | 3 | Sprint 1 |
| 9 | US-16 | Configuración de horarios e instrucciones | EPIC-02 | 3 | Sprint 1 |
| 10 | US-17 | Configuración de recordatorios | EPIC-02 | 3 | Sprint 1 |
| 11 | US-20 | Consulta de la próxima toma | EPIC-03 | 2 | Sprint 1 |
| 12 | US-24 | Consulta de agenda diaria de tomas | EPIC-03 | 3 | Sprint 2 |
| 13 | US-26 | Consulta del historial reciente de tomas | EPIC-04 | 3 | Sprint 2 |
| 14 | US-08 | Resumen semanal de adherencia | EPIC-05 | 3 | Sprint 3 |
| 15 | US-27 | Consulta del detalle de una alerta | EPIC-04 | 2 | Sprint 2 |
| 16 | US-22 | Recordatorio reforzado por falta de confirmación | EPIC-03 | 3 | Sprint 2 |
| 17 | US-23 | Confirmación dentro del periodo de tolerancia | EPIC-03 | 3 | Sprint 2 |
| 18 | US-18 | Activación y pausa de un tratamiento | EPIC-02 | 3 | Sprint 2 |
| 19 | US-04 | Edición y desactivación de un medicamento | EPIC-02 | 3 | Sprint 2 |
| 20 | US-21 | Consulta del detalle de una toma | EPIC-03 | 2 | Sprint 2 |
| 21 | US-19 | Consulta del detalle de un tratamiento | EPIC-02 | 2 | Sprint 2 |
| 22 | US-09 | Alerta de patrón de olvido recurrente | EPIC-05 | 5 | Sprint 3 |
| 23 | US-32 | Consulta del historial de adherencia | EPIC-05 | 3 | Sprint 3 |
| 24 | US-33 | Identificación de tomas tardías y omitidas | EPIC-05 | 3 | Sprint 3 |
| 25 | US-34 | Recomendaciones a partir de patrones | EPIC-05 | 5 | Sprint 3 |
| 26 | US-29 | Contacto con el adulto mayor ante una alerta | EPIC-04 | 2 | Sprint 2 |
| 27 | US-31 | Actualización del seguimiento de una alerta | EPIC-04 | 3 | Sprint 3 |
| 28 | US-28 | Configuración de preferencias de notificación | EPIC-04 | 3 | Sprint 3 |
| 29 | US-35 | Ajuste del tamaño de texto | EPIC-06 | 2 | Sprint 2 |
| 30 | US-36 | Activación de mayor contraste | EPIC-06 | 2 | Sprint 2 |
| 31 | US-38 | Activación de ayuda de lectura | EPIC-06 | 3 | Sprint 3 |
| 32 | US-39 | Configuración de horario de silencio y canales | EPIC-06 | 3 | Sprint 3 |
| 33 | US-37 | Reducción de movimiento | EPIC-06 | 2 | Sprint 3 |
| 34 | US-42 | Aviso de stock bajo | EPIC-07 | 3 | Sprint 4 |
| 35 | US-41 | Consulta de stock restante | EPIC-07 | 2 | Sprint 4 |
| 36 | US-40 | Registro de inventario inicial | EPIC-07 | 3 | Sprint 4 |
| 37 | US-43 | Registro de reposición de medicamento | EPIC-07 | 3 | Sprint 4 |
| 38 | US-46 | Consulta de la propuesta de valor de Tata | EPIC-09 | 2 | Sprint 1 |
| 39 | US-47 | Consulta de funcionalidades principales | EPIC-09 | 2 | Sprint 1 |
| 40 | US-49 | Continuación hacia registro o contacto | EPIC-09 | 2 | Sprint 1 |
| 41 | US-50 | Acceso adaptable al Landing Page | EPIC-09 | 3 | Sprint 1 |
| 42 | US-48 | Comparación de planes disponibles | EPIC-09 | 2 | Sprint 1 |
| 43 | US-10 | Registro de cuenta del familiar | EPIC-01 | 3 | Sprint 1 |
| 44 | US-11 | Verificación del correo del familiar | EPIC-01 | 2 | Sprint 1 |
| 45 | US-01 | Ingreso simplificado a la aplicación | EPIC-01 | 3 | Sprint 1 |
| 46 | US-12 | Registro del perfil del adulto mayor | EPIC-01 | 3 | Sprint 1 |
| 47 | US-13 | Consentimiento para establecer el vínculo | EPIC-01 | 3 | Sprint 1 |
| 48 | US-44 | Consulta del plan actual | EPIC-08 | 2 | Sprint 4 |
| 49 | US-45 | Activación o cambio de suscripción | EPIC-08 | 5 | Sprint 4 |
| 50 | US-30 | Registro de una nota de seguimiento | EPIC-04 | 2 | Sprint 4 |
| 51 | TS-03 | API de medicamentos y tratamientos | EPIC-02 | 5 | Sprint 1 |
| 52 | TS-08 | Servicio de generación de agenda de tomas | EPIC-03 | 5 | Sprint 1 |
| 53 | TS-04 | API de confirmación de tomas | EPIC-03 | 5 | Sprint 2 |
| 54 | TS-02 | API de vinculación de cuidado | EPIC-01 | 5 | Sprint 1 |
| 55 | TS-09 | API de resumen familiar e historial | EPIC-04 | 5 | Sprint 2 |
| 56 | TS-05 | Proceso automático de tomas sin confirmar | EPIC-04 | 5 | Sprint 2 |
| 57 | TS-06 | Integración del servicio de notificaciones push | EPIC-04 | 5 | Sprint 2 |
| 58 | TS-11 | Integración de reconocimiento de voz | EPIC-03 | 5 | Sprint 2 |
| 59 | TS-13 | Almacenamiento local y sincronización | EPIC-03 | 8 | Sprint 2 |
| 60 | TS-10 | Servicio de cálculo de adherencia y patrones | EPIC-05 | 8 | Sprint 3 |
| 61 | TS-07 | API de cuenta y sesión del familiar | EPIC-01 | 5 | Sprint 1 |
| 62 | TS-01 | Servicio de autenticación mediante PIN | EPIC-01 | 3 | Sprint 1 |
| 63 | TS-12 | API de inventario y reposición | EPIC-07 | 5 | Sprint 4 |
| 64 | TS-14 | API de planes y suscripciones | EPIC-08 | 5 | Sprint 4 |
| 65 | SP-01 | Investigación de reconocimiento de voz | EPIC-03 | 3 | Sprint 1 |
| 66 | SP-03 | Investigación de ejecución en segundo plano | EPIC-03 | 3 | Sprint 1 |
| 67 | SP-02 | Investigación de detección de patrones de olvido | EPIC-05 | 5 | Sprint 2 |

#### Evidencia del Product Backlog

![Product Backlog de Tata](assets/product-backlog-tata.png)

*Figura. Product Backlog de Tata.*

Enlace público al Product Backlog: https://trello.com/b/wuHmMypU/apps-moviles

### 2.5. Strategic-Level Domain-Driven Design

El Strategic-Level Domain-Driven Design se utilizó para organizar el dominio de Tata a partir de las responsabilidades, reglas y conceptos identificados durante las etapas anteriores del proyecto. El objetivo de esta etapa no es definir todavía componentes físicos de software, sino establecer límites conceptuales que permitan mantener modelos coherentes y reducir el acoplamiento entre distintas áreas del dominio.

Para ello, se profundizó el EventStorming desarrollado previamente, incorporando actores, comandos, políticas, modelos de lectura, sistemas externos y agregados. A partir de estos elementos se identificaron candidatos a Bounded Context, se analizaron los mensajes relevantes que atraviesan sus límites y se documentó la responsabilidad interna de cada contexto mediante Bounded Context Canvases.

Este análisis permite pasar de una representación general del comportamiento de Tata hacia una estructura estratégica del dominio que posteriormente servirá como base para el Context Mapping y las decisiones de arquitectura de software.

### 2.5.1. EventStorming

El EventStorming se utilizó para profundizar los procesos identificados previamente en el Big Picture EventStorming. Mientras el Big Picture permitió observar de forma global qué ocurre dentro del dominio de Tata, esta etapa incorporó mayor detalle sobre las acciones que originan los eventos, las reglas que reaccionan ante ellos y los conceptos responsables de mantener el estado y las reglas del negocio.

El modelado se desarrolló de manera progresiva. Inicialmente se organizaron los eventos de dominio según su secuencia temporal y se identificaron puntos problemáticos y eventos pivote. Posteriormente se incorporaron comandos y actores para representar qué acciones originan cada cambio dentro del dominio.

A medida que el modelo fue refinado, se añadieron políticas para representar comportamientos automáticos, modelos de lectura para identificar la información requerida antes de ejecutar determinadas acciones y sistemas externos que participan en los distintos procesos. Finalmente, los comandos y eventos relacionados se organizaron alrededor de agregados, lo que permitió comenzar a reconocer responsabilidades y límites conceptuales dentro del dominio.

![EventStorming de Tata](assets/eventstorming-tata.png)

*Figura. EventStorming del dominio de Tata.*

Enlace a la versión del EventStorming: [https://miro.com/app/board/uXjVHq5Jc9w=/](https://miro.com/app/board/uXjVHq5Jc9w=/)

#### Evolución del EventStorming

La construcción progresiva del EventStorming permitió aumentar el nivel de detalle sin perder la secuencia principal del dominio. Los primeros pasos estuvieron orientados a comprender el comportamiento y sus principales problemas, mientras que las etapas posteriores incorporaron los elementos necesarios para analizar las reglas y responsabilidades involucradas.

![Evolución del EventStorming](assets/eventstorming-evolucion1.png)

*Figura. Evolución del EventStorming de Tata Pain Points.*

![Evolución del EventStorming](assets/eventstorming-evolucion2.png)

*Figura. Evolución del EventStorming de Tata Commands.*

![Evolución del EventStorming](assets/eventstorming-evolucion3.png)

*Figura. Evolución del EventStorming de Tata Aggregates.*

#### 2.5.1.1. Candidate Context Discovery

A partir del EventStorming refinado se analizaron grupos de eventos, comandos, políticas y agregados que compartían un mismo lenguaje y conjunto de responsabilidades. El propósito fue identificar áreas del dominio que requieren mantener un modelo propio y cuyos conceptos pueden evolucionar de forma relativamente independiente.

La agrupación no se realizó únicamente por proximidad dentro del tablero. Se consideraron principalmente las responsabilidades asumidas por cada conjunto de elementos, las reglas que gobiernan su comportamiento y los cambios de significado que aparecen al pasar de un proceso a otro.

Por ejemplo, **Gestión del tratamiento** administra la definición del medicamento, dosis, frecuencia y horario, mientras que **Ejecución de tomas** administra cada instancia concreta generada a partir de esa configuración. Aunque ambos contextos trabajan con información relacionada, responden a preguntas diferentes dentro del dominio y poseen ciclos de vida distintos.

![Candidate Context Discovery](assets/candidate-context-discovery.png)

*Figura. Descubrimiento de candidatos a Bounded Context.*

Enlace a la version de Eventstorming Bounded Context: [https://miro.com/app/board/uXjVHq5Jc9w=/](https://miro.com/app/board/uXjVHq5Jc9w=/)

Como resultado se identificaron los siguientes candidatos:

| Candidate Context | Responsabilidad principal |
| --- | --- |
| Identidad y suscripción | Gestionar la existencia, acceso y habilitación de los usuarios |
| Vínculo de cuidado | Administrar la relación autorizada entre familiar y adulto mayor |
| Gestión del tratamiento | Definir medicamentos, dosis, horarios e instrucciones |
| Ejecución de tomas | Gestionar cada toma programada y su confirmación |
| Omisión y escalamiento | Administrar tomas no confirmadas, alertas y escalamiento |
| Seguimiento familiar | Presentar información y registrar las intervenciones del cuidador |
| Accesibilidad y preferencias | Adaptar la interacción y las preferencias del usuario |
| Analítica de adherencia | Calcular indicadores, patrones e insights de adherencia |
| Inventario y reposición | Mantener la disponibilidad y continuidad de los medicamentos |

Estos límites se consideran candidatos dentro de esta etapa y no implican que cada contexto deba implementarse posteriormente como un microservicio independiente.

#### 2.5.1.2. Domain Message Flows Modeling

El Domain Message Flows Modeling se utilizó para representar las interacciones que ocurren entre los actores, Bounded Contexts y sistemas externos que participan en los principales procesos de Tata. A diferencia del EventStorming, donde se estudia el comportamiento interno del dominio mediante eventos, comandos y políticas, en esta etapa el interés se centra en los mensajes que atraviesan los límites previamente identificados.

El modelado se desarrolló a partir de escenarios concretos del dominio. Cada escenario representa una situación relevante de uso y muestra la secuencia de mensajes intercambiados entre sus participantes. Los mensajes se clasificaron como **Commands**, cuando solicitan la ejecución de una acción; **Events**, cuando comunican un hecho que ya ocurrió; y **Queries**, cuando un participante requiere información para continuar con una decisión o proceso.

Para mantener los diagramas legibles, cada escenario fue modelado de manera independiente. Las relaciones representan dependencias conceptuales del dominio y no establecen todavía el mecanismo técnico mediante el cual se implementará la comunicación.

##### Registro y vinculación del adulto mayor

Este escenario representa el proceso mediante el cual un familiar o cuidador ingresa a Tata y establece una relación de cuidado con un adulto mayor. El flujo comienza con la creación y verificación de la cuenta, continúa con el registro del adulto mayor y finaliza cuando la vinculación es aceptada y confirmada.

En este proceso participan principalmente **Identidad y suscripción** y **Vínculo de cuidado**. El primero administra el estado de la cuenta, mientras que el segundo mantiene la relación autorizada entre ambos usuarios. El servicio de correo interviene como sistema externo durante la verificación de la cuenta.

![Domain Message Flow - Registro y vinculación](assets/domain-message-flow-registro-vinculacion.png)

*Figura. Domain Message Flow para el registro y vinculación del adulto mayor.*

##### Configuración y activación del tratamiento

Este escenario describe la configuración inicial de un tratamiento asociado al adulto mayor. El familiar registra el medicamento y define los datos necesarios para su administración, como la dosis, frecuencia, horario e instrucciones de toma.

Antes de realizar determinadas operaciones, **Gestión del tratamiento** puede consultar a **Vínculo de cuidado** para verificar que el familiar se encuentre autorizado para administrar la información del adulto mayor. Una vez completa la configuración, la activación del tratamiento genera información necesaria para que **Ejecución de tomas** pueda comenzar a programar las tomas correspondientes.

![Domain Message Flow - Configuración del tratamiento](assets/domain-message-flow-configuracion-tratamiento.png)

*Figura. Domain Message Flow para la configuración y activación del tratamiento.*

##### Confirmación de una toma mediante un toque

Este escenario representa el camino esperado cuando el adulto mayor recibe un recordatorio y confirma correctamente una toma mediante interacción táctil.

El adulto puede consultar la próxima toma programada y posteriormente registrar su confirmación. Una vez aceptada, **Ejecución de tomas** comunica el resultado a otros contextos interesados. **Analítica de adherencia** utiliza el evento para actualizar las métricas del adulto, mientras que **Seguimiento familiar** puede utilizarlo para actualizar el estado mostrado al familiar o cuidador.

![Domain Message Flow - Confirmación por toque](assets/domain-message-flow-confirmacion-toque.png)

*Figura. Domain Message Flow para la confirmación de una toma mediante un toque.*

##### Confirmación de una toma mediante voz

Este escenario representa la alternativa accesible mediante la cual el adulto mayor puede registrar la confirmación utilizando su voz. En este flujo, **Ejecución de tomas** coordina la interacción con un servicio externo de reconocimiento de voz para procesar el audio recibido.

Si la transcripción puede ser validada, se registra la confirmación y se generan los mismos eventos de dominio empleados por el flujo táctil. De esta manera, el método utilizado para interactuar puede variar sin modificar el significado principal del evento **Toma confirmada** para los demás contextos.

![Domain Message Flow - Confirmación por voz](assets/domain-message-flow-confirmacion-voz.png)

*Figura. Domain Message Flow para la confirmación de una toma mediante voz.*

##### Toma no confirmada, omisión y escalamiento

Este escenario representa el flujo alternativo que se inicia cuando el adulto mayor no confirma una toma dentro del periodo esperado.

Al finalizar la ventana inicial, **Ejecución de tomas** comunica la ausencia de confirmación a **Omisión y escalamiento**. Este contexto administra los recordatorios reforzados y la ventana de tolerancia. Si el tiempo establecido concluye sin una respuesta, se registra la omisión y se genera una alerta.

La omisión también es comunicada a **Analítica de adherencia**, mientras que **Seguimiento familiar** recibe la información necesaria para advertir al familiar o cuidador. Los servicios externos de notificación permiten posteriormente entregar la alerta mediante los canales habilitados.

![Domain Message Flow - Omisión y escalamiento](assets/domain-message-flow-omision-escalamiento.png)

*Figura. Domain Message Flow para una toma no confirmada, omisión y escalamiento.*

##### Seguimiento familiar ante una alerta

Este escenario describe las acciones disponibles para el familiar después de recibir información sobre una situación que requiere atención. El familiar puede consultar el resumen del adulto mayor, revisar las tomas recientes y acceder a los indicadores de adherencia disponibles.

**Seguimiento familiar** reúne información proporcionada por otros contextos sin asumir sus responsabilidades internas. Cuando el familiar necesita intervenir, puede registrar una nota, iniciar una llamada o utilizar otro canal disponible para comunicarse con el adulto mayor.

![Domain Message Flow - Seguimiento familiar](assets/domain-message-flow-seguimiento-familiar.png)

*Figura. Domain Message Flow para el seguimiento familiar ante una alerta.*

##### Consolidación de adherencia y detección de patrones

Este escenario representa el procesamiento de los resultados acumulados durante la ejecución de las tomas. **Analítica de adherencia** recibe información acerca de las tomas confirmadas, tardías u omitidas y la utiliza para consolidar periodos de seguimiento.

A partir de estos registros se calculan indicadores de adherencia y se pueden identificar patrones recurrentes relacionados con determinados horarios o periodos. Los resultados relevantes son publicados para que **Seguimiento familiar** pueda mostrarlos posteriormente al cuidador sin tener que reproducir internamente la lógica analítica.

![Domain Message Flow - Analítica de adherencia](assets/domain-message-flow-analitica-adherencia.png)

*Figura. Domain Message Flow para la consolidación de adherencia y detección de patrones.*

##### Reposición y continuidad del tratamiento

Este escenario representa el seguimiento del stock disponible de un medicamento y las acciones relacionadas con su reposición. **Inventario y reposición** permite consultar las unidades restantes y detectar situaciones en las que el medicamento puede agotarse antes de las próximas tomas.

Cuando se alcanza el umbral definido, se puede generar un aviso al familiar. Después de registrar una reposición o un nuevo lote, el contexto comunica los cambios necesarios para mantener actualizada la planificación de futuras tomas y conservar la continuidad del tratamiento.

![Domain Message Flow - Reposición y continuidad](assets/domain-message-flow-reposicion-continuidad.png)

*Figura. Domain Message Flow para la reposición y continuidad del tratamiento.*

En conjunto, los escenarios permitieron identificar los principales intercambios de información entre los límites del dominio de Tata. El modelado muestra que los Bounded Contexts colaboran mediante mensajes específicos sin compartir directamente sus reglas internas. Este resultado también sirve como entrada para documentar con mayor precisión las responsabilidades, mensajes y dependencias de cada contexto mediante los Bounded Context Canvases.

Enlace a la version del Domain Message Flow: [https://miro.com/app/board/uXjVHq5Jc9w=/](https://miro.com/app/board/uXjVHq5Jc9w=/)

#### 2.5.1.3. Bounded Context Canvases

Los Bounded Context Canvases se utilizaron para documentar individualmente los contextos identificados durante el Candidate Context Discovery. Mientras el EventStorming permitió reconocer los posibles límites y el Domain Message Flows Modeling mostró las interacciones entre ellos, los canvases permitieron precisar el propósito y las responsabilidades que corresponden a cada contexto.

Cada canvas documenta su descripción, clasificación estratégica, características del modelo, decisiones de negocio y términos principales del Ubiquitous Language. Asimismo, se especifican los Commands, Events y Queries que el contexto consume o produce, además de sus principales proveedores y consumidores de información.

Esta representación permitió revisar que cada contexto mantuviera responsabilidades coherentes y que las colaboraciones necesarias pudieran realizarse mediante mensajes explícitos, evitando que diferentes áreas del dominio dependieran de los detalles internos de otras.

##### Identidad y suscripción

El Bounded Context **Identidad y suscripción** concentra las responsabilidades relacionadas con la existencia y habilitación de una cuenta dentro de Tata. Incluye la creación del usuario, la verificación de su información básica y el estado del plan asociado.

Sus reglas determinan cuándo una cuenta puede considerarse habilitada y qué información puede ser utilizada posteriormente por otros contextos. Entre los conceptos principales de su lenguaje se encuentran **Cuenta**, **Usuario**, **Plan**, **Suscripción**, **Consentimiento** y **Estado de cuenta**.

Una de sus principales salidas es el evento **Cuenta habilitada**, que permite que el contexto de Vínculo de cuidado continúe con el registro de la relación entre el familiar y el adulto mayor.

![Bounded Context Canvas - Identidad y suscripción](assets/bounded-context-canvas-identidad-suscripcion.png)

*Figura. Bounded Context Canvas de Identidad y suscripción.*

##### Vínculo de cuidado

El contexto **Vínculo de cuidado** administra la relación autorizada entre el adulto mayor y el familiar o cuidador encargado de su seguimiento.

Su modelo mantiene información relacionada con el adulto mayor, los códigos de vinculación, el consentimiento y el estado de la relación. Entre sus principales decisiones se encuentra validar que una cuenta pueda iniciar una vinculación y que el consentimiento requerido haya sido registrado antes de habilitar el seguimiento.

El evento **Vínculo de cuidado confirmado** representa uno de sus resultados más importantes, ya que permite que otros contextos reconozcan que el familiar posee una relación válida con el adulto mayor.

![Bounded Context Canvas - Vínculo de cuidado](assets/bounded-context-canvas-vinculo-cuidado.png)

*Figura. Bounded Context Canvas de Vínculo de cuidado.*

##### Gestión del tratamiento

El contexto **Gestión del tratamiento** mantiene la definición operativa del tratamiento del adulto mayor. Dentro de este límite se gestionan el medicamento, la dosis, frecuencia, horario, instrucciones y configuración de recordatorios.

Su responsabilidad termina en definir **qué tratamiento debe seguirse**. No administra cada ejecución concreta de una dosis, ya que esa responsabilidad pertenece a Ejecución de tomas.

Cuando la configuración requerida se encuentra completa, el contexto puede publicar el evento **Tratamiento activado**, que proporciona la información necesaria para generar las futuras tomas.

![Bounded Context Canvas - Gestión del tratamiento](assets/bounded-context-canvas-gestion-tratamiento.png)

*Figura. Bounded Context Canvas de Gestión del tratamiento.*

##### Ejecución de tomas

El contexto **Ejecución de tomas** administra las instancias concretas generadas a partir de un tratamiento activo. Su responsabilidad comienza cuando debe programarse una toma y continúa hasta que esta queda confirmada o se detecta que permanece sin confirmación.

Dentro de este contexto se manejan conceptos como **Toma**, **Próxima toma**, **Ventana de confirmación**, **Confirmación por toque** y **Confirmación por voz**.

También coordina servicios externos necesarios para determinadas interacciones, como el reconocimiento de voz o las notificaciones. Sus principales eventos de salida incluyen **Toma confirmada**, **Toma no confirmada** e **Historial diario actualizado**.

![Bounded Context Canvas - Ejecución de tomas](assets/bounded-context-canvas-ejecucion-tomas.png)

*Figura. Bounded Context Canvas de Ejecución de tomas.*

##### Omisión y escalamiento

El contexto **Omisión y escalamiento** administra las situaciones excepcionales originadas cuando una toma permanece sin confirmación.

Este contexto controla la ventana de tolerancia, los recordatorios reforzados, el registro de una omisión, la generación de alertas y el escalamiento cuando corresponde. De esta manera, la lógica de excepción no queda mezclada con la ejecución normal de una toma.

Entre sus eventos principales se encuentran **Toma omitida registrada**, **Alerta al cuidador generada** y **Escalamiento ejecutado**. Estos eventos pueden ser consumidos posteriormente por Analítica de adherencia y Seguimiento familiar.

![Bounded Context Canvas - Omisión y escalamiento](assets/bounded-context-canvas-omision-escalamiento.png)

*Figura. Bounded Context Canvas de Omisión y escalamiento.*

##### Seguimiento familiar

El contexto **Seguimiento familiar** representa la visión del dominio orientada al familiar o cuidador. Su responsabilidad es reunir y presentar la información necesaria para conocer el estado reciente del adulto mayor y facilitar una intervención cuando sea necesaria.

Este contexto recibe información producida por Ejecución de tomas, Omisión y escalamiento y Analítica de adherencia. A partir de ella permite construir un resumen familiar, consultar información relevante y registrar acciones como notas del cuidador.

El contexto no recalcula la adherencia ni decide cuándo una toma se convierte en una omisión; consume los resultados generados por los contextos responsables de esas reglas.

![Bounded Context Canvas - Seguimiento familiar](assets/bounded-context-canvas-seguimiento-familiar.png)

*Figura. Bounded Context Canvas de Seguimiento familiar.*

##### Accesibilidad y preferencias

El contexto **Accesibilidad y preferencias** administra las configuraciones que permiten adaptar la interacción con Tata según las necesidades de cada usuario.

Incluye elementos como el tamaño de texto, contraste reforzado, reducción de movimiento, confirmación por voz, ayuda de lectura, horario de silencio y canales de notificación.

Estas preferencias poseen un carácter transversal debido a que pueden condicionar el comportamiento de otras áreas del producto. Sin embargo, mantenerlas dentro de un modelo propio evita que cada contexto deba definir nuevamente las reglas relacionadas con la configuración personal del usuario.

![Bounded Context Canvas - Accesibilidad y preferencias](assets/bounded-context-canvas-accesibilidad-preferencias.png)

*Figura. Bounded Context Canvas de Accesibilidad y preferencias.*

##### Analítica de adherencia

El contexto **Analítica de adherencia** transforma los resultados acumulados de las tomas en información útil para comprender la evolución del tratamiento.

Su modelo maneja conceptos como **Adherencia**, **Tasa de adherencia**, **Toma tardía**, **Omisión**, **Patrón horario**, **Riesgo de omisión**, **Insight** y **Recomendación**.

El contexto recibe los registros generados durante la ejecución normal y los casos de omisión. A partir de ellos puede consolidar periodos, calcular indicadores e identificar patrones. Los resultados obtenidos se publican posteriormente para que otros contextos, especialmente Seguimiento familiar, puedan utilizarlos.

![Bounded Context Canvas - Analítica de adherencia](assets/bounded-context-canvas-analitica-adherencia.png)

*Figura. Bounded Context Canvas de Analítica de adherencia.*

##### Inventario y reposición

El contexto **Inventario y reposición** administra la disponibilidad de los medicamentos asociados a un tratamiento y las acciones necesarias para mantener su continuidad.

Su modelo contempla el stock disponible, el umbral de reposición, los lotes registrados y el proceso de reabastecimiento. Cuando detecta que las unidades restantes se acercan a un límite establecido, puede generar un aviso para el familiar.

Después de registrar una reposición, el contexto puede producir información que permita actualizar la planificación de futuras tomas. De esta manera, la disponibilidad física del medicamento se mantiene separada de las reglas propias de la configuración del tratamiento y de la ejecución diaria.

![Bounded Context Canvas - Inventario y reposición](assets/bounded-context-canvas-inventario-reposicion.png)

*Figura. Bounded Context Canvas de Inventario y reposición.*

En conjunto, los nueve Bounded Context Canvases permitieron precisar las responsabilidades y colaboraciones identificadas durante el EventStorming. El resultado proporciona una visión más estable de los límites estratégicos del dominio y sirve como base para el posterior Context Mapping, donde se analizarán las relaciones existentes entre estos contextos y la forma en que sus modelos deben colaborar.

Enlace a la version de Bounded Context Canvas: [https://miro.com/app/board/uXjVHq5Jc9w=/](https://miro.com/app/board/uXjVHq5Jc9w=/)

### 2.5.2. Context Mapping

El Context Mapping se utilizó para representar las relaciones estructurales entre los nueve Bounded Contexts identificados en el Candidate Context Discovery, a partir de la información ya documentada en el Domain Message Flows Modeling y en los Bounded Context Canvases. El objetivo de esta etapa es explicitar, para cada colaboración relevante entre contextos, qué patrón de relación de Domain-Driven Design describe mejor la forma en que ambos modelos deben coexistir.

Para construir el mapa, el equipo revisó cada mensaje identificado entre contextos y discutió preguntas exploratorias del tipo "¿qué pasaría si...?" antes de fijar el patrón definitivo. Entre las discusiones más relevantes:

- **¿Qué pasaría si moviéramos la validación del vínculo de cuidado dentro de Gestión del tratamiento?** Se descartó porque duplicaría las reglas de autorización ya definidas en Vínculo de cuidado y rompería la responsabilidad única de ese contexto. Se optó por mantener una relación **Customer/Supplier**, donde Gestión del tratamiento consulta a Vínculo de cuidado sin reimplementar su lógica.
- **¿Qué pasaría si Seguimiento familiar recalculara la adherencia o decidiera cuándo una toma se convierte en omisión?** Se descartó porque mezclaría reglas de negocio que ya pertenecen a Ejecución de tomas, Omisión y escalamiento y Analítica de adherencia. Se decidió que Seguimiento familiar se comporte como **Conformist** frente a esos tres contextos: consume sus resultados tal como se publican, sin traducirlos ni cuestionarlos.
- **¿Qué pasaría si duplicáramos las preferencias de accesibilidad dentro de cada contexto que las necesita (Ejecución de tomas, Omisión y escalamiento, Seguimiento familiar)?** Se descartó por el riesgo de que las configuraciones queden inconsistentes entre contextos. Se optó por tratar a Accesibilidad y preferencias como un **Shared Kernel** acotado, limitado a un conjunto pequeño y estable de conceptos (canal de notificación, horario de silencio, confirmación por voz) que los demás contextos referencian directamente.
- **¿Qué pasaría si Tata se acoplara directamente a los modelos de los servicios externos de reconocimiento de voz, notificaciones push y correo?** Se descartó porque un cambio en la API de cualquiera de esos proveedores impactaría directamente el modelo de dominio. Se decidió aislar cada integración mediante un **Anti-Corruption Layer**, de modo que Tata siempre trabaje con sus propios conceptos (Confirmación por voz, Alerta, Correo verificado) independientemente del contrato específico del proveedor.

El resultado de esta discusión se resume en el siguiente Context Map:

![Context Map de Tata](assets/context-map-tata.png)

*Figura. Context Map de Tata, con los patrones de relación aplicados entre Bounded Contexts.*

En conjunto, la mayoría de las colaboraciones entre contextos internos de Tata siguen relaciones de tipo **Customer/Supplier**, reflejando un flujo con dirección clara (identidad → vínculo → tratamiento → ejecución → omisión/analítica). Seguimiento familiar se mantiene deliberadamente como **Conformist** frente a los contextos que sí poseen las reglas de negocio, evitando duplicar lógica. Accesibilidad y preferencias se aísla como un **Shared Kernel** pequeño y estable para no fragmentar la configuración del usuario, mientras que toda integración con los sistemas externos de terceros (correo, reconocimiento de voz, notificaciones push) queda protegida mediante un **Anti-Corruption Layer**. Esta estructura sirve como base para las decisiones de Software Architecture que se detallan en la siguiente sección.

### 2.5.3. Software Architecture

La arquitectura de software de Tata se representa mediante C4 Model con el propósito de describir la solución desde distintos niveles de abstracción. Las vistas elaboradas permiten observar el entorno general del sistema, los principales elementos que conforman la solución y la distribución de estos elementos en un entorno de ejecución.

La propuesta considera los productos definidos para Tata: un Landing Page, una aplicación Android nativa, una aplicación móvil multiplataforma y un backend encargado de atender las operaciones del dominio. Las aplicaciones móviles disponen de almacenamiento local y se comunican con el backend mediante solicitudes sobre HTTPS. Asimismo, la solución emplea una base de datos central e integra servicios externos para notificaciones, reconocimiento de voz y correo electrónico.

El diseño del backend mantiene correspondencia con los Bounded Contexts identificados durante el Strategic-Level Domain-Driven Design. Estos límites de dominio se hacen explícitos en la vista de contenedores para mostrar cómo las solicitudes son dirigidas desde un punto de entrada común hacia las diferentes capacidades del negocio. Esta representación no implica que cada Bounded Context corresponda a un microservicio independiente. Para el alcance actual de Tata, los módulos del backend se consideran parte de una misma solución desplegable.

#### 2.5.3.1. Software Architecture Context Level Diagrams

El System Context Diagram presenta a Tata como el sistema de software central y muestra las personas y sistemas externos que interactúan directamente con la solución.

Se consideran tres tipos de personas. El adulto mayor utiliza Tata para consultar su rutina de medicación, recibir recordatorios y registrar confirmaciones de toma. El familiar o cuidador configura tratamientos y realiza seguimiento remoto de la adherencia. El visitante consulta la información pública de Tata para conocer su propuesta de valor, funcionalidades y planes disponibles.

Tata se integra con tres sistemas externos. El servicio de correo electrónico permite gestionar verificaciones de cuenta y comunicaciones transaccionales. El servicio Speech-to-Text procesa las confirmaciones realizadas mediante voz. Por su parte, el servicio de notificaciones push permite entregar recordatorios y alertas a los dispositivos móviles.

![Diagrama de Contexto del Sistema de Tata](assets/software-architecture-context-diagram.svg)

*Figura. Diagrama de Contexto del Sistema de Tata.*

#### 2.5.3.2. Software Architecture Container Level Diagrams

El Container Diagram representa los principales elementos que conforman Tata y complementa esta visión con los Bounded Contexts obtenidos durante el diseño estratégico del dominio. De esta manera, además de las aplicaciones y almacenes de datos, se observa cómo las solicitudes son distribuidas hacia las capacidades responsables de cada parte del negocio.

El Landing Page se implementa mediante HTML5, CSS3 y JavaScript. Su responsabilidad consiste en presentar la propuesta de valor, las funcionalidades principales y los planes disponibles de Tata.

La solución móvil comprende una aplicación Android nativa desarrollada con Kotlin y una aplicación móvil multiplataforma desarrollada con Flutter y Dart. Ambas permiten acceder a las funcionalidades de Tata y se comunican con el backend mediante JSON sobre HTTPS. La aplicación Android utiliza Room sobre SQLite para su almacenamiento local, mientras que la aplicación multiplataforma emplea SQLite. Estos almacenes conservan información como agenda, preferencias, datos en caché y operaciones pendientes de sincronización.

Las solicitudes de las aplicaciones móviles ingresan al backend mediante un API Gateway implementado con Spring Cloud Gateway y Java. Este elemento actúa como punto de entrada y dirige cada operación hacia el Bounded Context responsable.

El backend se organiza en los siguientes Bounded Contexts:

- **Identity & Subscription BC:** gestiona cuentas, autenticación, planes y suscripciones.
- **Care Link BC:** administra el vínculo de cuidado entre el familiar o cuidador y el adulto mayor.
- **Treatment Management BC:** gestiona medicamentos, tratamientos, dosis y programación terapéutica.
- **Intake Execution BC:** administra la agenda de tomas, recordatorios, confirmaciones y ventanas de tolerancia.
- **Omission & Escalation BC:** gestiona tomas no confirmadas, omisiones, alertas y reglas de escalamiento.
- **Adherence Analytics BC:** calcula indicadores de adherencia e identifica tendencias y patrones de cumplimiento.
- **Family Monitoring BC:** consolida información necesaria para el seguimiento remoto del familiar o cuidador.
- **Accessibility & Preferences BC:** administra preferencias de accesibilidad, interacción, recordatorios y notificaciones.
- **Inventory & Replenishment BC:** gestiona disponibilidad de medicamentos y necesidades de reposición.

Las relaciones entre estos Bounded Contexts conservan la estructura definida en el Context Mapping del dominio. Los patrones Customer/Supplier, Conformist, Shared Kernel y Anti-Corruption Layer representan las dependencias y formas de colaboración previamente identificadas durante el Strategic-Level DDD.

Los diferentes módulos utilizan una base de datos PostgreSQL como persistencia central. Aunque se emplea una misma tecnología de almacenamiento, las responsabilidades sobre la información se mantienen asociadas al Bounded Context correspondiente. Las integraciones con correo electrónico, Speech-to-Text y notificaciones push se realizan desde los contextos que requieren dichas capacidades.

No se incorpora un bus de mensajes externo en la arquitectura actual. Las interacciones necesarias entre los Bounded Contexts forman parte del backend de Tata y no requieren, para el alcance actual del proyecto, infraestructura adicional de mensajería distribuida.

![Diagrama de Contenedores y Bounded Contexts de Tata](assets/software-architecture-container-diagram.svg)

*Figura. Diagrama de Contenedores y Bounded Contexts de Tata.*

#### 2.5.3.3. Software Architecture Deployment Diagrams

El Deployment Diagram representa la distribución de los elementos de Tata en los diferentes entornos de ejecución previstos para producción.

La aplicación Android nativa se ejecuta sobre dispositivos Android y mantiene información local mediante Room y SQLite. El dispositivo proporciona además capacidades internas utilizadas por Tata, como el micrófono requerido para la confirmación de tomas mediante voz.

La aplicación móvil multiplataforma se ejecuta sobre dispositivos compatibles con Android o iOS y dispone igualmente de almacenamiento SQLite para conservar información necesaria durante la experiencia móvil.

El Landing Page se despliega de manera independiente mediante un servicio de hosting web estático o una CDN, debido a que su responsabilidad se limita a presentar información pública del producto.

El backend se despliega en una plataforma de aplicaciones en la nube. Dentro de este entorno se ejecutan conjuntamente el API Gateway y los módulos correspondientes a los Bounded Contexts de Tata. Esta decisión mantiene la separación lógica establecida mediante DDD sin requerir que cada contexto sea desplegado como un microservicio independiente.

La persistencia central se aloja en un servicio administrado de PostgreSQL. Las aplicaciones móviles no acceden directamente a esta base de datos, sino que realizan sus operaciones mediante el backend de Tata.

Finalmente, los servicios de correo electrónico, Speech-to-Text y notificaciones push se consideran servicios SaaS externos. Estos sistemas son consumidos únicamente por los Bounded Contexts que requieren sus respectivas capacidades.

La distribución propuesta mantiene una infraestructura acorde con el alcance del producto y evita incorporar componentes adicionales, como clústeres Kubernetes o brokers de mensajería, que no resultan necesarios para la versión actual de Tata.

![Diagrama de Despliegue de Tata](assets/software-architecture-deployment-diagram.svg)

*Figura. Diagrama de Despliegue de Tata.*

## 2.6. Tactical-Level Domain-Driven Design
 

Los IDs de Account, OlderAdult, CareLink, Medication, Treatment e Intake son UUID representados por String. Toda referencia entre BC conserva el tipo del propietario. Los IDs internos numéricos de Omission y Family Monitoring pueden mantenerse como BIGINT. Inventory TS-12 ya usa IDs String en su rama; no debe convertirse a Long para coincidir con diagramas anteriores.

Esta revisión alinea Intake y Treatment y sus dos diagramas físicos. Los diagramas restantes y las vistas C4/clases aún requieren revisión; representan el diseño objetivo y no acreditan funcionalidades terminadas. Voice, productores automáticos de omisión, autorización transversal, proyecciones reales de Monitoring y el consumidor Inventory siguen pendientes. El registro de consumos de TS-12 debe probar concurrencia además de retries secuenciales antes de integrarse.

### 2.6.1. Bounded Context: Ejecución de tomas
 
El Bounded Context **Ejecución de tomas** (**Intake Execution BC**) es responsable de generar las tomas programadas a partir de los tratamientos activos, emitir los recordatorios correspondientes, y registrar la confirmación del adulto mayor mediante interacción táctil o por voz. Se implementa como un módulo del backend único de Tata y constituye el punto de origen del ciclo de vida de una toma: desde su programación hasta su confirmación o, en caso de no ser confirmada dentro del periodo de tolerancia, el traspaso de dicha situación hacia Omisión y escalamiento.
 
El contexto reacciona a `TreatmentActivated`, publicado por Gestión de Medicamentos, generando las tomas futuras correspondientes a la pauta vigente del tratamiento. Cuando la pauta de un tratamiento se modifica, el contexto regenera únicamente las tomas futuras que todavía no poseen un resultado definitivo. Cuando una toma programada alcanza su horario, el contexto emite el recordatorio inicial y, si no existe confirmación dentro del intervalo configurado, emite un recordatorio reforzado. Cuando el adulto mayor confirma una toma, ya sea por interacción táctil o mediante una confirmación de voz validada, el contexto registra el resultado y publica `IntakeConfirmed`, evento que Adherence Analytics consume para clasificar la toma como confirmada a tiempo o tardía. Cuando una toma pendiente supera su periodo de tolerancia sin haber sido confirmada, el contexto publica `IntakeUnconfirmed`, cediendo a Omisión y escalamiento la responsabilidad de registrar la omisión y gestionar la alerta correspondiente al familiar.
 
#### 2.6.1.1. Domain Layer
 
**Sub-capa Model - Aggregates:**
 
| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | Intake | Representar una toma programada, controlar la emisión de recordatorios y registrar su confirmación dentro del periodo de tolerancia | `id`, `treatmentId`, `olderAdultId`, `medicationSnapshot: MedicationSnapshot`, `scheduledAt`, `tolerance: ToleranceWindow`, `status: IntakeStatus`, `remindersIssued`, `confirmedAt`, `confirmationChannel: ConfirmationChannel` - `issueReminder()`, `reinforceReminder()`, `confirm(channel, confirmedAt)`, `expireTolerance()` | Creado por IntakeSchedulingService a partir de un tratamiento activo; publica ReminderIssued, ReminderReinforced, IntakeConfirmed e IntakeUnconfirmed en sus distintas transiciones |
 
**Sub-capa Model - Value Objects:**
 
| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | MedicationSnapshot | Conservar el nombre, dosis e instrucciones del medicamento vigentes al momento de programar la toma, independientemente de cambios posteriores en el tratamiento | `medicationName`, `dose`, `instructions` | Embebido en Intake; se genera a partir de la pauta consultada en Gestión de Medicamentos al momento de la programación |
| Value Object | ToleranceWindow | Delimitar el intervalo de tiempo dentro del cual una confirmación tardía todavía es válida | `duration` - `hasExpired(now)` | Consultado por Intake al evaluar `expireTolerance()` |
| Enumeration | ConfirmationChannel | Representar el medio utilizado para confirmar una toma | `TOUCH`, `VOICE` | Usado por Intake al registrar `confirm()` |
| Enumeration | IntakeStatus | Representar el estado vigente de una toma dentro de este contexto | `PENDING`, `CONFIRMED`, `LATE`, `OMITTED` | Intake conserva el resultado; el escalamiento pertenece a OmissionCase |
 
**Sub-capa Services y Repositories:**
 
| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Interface | IIntakeRepository | Contrato de persistencia del agregado Intake | `save(intake)`, `findById(id): Intake`, `findNextByOlderAdultId(id): Intake`, `findByOlderAdultIdAndDate(id, date): List<Intake>`, `findPendingWithReminderDue(now): List<Intake>`, `findPendingWithToleranceExpired(now): List<Intake>` | Implementado en Infrastructure |
| Domain Service | IntakeSchedulingService | Generar las tomas futuras de un tratamiento activo a partir de su pauta (dosis, horarios, días de la semana) | `generateSchedule(treatment): List<Intake>`, `regenerateFutureIntakes(treatment): List<Intake>` | Consultado por GenerateIntakeScheduleCommandHandler (TS-08); solo reemplaza tomas futuras sin resultado definitivo |
| Domain Service | VoiceConfirmationValidationService | Determinar si una transcripción obtenida del reconocimiento de voz corresponde a una confirmación válida de la toma | `validate(transcription, expectedPhrase): boolean` | Consultado por ConfirmIntakeByVoiceCommandHandler (US-06, TS-11) |
 
#### 2.6.1.2. Interface Layer
 
**Sub-capa REST - Resources:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Resource | NextIntakeResource | Representar la próxima toma pendiente del adulto mayor (US-20) |
| Resource | IntakeDetailResource | Representar el detalle de una toma, incluyendo medicamento, dosis, instrucciones y estado (US-21) |
| Resource | DailyIntakeAgendaResource | Representar el listado de tomas programadas para un día específico, ordenadas cronológicamente (US-24) |
| Resource | IntakeConfirmationResource | Representar el resultado de una confirmación registrada, ya sea por toque o por voz (US-06, US-23) |
 
**Sub-capa REST - Transform:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Assembler | IntakeResourceFromEntityAssembler | Convertir un Intake en NextIntakeResource, IntakeDetailResource o DailyIntakeAgendaResource según la consulta |
| Assembler | IntakeConfirmationResourceFromEntityAssembler | Convertir el resultado de una confirmación en IntakeConfirmationResource |
 
**Sub-capa REST - Controllers:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Controller | IntakeQueriesController | Exponer la próxima toma, el detalle de una toma y la agenda diaria, enrutado desde el API Gateway (US-20, US-21, US-24) |
| Controller | IntakeConfirmationController | Exponer la confirmación de una toma por interacción táctil o por voz (US-06, US-23, TS-04) |
 
**Sub-capa Domain Event Listeners:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Consumer | TreatmentActivatedEventConsumer | Escuchar el evento `TreatmentActivated` publicado por Gestión de Medicamentos para generar el calendario de tomas del tratamiento |
| Consumer | TreatmentUpdatedEventConsumer | Escuchar el evento `TreatmentUpdated` publicado por Gestión de Medicamentos para regenerar únicamente las tomas futuras sin resultado definitivo |
 
#### 2.6.1.3. Application Layer
 
**Sub-capa Internal - CommandServices:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | GenerateIntakeScheduleCommandHandler | Ejecutar IntakeSchedulingService sobre un tratamiento activo, persistir las tomas generadas y publicar el evento correspondiente por cada una ("Generar agenda", TS-08) |
| CommandHandler | IssueReminderCommandHandler | Emitir el recordatorio inicial de una toma pendiente cuando se alcanza su horario programado, publicando `ReminderIssued` ("Emitir recordatorio", US-05) |
| CommandHandler | ReinforceReminderCommandHandler | Emitir un recordatorio reforzado cuando una toma continúa pendiente tras el intervalo configurado, publicando `ReminderReinforced` ("Reforzar recordatorio", US-22) |
| CommandHandler | ConfirmIntakeCommandHandler | Registrar la confirmación de una toma pendiente mediante interacción táctil, invocando `Intake.confirm()` y publicando `IntakeConfirmed` ("Confirmar toma", US-06, US-23, TS-04) |
| CommandHandler | ConfirmIntakeByVoiceCommandHandler | Invocar el reconocimiento de voz mediante IVoiceRecognitionPort, validar la transcripción con VoiceConfirmationValidationService y, si es válida, registrar la confirmación mediante `Intake.confirm()` ("Confirmar por voz", US-06, TS-11) |
| CommandHandler | ExpireIntakeToleranceCommandHandler | Marcar como escalada una toma pendiente cuyo periodo de tolerancia venció sin confirmación, invocando `Intake.expireTolerance()` y publicando `IntakeUnconfirmed` ("Expirar tolerancia") |
 
**Sub-capa Internal - QueryServices:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| QueryHandler | GetNextIntakeQueryHandler | Obtener la toma pendiente más próxima del adulto mayor (US-20) |
| QueryHandler | GetIntakeDetailQueryHandler | Obtener el detalle de una toma específica, incluyendo su estado vigente (US-21) |
| QueryHandler | GetDailyIntakeAgendaQueryHandler | Obtener las tomas programadas para una fecha determinada, ordenadas cronológicamente (US-24) |
 
**Sub-capa Internal - EventServices:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| EventHandler | TreatmentActivatedEventHandler | Traducir `TreatmentActivated` en la ejecución de GenerateIntakeScheduleCommandHandler para el tratamiento correspondiente |
| EventHandler | TreatmentUpdatedEventHandler | Traducir `TreatmentUpdated` en la regeneración de las tomas futuras aún no resueltas |
 
**Sub-capa Internal - OutboundServices:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Service | IVoiceRecognitionPort | Puerto para invocar el servicio de reconocimiento de voz seleccionado en el Spike 1, devolviendo la transcripción obtenida a partir de un audio |
| Service | IDomainEventPublisher | Puerto para publicar dentro del mismo proceso los eventos `ReminderIssued`, `ReminderReinforced`, `IntakeConfirmed` e `IntakeUnconfirmed`; consumidos por Adherence Analytics y por Omisión y escalamiento |
 
#### 2.6.1.4. Infrastructure Layer
 
**Sub-capa Persistence (PostgreSQL):**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | IntakeRepository | Implementación de IIntakeRepository mediante Spring Data JPA; persiste Intake junto con su MedicationSnapshot y su estado vigente |
 
**Sub-capa Scheduled Processing:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Scheduler | ReminderScheduler | Ejecutar periódicamente IssueReminderCommandHandler sobre las tomas pendientes que alcanzan su horario programado ("Recordatorio emitido") |
| Scheduler | ReminderReinforcementScheduler | Ejecutar periódicamente ReinforceReminderCommandHandler sobre las tomas pendientes que superan el intervalo de refuerzo sin confirmación (US-22) |
| Scheduler | ToleranceExpirationScheduler | Ejecutar periódicamente ExpireIntakeToleranceCommandHandler sobre las tomas pendientes que superan su ToleranceWindow, entregando el caso a Omisión y escalamiento |
 
**Sub-capa External Service Adapters:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Adapter | VoiceRecognitionAdapter | Implementación de IVoiceRecognitionPort mediante el servicio de reconocimiento de voz seleccionado en el Spike 1, encargada de enviar el audio recibido y devolver la transcripción obtenida |
 
**Sub-capa Domain Events:**
 
| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Listener | TreatmentActivatedEventListener | Registra TreatmentActivatedEventConsumer como manejador del evento en memoria publicado por Gestión de Medicamentos |
| Listener | TreatmentUpdatedEventListener | Registra TreatmentUpdatedEventConsumer como manejador del evento en memoria publicado por Gestión de Medicamentos |
| Publisher | IntakeDomainEventPublisher | Implementación de IDomainEventPublisher mediante eventos de aplicación en memoria; publica `ReminderIssued`, `ReminderReinforced`, `IntakeConfirmed` e `IntakeUnconfirmed` para Adherence Analytics y Omisión y escalamiento |

#### 2.6.1.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo Intake Execution BC dentro del container Backend, mostrando cómo `IntakeQueriesController` e `IntakeConfirmationController` reciben las peticiones enrutadas por el API Gateway, invocan a los Command/Query Handlers de la capa Application (`GenerateIntakeScheduleCommandHandler`, `ConfirmIntakeCommandHandler`, `ConfirmIntakeByVoiceCommandHandler`, `GetNextIntakeQueryHandler`, `GetIntakeDetailQueryHandler`, `GetDailyIntakeAgendaQueryHandler`, entre otros), estos operan sobre el agregado `Intake` (capa Domain) a través de `IntakeRepository`, y cómo `VoiceRecognitionAdapter` invoca externamente al servicio de reconocimiento de voz seleccionado en el Spike 1 para resolver las confirmaciones registradas por voz. Se incluyen además los tres schedulers de la capa Infrastructure (`ReminderScheduler`, `ReminderReinforcementScheduler`, `ToleranceExpirationScheduler`), que disparan periódicamente los Command Handlers correspondientes sin pasar por el API Gateway, así como los listeners que consumen en memoria el evento `TreatmentActivated` publicado por Treatment Management. Se incluye también la publicación en memoria de los eventos `IntakeConfirmed`, consumido por Adherence Analytics, e `IntakeUnconfirmed`, consumido por Omisión y escalamiento.

![IntakeExecutionComponents.png](assets/IntakeExecutionComponents.png)
 
*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Ejecución de tomas.*

#### 2.6.1.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.1.6.1. Bounded Context Domain Layer Class Diagrams

Este Bounded Context concentra su modelo en un único aggregate root: `Intake`. No existen entidades hijas dentro del agregado, ya que tanto los datos del medicamento como el margen de tolerancia se representan como Value Objects embebidos (`MedicationSnapshot` y `ToleranceWindow`), y el estado de confirmación se resuelve mediante las enumeraciones `ConfirmationChannel` e `IntakeStatus`. Se incluyen además `IIntakeRepository`, `IntakeSchedulingService` y `VoiceConfirmationValidationService`, manteniendo la generación del calendario de tomas y la validación de confirmaciones por voz independientes de PostgreSQL y del adaptador externo de reconocimiento de voz.

![IntakeExecutionPlantUML.png](assets/IntakeExecutionPlantUML.png)
 
*Figura. Domain Layer Class Diagram del Bounded Context Ejecución de tomas.*

##### 2.6.1.6.2. Bounded Context Database Design Diagram

Las tablas de este Bounded Context se encuentran dentro de la misma instancia PostgreSQL utilizada por Tata, pero conservan la propiedad lógica de sus datos dentro de Ejecución de tomas. Al no existir entidades hijas dentro del agregado `Intake`, el modelo se resuelve en una única tabla, donde `MedicationSnapshot` y `ToleranceWindow` se aplanan como columnas propias en lugar de tablas independientes. Las referencias `treatment_id` y `older_adult_id` se mantienen como identificadores lógicos, sin foreign keys físicas hacia Gestión de Medicamentos ni Vínculo de cuidado.
 
![DatabaseDesignIntakeExecution.png](assets/DatabaseDesignIntakeExecution.png)
 
*Figura. Database Design Diagram del Bounded Context Ejecución de tomas.*
 
**intake_intakes (modelo físico de la implementación)**

| Columna | Descripción |
| --- | --- |
| id (PK) | UUID String, varchar(36) |
| treatment_id / medication_id / older_adult_id | Referencias lógicas UUID, varchar(36), sin FK física entre BC |
| medication_name / dose / instructions | Snapshot de nombre, dosis e instrucciones; instructions admite null |
| scheduled_at | Instant almacenado como timestamptz |
| status | PENDING, CONFIRMED, LATE u OMITTED |
| confirmed_at / confirmation_channel | Hora UTC y canal TOUCH/VOICE de la primera confirmación; nullable antes de confirmar |
| created_at | Fecha de creación, timestamptz |

El contrato de integración es `IntakeConfirmed(String intakeId, String medicationId, String olderAdultId, Instant confirmedAt)` y `IntakeUnconfirmed(String intakeId, String olderAdultId, String medicationName, Instant scheduledAt)`. La confirmación se serializa mediante bloqueo de la fila y no repite eventos ni modifica hora/canal al reintentar. Omission resuelve el caso usando la hora del evento.

El diseño objetivo incluye tolerancia y recordatorios; `tolerance_duration`, `reminders_issued` y `updated_at` todavía no son columnas de Intake JPA. La clasificación tardía y el productor automático de IntakeUnconfirmed siguen pendientes. No se considera que los listeners, por sí solos, implementen TS-05.

### 2.6.2. Bounded Context: Analítica de adherencia

El Bounded Context **Analítica de adherencia** (**Adherence Analytics BC**) transforma los resultados acumulados de las tomas del adulto mayor en indicadores de cumplimiento, patrones recurrentes, estimaciones de riesgo e insights que permiten anticipar futuras omisiones. Se implementa como un módulo del backend único de Tata y no participa en la ejecución ni en la resolución de una toma: únicamente consume los resultados ya definidos por Ejecución de tomas y Omisión y escalamiento para consolidarlos en periodos de seguimiento.

El contexto sigue un flujo de cuatro decisiones de negocio encadenadas. Cuando una semana se cierra, se calcula la adherencia del periodo y se publica `AdherenceRateCalculated`. Cuando se detectan omisiones recurrentes dentro del historial, se identifica un patrón y se publica `AdherencePatternDetected`. Cuando ese patrón resulta relevante, se estima su riesgo y se publica `OmissionRiskEstimated`. Finalmente, cuando el riesgo estimado resulta relevante, se genera un insight orientativo y se publica `AdherenceInsightPublished`. Estos cuatro eventos permiten que Seguimiento familiar presente los resultados al familiar o cuidador sin reproducir internamente la lógica analítica.

Para alimentar este flujo, el contexto recibe el evento `IntakeConfirmed` publicado por Ejecución de tomas, con el que actualiza el historial y clasifica cada toma como confirmada a tiempo o tardía según la política de tolerancia definida, y `IntakeOmitted` publicado por Omisión y escalamiento, con el que registra las tomas que finalizaron sin confirmación. Seguimiento familiar también puede consultar directamente, dentro del mismo proceso, el resumen vigente de adherencia mediante la interfaz pública expuesta por este contexto, y el familiar o cuidador puede consultar los resultados analíticos directamente a través del API Gateway.

#### 2.6.2.1. Domain Layer

**Sub-capa Model - Aggregates:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | AdherenceLedger | Mantener el historial acumulado de resultados de tomas de un adulto mayor, calcular la adherencia de un periodo cerrado y conservar los periodos ya consolidados | `id`, `olderAdultId`, `records: List<IntakeOutcomeRecord>`, `periodSnapshots: List<AdherencePeriodSnapshot>` - `absorbHistoryUpdate(historyUpdate)`, `registerOmitted(intakeId, scheduledAt)`, `closePeriod(period)`, `calculateRate(period): AdherenceSnapshot` | Contiene IntakeOutcomeRecord y AdherencePeriodSnapshot; consultado por AdherencePatternDetectionService para identificar patrones |
| Entity | IntakeOutcomeRecord | Representar el resultado clasificado de una toma dentro del historial acumulado | `id`, `intakeId`, `scheduledAt`, `resolvedAt`, `status` - `classify(tolerancePolicy)` | Entidad hija de AdherenceLedger; referencia la toma de Ejecución de tomas mediante identificador lógico |
| Entity | AdherencePeriodSnapshot | Conservar el resultado de adherencia ya calculado para un periodo semanal cerrado | `id`, `snapshot: AdherenceSnapshot`, `closedAt` - `close(snapshot)` | Entidad hija de AdherenceLedger; creada por CalculateAdherenceRateCommandHandler; publica AdherenceRateCalculated; consultada en el historial de adherencia (US-32) |
| Aggregate Root | AdherencePattern | Representar un patrón recurrente de retraso u omisión detectado a partir del historial, junto con la estimación de riesgo, el insight y la recomendación asociada cuando corresponde | `id`, `adherenceLedgerId`, `olderAdultId`, `timeSlot: TimeSlot`, `occurrences`, `riskLevel`, `riskEstimatedAt`, `insight: Insight`, `recommendation: Recommendation`, `insightPublishedAt`, `detectedAt` - `reinforce(occurrence)`, `isRelevant()`, `estimateRisk(riskLevel)`, `isRiskRelevant()`, `publishInsight(insight, recommendation)` | Mantiene un ciclo de vida independiente de AdherenceLedger, pero lo referencia mediante `adherenceLedgerId`; creado y reforzado por AdherencePatternDetectionService; publica AdherencePatternDetected, OmissionRiskEstimated y AdherenceInsightPublished en sus distintas etapas |

**Sub-capa Model - Value Objects:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | AdherenceSnapshot | Encapsular los indicadores de adherencia calculados para un periodo determinado | `period`, `scheduledCount`, `confirmedCount`, `lateCount`, `omittedCount`, `adherenceRate` - `hasSufficientData()` | Calculado por AdherenceLedger; embebido en AdherencePeriodSnapshot; retornado por las consultas de resumen y de historial (US-08, US-32) y por IAdherenceSummaryPort hacia Seguimiento familiar |
| Value Object | TimeSlot | Ubicar la franja horaria en la que se concentra un patrón recurrente | `dayPart`, `hourRange` | Compuesto por AdherencePattern |
| Value Object | Insight | Describir el hallazgo obtenido a partir del análisis del historial de adherencia | `description` | Compuesto por AdherencePattern; se genera únicamente cuando el riesgo estimado resulta relevante |
| Value Object | Recommendation | Encapsular el consejo orientativo generado a partir de un patrón con riesgo relevante | `text` | Compuesto por AdherencePattern; nunca sustituye indicaciones médicas (US-34) |
| Enumeration | IntakeOutcomeStatus | Representar la clasificación de una toma dentro del historial | `CONFIRMED`, `LATE`, `OMITTED` | Usado por IntakeOutcomeRecord |
| Enumeration | OmissionRiskLevel | Representar la estimación del riesgo de futuras omisiones asociado a un patrón | `LOW`, `MODERATE`, `HIGH` | Usado por AdherencePattern |

**Sub-capa Services y Repositories:**

| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Interface | IAdherenceLedgerRepository | Contrato de persistencia del agregado AdherenceLedger | `save(ledger)`, `findByOlderAdultId(id): AdherenceLedger` | Implementado en Infrastructure |
| Interface | IAdherencePatternRepository | Contrato de persistencia del agregado AdherencePattern | `save(pattern)`, `findByOlderAdultId(id): List<AdherencePattern>` | Implementado en Infrastructure |
| Domain Service | AdherenceTolerancePolicy | Determinar si una toma confirmada se clasifica como a tiempo o tardía según su horario programado y el momento de confirmación | `classify(scheduledAt, resolvedAt): IntakeOutcomeStatus` | Consultado por AdherenceLedger al absorber una actualización de historial (US-33) |
| Domain Service | AdherencePatternDetectionService | Analizar el historial acumulado de un AdherenceLedger y determinar si las omisiones recurrentes cumplen el criterio de recurrencia configurado para identificar o reforzar un patrón | `detect(ledger, criteria): Optional<AdherencePattern>` | Consultado por DetectAdherencePatternCommandHandler (TS-10) |
| Domain Service | OmissionRiskEstimationService | Estimar el nivel de riesgo de futuras omisiones para un patrón relevante | `estimate(pattern): OmissionRiskLevel` | Consultado por DetectAdherencePatternCommandHandler cuando `AdherencePattern.isRelevant()` |
| Domain Service | AdherenceInsightGenerationService | Generar el Insight y, cuando corresponde, la Recommendation orientativa asociada a un patrón con riesgo relevante | `generate(pattern): Insight`, `recommend(pattern): Optional<Recommendation>` | Consultado por DetectAdherencePatternCommandHandler cuando `AdherencePattern.isRiskRelevant()` (US-34) |

#### 2.6.2.2. Interface Layer

**Sub-capa REST - Resources:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Resource | WeeklyAdherenceSummaryResource | Representar el resumen semanal de adherencia consultado por el familiar (US-08) |
| Resource | AdherenceHistoryResource | Representar los indicadores de adherencia calculados para un periodo solicitado (US-32) |
| Resource | AdherenceInsightResource | Representar un patrón detectado junto con su riesgo estimado, su insight y su recomendación asociada, cuando existen (US-09, US-34) |

**Sub-capa REST - Transform:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Assembler | AdherenceSnapshotResourceFromEntityAssembler | Convertir un AdherenceSnapshot en WeeklyAdherenceSummaryResource o AdherenceHistoryResource según la consulta |
| Assembler | AdherencePatternResourceFromEntityAssembler | Convertir un AdherencePattern en AdherenceInsightResource |

**Sub-capa REST - Controllers:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Controller | AdherenceSummariesController | Exponer el resumen semanal y la consulta del historial de adherencia por periodo, enrutado desde el API Gateway (US-08, US-32) |
| Controller | AdherenceInsightsController | Exponer los patrones detectados, el riesgo estimado y las recomendaciones orientativas asociadas (US-09, US-34) |

**Sub-capa Domain Event Listeners:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Consumer | IntakeConfirmedEventConsumer | Escuchar el evento `IntakeConfirmed` publicado por Ejecución de tomas para actualizar el historial dentro del AdherenceLedger correspondiente |
| Consumer | IntakeOmittedEventConsumer | Escuchar el evento `IntakeOmitted` publicado por Omisión y escalamiento para registrar la omisión dentro del historial |

Este Bounded Context expone además una interfaz pública de consulta invocada directamente, dentro del mismo proceso, por Seguimiento familiar mediante `IAdherenceSummaryPort`, sin pasar por el API Gateway.

#### 2.6.2.3. Application Layer

**Sub-capa Internal - CommandServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | ConsolidateWeeklyPeriodCommandHandler | Cerrar el periodo semanal vigente del adulto mayor sobre el AdherenceLedger correspondiente, dejándolo listo para el cálculo de adherencia ("Consolidar semana") |
| CommandHandler | CalculateAdherenceRateCommandHandler | Calcular el AdherenceSnapshot del periodo recién consolidado, almacenarlo como AdherencePeriodSnapshot y publicar `AdherenceRateCalculated` ("Calcular adherencia", US-08, US-32) |
| CommandHandler | DetectAdherencePatternCommandHandler | Ejecutar AdherencePatternDetectionService sobre las omisiones recurrentes del historial; al crear o reforzar un AdherencePattern publica `AdherencePatternDetected` y, cuando el patrón resulta relevante, invoca en cascada a OmissionRiskEstimationService (publicando `OmissionRiskEstimated`) y, si el riesgo resulta relevante, a AdherenceInsightGenerationService (publicando `AdherenceInsightPublished`) ("Detectar patrón", TS-10, US-09, US-34) |

**Sub-capa Internal - QueryServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| QueryHandler | GetWeeklyAdherenceSummaryQueryHandler | Obtener el AdherenceSnapshot del periodo semanal vigente del adulto mayor, calculándolo al vuelo si aún no fue consolidado (US-08); invocado también dentro del mismo proceso por Seguimiento familiar mediante `IAdherenceSummaryPort.getWeeklySummary(olderAdultId)` |
| QueryHandler | GetAdherenceHistoryQueryHandler | Obtener los AdherencePeriodSnapshot ya calculados para los distintos periodos solicitados por el familiar (US-32) |
| QueryHandler | ListAdherenceInsightsQueryHandler | Obtener los AdherencePattern vigentes junto con su riesgo estimado, su Insight y su Recommendation asociada, cuando existen (US-09, US-34) |

**Sub-capa Internal - EventServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| EventHandler | IntakeConfirmedEventHandler | Traducir `IntakeConfirmed` en la actualización del AdherenceLedger correspondiente mediante `absorbHistoryUpdate()` |
| EventHandler | IntakeOmittedEventHandler | Traducir `IntakeOmitted` en el registro de la omisión mediante `registerOmitted()` |

**Sub-capa Internal - OutboundServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Service | IDomainEventPublisher | Puerto para publicar dentro del mismo proceso los eventos `AdherenceRateCalculated`, `AdherencePatternDetected`, `OmissionRiskEstimated` y `AdherenceInsightPublished`; consumidos por Seguimiento familiar |

#### 2.6.2.4. Infrastructure Layer

**Sub-capa Persistence (PostgreSQL):**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | AdherenceLedgerRepository | Implementación de IAdherenceLedgerRepository mediante Spring Data JPA; persiste AdherenceLedger junto con sus IntakeOutcomeRecord y AdherencePeriodSnapshot |
| Repository | AdherencePatternRepository | Implementación de IAdherencePatternRepository mediante Spring Data JPA; persiste AdherencePattern junto con su riesgo estimado, su Insight y su Recommendation |

**Sub-capa Scheduled Processing:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Scheduler | WeeklyConsolidationScheduler | Ejecutar semanalmente ConsolidateWeeklyPeriodCommandHandler seguido de CalculateAdherenceRateCommandHandler para cada adulto mayor con historial activo ("Semana cerrada") |
| Scheduler | AdherencePatternDetectionScheduler | Ejecutar periódicamente DetectAdherencePatternCommandHandler como respaldo sobre los adultos mayores con historial reciente, además de la ejecución reactiva inmediatamente después de cada omisión registrada (TS-10) |

**Sub-capa Domain Events:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Listener | IntakeConfirmedEventListener | Registra IntakeConfirmedEventConsumer como manejador del evento en memoria publicado por Ejecución de tomas |
| Listener | IntakeOmittedEventListener | Registra IntakeOmittedEventConsumer como manejador del evento en memoria publicado por Omisión y escalamiento |
| Publisher | AdherenceDomainEventPublisher | Implementación de IDomainEventPublisher mediante eventos de aplicación en memoria; publica `AdherenceRateCalculated`, `AdherencePatternDetected`, `OmissionRiskEstimated` y `AdherenceInsightPublished` para Seguimiento familiar |

#### 2.6.2.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo **Adherence Analytics BC** dentro del container Backend. `IntakeConfirmedEventListener` e `IntakeOmittedEventListener` reciben los eventos publicados por Ejecución de tomas y por Omisión y escalamiento, respectivamente, y activan sus Consumers y EventHandlers correspondientes para actualizar el agregado `AdherenceLedger` mediante `AdherenceLedgerRepository`. `WeeklyConsolidationScheduler` ejecuta semanalmente el cierre de periodo y el cálculo de adherencia, publicando `AdherenceRateCalculated`. `AdherencePatternDetectionScheduler`, junto con la activación reactiva tras cada omisión, ejecuta `AdherencePatternDetectionService`, que crea o refuerza un `AdherencePattern` mediante `AdherencePatternRepository` y publica `AdherencePatternDetected`; cuando el patrón es relevante, `OmissionRiskEstimationService` estima su riesgo (`OmissionRiskEstimated`) y, si el riesgo resulta relevante, `AdherenceInsightGenerationService` genera el insight y la recomendación (`AdherenceInsightPublished`). `AdherenceSummariesController` y `AdherenceInsightsController` exponen las consultas hacia el familiar, mientras que `AdherenceDomainEventPublisher` publica en memoria los cuatro eventos para Seguimiento familiar.

![AdherenceAnalyticsComponents.png](assets/AdherenceAnalyticsComponents.png)

*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Analítica de adherencia.*

#### 2.6.2.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.2.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases del Domain Layer presenta dos aggregate roots independientes. `AdherenceLedger` mantiene, en relación de composición (1 a 0..*), el historial de `IntakeOutcomeRecord` y los periodos ya cerrados como `AdherencePeriodSnapshot`, cada uno con su `AdherenceSnapshot` calculado. `AdherencePattern` conserva un ciclo de vida propio, ya que un patrón detectado puede persistir, reforzarse, estimar su riesgo o dejar de tener evidencia suficiente independientemente de que continúen llegando nuevos resultados de tomas; sin embargo, referencia mediante identificador (`adherenceLedgerId`) al `AdherenceLedger` sobre el cual fue detectado, dejando explícita su trazabilidad sin que ambos agregados deban modificarse dentro de la misma transacción. `AdherencePattern` compone además los Value Objects `TimeSlot`, `Insight` y `Recommendation`, y utiliza la enumeración `OmissionRiskLevel`. Se incluyen `IAdherenceLedgerRepository`, `IAdherencePatternRepository`, `AdherenceTolerancePolicy`, `AdherencePatternDetectionService`, `OmissionRiskEstimationService` y `AdherenceInsightGenerationService`, manteniendo la lógica de clasificación, detección de patrones, estimación de riesgo y generación de insights independiente de PostgreSQL y de los procesos programados.

![adherenceanalyticsPlantUML.png](assets/adherenceanalyticsPlantUML.png)

*Figura. Domain Layer Class Diagram del Bounded Context Analítica de adherencia.*

##### 2.6.2.6.2. Bounded Context Database Design Diagram

Las tablas de este Bounded Context se encuentran dentro de la misma instancia PostgreSQL utilizada por Tata, pero conservan la propiedad lógica de sus datos dentro de Analítica de adherencia. Las referencias `intake_id` y `older_adult_id` se mantienen como identificadores lógicos, sin foreign keys físicas hacia Ejecución de tomas, Omisión y escalamiento ni Vínculo de cuidado.

![DatabaseDesignAdherence.png](assets/DatabaseDesignAdherence.png)

*Figura. Database Design Diagram del Bounded Context Analítica de adherencia.*

**ADHERENCE_LEDGERS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del historial acumulado |
| older_adult_id | Referencia lógica al adulto mayor (sin FK física) |
| created_at / updated_at | Fechas de auditoría |

**INTAKE_OUTCOME_RECORDS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del registro |
| adherence_ledger_id (FK → ADHERENCE_LEDGERS.id) | Historial al que pertenece |
| intake_id | Referencia lógica a la toma en Ejecución de tomas (sin FK física) |
| scheduled_at | Horario programado de la toma |
| resolved_at | Fecha de confirmación; nullable cuando la toma fue omitida |
| status | Clasificación: CONFIRMED, LATE u OMITTED |
| created_at | Fecha de registro |

**ADHERENCE_PERIOD_SNAPSHOTS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del periodo consolidado |
| adherence_ledger_id (FK → ADHERENCE_LEDGERS.id) | Historial al que pertenece |
| period_start / period_end | Rango del periodo semanal calculado |
| scheduled_count / confirmed_count / late_count / omitted_count | Conteos utilizados para el cálculo de la tasa |
| adherence_rate | Porcentaje de cumplimiento calculado para el periodo |
| closed_at | Fecha en la que se consolidó el periodo y se calculó la tasa |

**ADHERENCE_PATTERNS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del patrón |
| adherence_ledger_id (FK → ADHERENCE_LEDGERS.id) | Historial a partir del cual fue detectado el patrón |
| time_slot | Franja horaria recurrente asociada al patrón |
| occurrences | Número de ocurrencias que sustentan el patrón |
| risk_level | Estimación de riesgo: LOW, MODERATE o HIGH; nullable hasta que el patrón resulta relevante |
| risk_estimated_at | Fecha de estimación del riesgo; nullable |
| insight_description | Hallazgo obtenido a partir del análisis; nullable hasta que el riesgo resulta relevante |
| recommendation_text | Recomendación orientativa; nullable cuando no existe evidencia suficiente |
| insight_published_at | Fecha de publicación del insight; nullable |
| detected_at / updated_at | Fechas de detección y de última actualización |

Relaciones: ADHERENCE_LEDGERS (1) - (N) INTAKE_OUTCOME_RECORDS; ADHERENCE_LEDGERS (1) - (N) ADHERENCE_PERIOD_SNAPSHOTS; ADHERENCE_LEDGERS (1) - (N) ADHERENCE_PATTERNS. Aunque `AdherencePattern` conserva su propio ciclo de vida como aggregate root, la foreign key hacia `ADHERENCE_LEDGERS` deja explícita la trazabilidad del historial que originó cada patrón, sin que ambas tablas deban modificarse dentro de la misma transacción.


### 2.6.3. Bounded Context: Identidad y suscripción

El Bounded Context **Identidad y suscripción** (**Identity & Subscription BC**) concentra las responsabilidades relacionadas con la existencia, acceso y habilitación de las cuentas dentro de Tata. Se implementa como un módulo del backend único y administra el registro de cuentas, la verificación del correo del familiar, el acceso mediante credenciales, el PIN simplificado del adulto mayor y el estado de los planes y suscripciones asociados.

La cuenta del familiar permanece pendiente hasta completar la verificación de correo. Una vez cumplidas las condiciones de habilitación, el contexto publica el evento `AccountEnabled`, utilizado por Vínculo de cuidado para continuar con los procesos que requieren una cuenta habilitada y por Accesibilidad y preferencias para inicializar la configuración del usuario. El servicio externo de correo se mantiene aislado mediante un Anti-Corruption Layer. La gestión del consentimiento específico para establecer el vínculo entre familiar y adulto mayor permanece dentro de Vínculo de cuidado, evitando duplicar esa regla en este contexto.

#### 2.6.3.1. Domain Layer

**Sub-capa Model - Aggregates:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | Account | Representar la cuenta de acceso a Tata y controlar su habilitación, credenciales y suscripciones | `id`, `type`, `status`, `email`, `emailVerification`, `credentials: List<AccessCredential>`, `subscriptions: List<Subscription>` - `requestEmailVerification()`, `verifyEmail()`, `enable()`, `registerCredential()`, `registerFailedAttempt()`, `activateSubscription()`, `changeSubscription()`, `hasCapability()` | Contiene EmailVerification, AccessCredential y Subscription; publica AccountEnabled cuando la cuenta queda habilitada |
| Aggregate Root | Plan | Representar una modalidad disponible de Tata y las capacidades habilitadas por ella | `id`, `code`, `name`, `status`, `capabilities: List<PlanCapability>` - `supports()`, `activate()`, `deactivate()` | Es referenciado por Subscription mediante `planId`; permite resolver las capacidades asociadas a una cuenta |
| Entity | EmailVerification | Mantener el ciclo de vida de una verificación de correo hasta su consumo o expiración | `id`, `tokenHash`, `expiresAt`, `verifiedAt` - `isValid()`, `verify()` | Entidad perteneciente a Account; se utiliza durante US-11 |
| Entity | AccessCredential | Representar una credencial de acceso y controlar intentos fallidos o bloqueo temporal | `id`, `type`, `secretHash`, `failedAttempts`, `lockedUntil` - `registerFailure()`, `resetFailures()`, `isLocked()` | Entidad perteneciente a Account; soporta el PIN del adulto mayor y las credenciales del familiar |
| Entity | Subscription | Representar la asociación vigente o histórica entre una cuenta y un plan | `id`, `planId`, `status`, `startedAt`, `changedAt` - `activate()`, `changePlan()`, `cancel()` | Entidad perteneciente a Account; referencia un Plan dentro del mismo Bounded Context |

**Sub-capa Model - Value Objects:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | EmailAddress | Encapsular una dirección de correo válida utilizada por las cuentas que requieren verificación | `value` - `isValid()` | Usado por Account |
| Value Object | PlanCapability | Representar una capacidad habilitada por un plan | `code`, `name` | Compuesto por Plan; consultado al verificar funcionalidades disponibles |
| Enumeration | AccountType | Diferenciar los tipos de cuenta utilizados por Tata | `FAMILY`, `OLDER_ADULT` | Usado por Account |
| Enumeration | AccountStatus | Representar el estado de habilitación de la cuenta | `PENDING_VERIFICATION`, `ENABLED`, `LOCKED`, `DISABLED` | Controla las operaciones permitidas sobre Account |
| Enumeration | CredentialType | Identificar el mecanismo de acceso asociado a una credencial | `PASSWORD`, `PIN` | Usado por AccessCredential |
| Enumeration | SubscriptionStatus | Representar el estado de una suscripción | `ACTIVE`, `INACTIVE`, `CANCELLED` | Usado por Subscription |
| Enumeration | PlanStatus | Representar la disponibilidad de un plan | `ACTIVE`, `INACTIVE` | Usado por Plan |

**Sub-capa Services y Repositories:**

| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Interface | IAccountRepository | Contrato de persistencia del agregado Account | `save(account)`, `findById(id): Account`, `findByEmail(email): Account` | Implementado en Infrastructure |
| Interface | IPlanRepository | Contrato de persistencia del catálogo de planes | `findById(id): Plan`, `findActive(): List<Plan>` | Implementado en Infrastructure |
| Factory | AccountFactory | Crear una cuenta familiar pendiente de verificación o una cuenta de adulto mayor preparada para registrar su credencial de acceso | `createFamily(email): Account`, `createOlderAdult(): Account` | Usado por RegisterFamilyAccountCommandHandler y los flujos de aprovisionamiento correspondientes |
| Domain Service | AccountAccessPolicy | Evaluar si una cuenta puede iniciar sesión considerando su estado y los bloqueos de seguridad | `canAuthenticate(account, now): boolean` | Consultado por los handlers de autenticación |

#### 2.6.3.2. Interface Layer

**Sub-capa REST - Resources:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Resource | RegisterFamilyAccountResource | Representar los datos necesarios para crear la cuenta del familiar (US-10) |
| Resource | VerifyEmailResource | Representar la verificación de correo del familiar (US-11) |
| Resource | SignInResource | Representar las credenciales utilizadas para iniciar una sesión |
| Resource | RegisterPinResource | Representar el PIN corto que el adulto mayor registra para acceder a Tata (US-01) |
| Resource | SubscriptionResource | Representar el plan y el estado de la suscripción de una cuenta (US-44) |
| Resource | ChangeSubscriptionResource | Representar la selección o cambio de plan solicitado por el familiar (US-45) |
| Resource | PlanResource | Representar un plan disponible y sus capacidades (TS-14) |

**Sub-capa REST - Transform:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Assembler | AccountResourceFromEntityAssembler | Convertir Account en la representación REST correspondiente |
| Assembler | RegisterFamilyAccountCommandFromResourceAssembler | Convertir RegisterFamilyAccountResource en RegisterFamilyAccountCommand |
| Assembler | VerifyEmailCommandFromResourceAssembler | Convertir VerifyEmailResource en VerifyEmailCommand |
| Assembler | ChangeSubscriptionCommandFromResourceAssembler | Convertir ChangeSubscriptionResource en ChangeSubscriptionCommand |
| Assembler | SubscriptionResourceFromEntityAssembler | Convertir la suscripción activa y su plan en SubscriptionResource |

**Sub-capa REST - Controllers:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Controller | AccountsController | Exponer operaciones de registro y verificación de cuentas (US-10, US-11), enrutadas desde el API Gateway |
| Controller | SessionsController | Exponer el inicio de sesión del familiar y la autenticación mediante PIN del adulto mayor (US-01, TS-01, TS-07) |
| Controller | SubscriptionsController | Exponer la consulta del plan actual, el catálogo disponible y la activación o cambio de suscripción (US-44, US-45, TS-14) |

Este Bounded Context no requiere Consumers de eventos provenientes de otros módulos en la versión actual. Su colaboración principal hacia otros contextos se produce mediante el evento `AccountEnabled`.

#### 2.6.3.3. Application Layer

**Sub-capa Internal - CommandServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | RegisterFamilyAccountCommandHandler | Crear una cuenta familiar en estado `PENDING_VERIFICATION` evitando correos duplicados (US-10, TS-07) |
| CommandHandler | VerifyEmailCommandHandler | Validar una verificación vigente, marcar el correo como verificado y habilitar la cuenta cuando corresponda (US-11) |
| CommandHandler | RegisterPinCommandHandler | Registrar de forma segura el PIN corto del adulto mayor habilitado (US-01) |
| CommandHandler | AuthenticateFamilyCommandHandler | Validar las credenciales de una cuenta familiar habilitada y solicitar una sesión válida (TS-07) |
| CommandHandler | AuthenticateWithPinCommandHandler | Validar el PIN del adulto mayor, controlar intentos fallidos y solicitar una sesión válida (US-01, TS-01) |
| CommandHandler | ChangeSubscriptionCommandHandler | Activar o cambiar el plan asociado a la cuenta y actualizar sus capacidades disponibles (US-45, TS-14) |

**Sub-capa Internal - QueryServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| QueryHandler | GetAccountQueryHandler | Obtener la información necesaria de una cuenta autenticada |
| QueryHandler | GetCurrentSubscriptionQueryHandler | Obtener el plan, estado y capacidades de la suscripción actual (US-44) |
| QueryHandler | ListAvailablePlansQueryHandler | Obtener el catálogo de planes activos y sus capacidades (TS-14) |

**Sub-capa Internal - OutboundServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Service | IEmailVerificationPort | Puerto para solicitar el envío de mensajes de verificación sin acoplar el dominio al proveedor de correo |
| Service | ICredentialHashingPort | Puerto para generar y verificar representaciones seguras de credenciales sin exponer el mecanismo criptográfico al dominio |
| Service | ISessionTokenPort | Puerto para generar una sesión válida después de una autenticación satisfactoria |
| Service | IDomainEventPublisher | Puerto para publicar `AccountEnabled` dentro del mismo proceso; el evento es consumido por Vínculo de cuidado y Accesibilidad y preferencias |

#### 2.6.3.4. Infrastructure Layer

**Sub-capa Persistence (PostgreSQL):**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | AccountRepository | Implementación de IAccountRepository mediante Spring Data JPA; persiste Account junto con EmailVerification, AccessCredential y Subscription |
| Repository | PlanRepository | Implementación de IPlanRepository mediante Spring Data JPA; persiste el catálogo de Plan y sus PlanCapability |

**Sub-capa Security:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Adapter | CredentialHashingAdapter | Implementación de ICredentialHashingPort mediante el mecanismo de codificación configurado en Spring Security |
| Adapter | SessionTokenAdapter | Implementación de ISessionTokenPort; genera la representación de sesión utilizada por las aplicaciones móviles |

**Sub-capa External Services:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Adapter | EmailVerificationAdapter | Implementación de IEmailVerificationPort; actúa como Anti-Corruption Layer frente al servicio externo de correo y traduce el contrato del proveedor a los conceptos de verificación de Tata |

**Sub-capa Domain Events:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Publisher | IdentityDomainEventPublisher | Implementación de IDomainEventPublisher mediante eventos de aplicación en memoria; publica `AccountEnabled` para los módulos del mismo backend |

#### 2.6.3.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo **Identity & Subscription BC** dentro del container Backend. `AccountsController`, `SessionsController` y `SubscriptionsController` reciben las peticiones enrutadas por el API Gateway e invocan los Command/Query Handlers correspondientes. Estos operan sobre los agregados `Account` y `Plan` mediante `AccountRepository` y `PlanRepository`. La verificación de correo se realiza mediante `EmailVerificationAdapter`, que actúa como Anti-Corruption Layer frente al servicio externo de correo. La autenticación utiliza `CredentialHashingAdapter` y `SessionTokenAdapter`. Finalmente, `IdentityDomainEventPublisher` publica en memoria el evento `AccountEnabled`, consumido por Vínculo de cuidado y Accesibilidad y preferencias.

![Component Diagram de Identidad y suscripción](assets/bcidentity&subscription.png)

*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Identidad y suscripción.*

#### 2.6.3.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.3.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases del Domain Layer presenta a `Account` como aggregate root, en relaciones de composición con `EmailVerification`, `AccessCredential` y `Subscription`. `Account` utiliza los Value Objects y enumeraciones necesarios para representar el correo, el tipo de cuenta y su estado. `Plan` se mantiene como un segundo aggregate root porque su catálogo posee un ciclo de vida independiente y puede ser compartido por múltiples suscripciones. Se incluyen `IAccountRepository`, `IPlanRepository`, `AccountFactory` y `AccountAccessPolicy`, manteniendo la lógica de acceso y habilitación independiente de PostgreSQL, Spring Security y del proveedor externo de correo.

![Class Diagram del Domain Layer de Identidad y suscripción](assets/identity&subscriptionPlantUML.png)

*Figura. Domain Layer Class Diagram del Bounded Context Identidad y suscripción.*

##### 2.6.3.6.2. Bounded Context Database Design Diagram

Las tablas de este Bounded Context se encuentran dentro de la misma instancia PostgreSQL utilizada por Tata, pero mantienen la propiedad lógica de sus datos dentro de Identidad y suscripción. No se definen foreign keys físicas hacia Vínculo de cuidado ni hacia otros módulos. Las integraciones externas de correo tampoco forman parte del esquema relacional.

![Database Design Diagram de Identidad y suscripción](assets/identity&subscriptionDBmodel.png)

*Figura. Database Design Diagram del Bounded Context Identidad y suscripción.*

**ACCOUNTS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único de la cuenta |
| account_type | Tipo de cuenta: FAMILY u OLDER_ADULT |
| email | Correo asociado cuando corresponde; nullable para cuentas que utilizan únicamente acceso simplificado |
| status | Estado: PENDING_VERIFICATION, ENABLED, LOCKED o DISABLED |
| email_verified_at | Fecha de verificación del correo; nullable |
| created_at / updated_at | Fechas de auditoría |

**EMAIL_VERIFICATIONS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador de la verificación |
| account_id (FK → ACCOUNTS.id) | Cuenta a la que pertenece |
| token_hash | Representación segura del token de verificación |
| expires_at | Fecha de expiración |
| verified_at | Fecha de consumo correcto; nullable |
| created_at | Fecha de creación |

**ACCESS_CREDENTIALS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador de la credencial |
| account_id (FK → ACCOUNTS.id) | Cuenta a la que pertenece |
| credential_type | PASSWORD o PIN |
| secret_hash | Representación segura de la credencial |
| failed_attempts | Número de intentos fallidos consecutivos |
| locked_until | Fecha hasta la cual el acceso permanece bloqueado; nullable |
| created_at / updated_at | Fechas de auditoría |

**PLANS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador del plan |
| code | Código único del plan |
| name | Nombre comercial |
| status | ACTIVE o INACTIVE |
| created_at / updated_at | Fechas de auditoría |

**PLAN_CAPABILITIES**

| Columna | Descripción |
| --- | --- |
| plan_id (PK, FK → PLANS.id) | Plan al que pertenece la capacidad |
| capability_code (PK) | Código de la capacidad habilitada |
| name | Nombre descriptivo de la capacidad |

**SUBSCRIPTIONS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador de la suscripción |
| account_id (FK → ACCOUNTS.id) | Cuenta propietaria |
| plan_id (FK → PLANS.id) | Plan asociado |
| status | ACTIVE, INACTIVE o CANCELLED |
| started_at | Fecha de activación |
| changed_at | Fecha del último cambio de plan; nullable |
| created_at / updated_at | Fechas de auditoría |

Relaciones: ACCOUNTS (1) - (N) EMAIL_VERIFICATIONS; ACCOUNTS (1) - (N) ACCESS_CREDENTIALS; ACCOUNTS (1) - (N) SUBSCRIPTIONS; PLANS (1) - (N) PLAN_CAPABILITIES; PLANS (1) - (N) SUBSCRIPTIONS.


### 2.6.4. Bounded Context: Vínculo de cuidado

El Bounded Context **Vínculo de cuidado** (**Care Link BC**) administra la relación autorizada entre un familiar o cuidador y un adulto mayor. Se implementa como un módulo dentro del backend único de Tata y concentra las reglas relacionadas con el registro del perfil del adulto mayor, la generación y vigencia del código de vinculación, la aceptación de la solicitud, el consentimiento, la confirmación del vínculo y la consulta de su estado.

Su responsabilidad comienza cuando un familiar con una cuenta habilitada registra el perfil del adulto mayor. A partir de este perfil puede generarse un `LinkingCode` temporal para iniciar la vinculación. El código solo puede utilizarse mientras se encuentre vigente y no haya sido consumido. La relación no se considera autorizada hasta que el adulto mayor registra su consentimiento y el vínculo queda confirmado. Una vez confirmado, otros Bounded Contexts pueden consultar si un familiar está autorizado para operar sobre un adulto mayor. Gestión del tratamiento utiliza esta capacidad antes de permitir la configuración de un tratamiento, mientras Seguimiento familiar puede consultar la relación y el contacto del adulto mayor.

#### 2.6.4.1. Domain Layer

**Sub-capa Model - Aggregates:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | OlderAdultProfile | Representar el perfil de cuidado del adulto mayor registrado dentro de Tata | `id`, `registeredByCaregiverId`, `basicData`, `emergencyContact`, `createdAt` - `updateBasicData()`, `associateEmergencyContact()` | Es referenciado por CareLink mediante `olderAdultId`; conserva el contacto de emergencia |
| Aggregate Root | CareLink | Representar y proteger el ciclo de vida de la relación autorizada entre familiar y adulto mayor | `id`, `caregiverId`, `olderAdultId`, `status`, `linkingCode`, `consent`, `confirmedAt` - `generateCode()`, `accept()`, `registerConsent()`, `confirm()`, `isActive()` | Referencia lógicamente a las cuentas del familiar y adulto mayor; su estado es consultado por Gestión del tratamiento y Seguimiento familiar |

**Sub-capa Model - Value Objects:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | OlderAdultBasicData | Encapsular los datos básicos utilizados para crear el perfil de cuidado | `fullName`, `birthDate` | Usado por OlderAdultProfile |
| Value Object | LinkingCode | Encapsular el código temporal de vinculación y su vigencia | `value`, `expiresAt`, `usedAt` - `isValid(now)`, `markUsed()` | Usado por CareLink |
| Value Object | Consent | Representar la aceptación explícita del adulto mayor para establecer el vínculo | `accepted`, `recordedAt` - `isGranted()` | Usado por CareLink |
| Value Object | EmergencyContact | Encapsular la información de contacto disponible ante una situación que requiera mayor atención | `name`, `relationship`, `phone` | Usado por OlderAdultProfile |
| Enumeration | CareLinkStatus | Representar el estado de la relación de cuidado | `PENDING`, `AWAITING_CONSENT`, `CONFIRMED`, `REVOKED` | Controla las transiciones de CareLink |

**Sub-capa Services y Repositories:**

| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Factory | OlderAdultProfileFactory | Crear el perfil inicial de un adulto mayor asociado al familiar que realiza el registro | `create(caregiverId, basicData): OlderAdultProfile` | Usado por RegisterOlderAdultProfileCommandHandler |
| Factory | CareLinkFactory | Crear un vínculo pendiente entre un familiar y un adulto mayor | `createPending(caregiverId, olderAdultId): CareLink` | Usado por GenerateLinkingCodeCommandHandler |
| Domain Service | CareLinkConfirmationPolicy | Verificar que el código continúe vigente y que exista consentimiento antes de confirmar la relación | `canConfirm(careLink, now): boolean` | Consultado por ConfirmCareLinkCommandHandler |
| Interface | IOlderAdultProfileRepository | Contrato de persistencia del perfil del adulto mayor | `save(profile)`, `findById(id): OlderAdultProfile` | Implementado en Infrastructure |
| Interface | ICareLinkRepository | Contrato de persistencia del agregado CareLink | `save(link)`, `findById(id): CareLink`, `findByCode(code): CareLink`, `findActive(caregiverId, olderAdultId): CareLink` | Implementado en Infrastructure |
| Interface | IAccountStatusPort | Puerto para comprobar que la cuenta del familiar se encuentre habilitada antes de iniciar una vinculación | `isEnabled(userId): boolean` | Implementado en Infrastructure; consulta Identidad y suscripción dentro del mismo proceso |

#### 2.6.4.2. Interface Layer

**Sub-capa REST - Resources:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Resource | OlderAdultProfileResource | Representar el perfil de cuidado del adulto mayor |
| Resource | RegisterOlderAdultProfileResource | Representar la petición para registrar los datos básicos y el contacto de emergencia del adulto mayor |
| Resource | CareLinkResource | Representar el estado actual de un vínculo de cuidado |
| Resource | GenerateLinkingCodeResource | Representar la solicitud de generación de un código temporal |
| Resource | AcceptCareLinkResource | Representar la petición de aceptación de la vinculación mediante código |
| Resource | RegisterConsentResource | Representar la aceptación explícita del adulto mayor |

**Sub-capa REST - Transform:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Assembler | OlderAdultProfileResourceFromEntityAssembler | Convertir OlderAdultProfile en OlderAdultProfileResource |
| Assembler | CareLinkResourceFromEntityAssembler | Convertir CareLink en CareLinkResource |
| Assembler | RegisterOlderAdultProfileCommandFromResourceAssembler | Convertir RegisterOlderAdultProfileResource en RegisterOlderAdultProfileCommand |
| Assembler | AcceptCareLinkCommandFromResourceAssembler | Convertir AcceptCareLinkResource en AcceptCareLinkCommand |
| Assembler | RegisterConsentCommandFromResourceAssembler | Convertir RegisterConsentResource en RegisterConsentCommand |

**Sub-capa REST - Controllers:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Controller | OlderAdultsController | Exponer endpoints para registrar y consultar el perfil del adulto mayor, incluido su contacto de emergencia (US-12) |
| Controller | CareLinksController | Exponer endpoints para generar códigos, aceptar la vinculación, registrar consentimiento y consultar el estado del vínculo (US-02, US-13, TS-02) |

**Sub-capa Domain Event Listeners:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Consumer | AccountEnabledEventConsumer | Escuchar el evento `AccountEnabled` publicado por Identidad y suscripción como señal de que el usuario puede iniciar el proceso de vinculación |

La validación definitiva del estado de la cuenta se mantiene mediante `IAccountStatusPort`, evitando duplicar dentro de este Bounded Context el modelo completo de Identidad y suscripción.

#### 2.6.4.3. Application Layer

**Sub-capa Internal - CommandServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | RegisterOlderAdultProfileCommandHandler | Registrar el perfil de cuidado del adulto mayor y asociar, cuando corresponda, el contacto de emergencia (US-12) |
| CommandHandler | GenerateLinkingCodeCommandHandler | Crear un vínculo pendiente y generar un código temporal asociado al adulto mayor (US-02) |
| CommandHandler | AcceptCareLinkCommandHandler | Validar un código vigente y registrar la aceptación de la solicitud de vinculación (US-02, TS-02) |
| CommandHandler | RegisterConsentCommandHandler | Registrar el consentimiento explícito del adulto mayor (US-13) |
| CommandHandler | ConfirmCareLinkCommandHandler | Confirmar el vínculo cuando el código y el consentimiento cumplen las reglas de CareLinkConfirmationPolicy (US-02, US-13, TS-02) |
| CommandHandler | AssociateEmergencyContactCommandHandler | Asociar o actualizar el contacto de emergencia del perfil del adulto mayor (US-12) |

**Sub-capa Internal - QueryServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| QueryHandler | GetCareLinkStatusQueryHandler | Consultar el estado actual de un vínculo |
| QueryHandler | ValidateActiveCareLinkQueryHandler | Verificar si un familiar posee un vínculo confirmado con un adulto mayor; es utilizado por Gestión del tratamiento |
| QueryHandler | GetOlderAdultContactQueryHandler | Recuperar el contacto de emergencia asociado al adulto mayor; puede ser utilizado por Seguimiento familiar |

**Sub-capa Internal - EventServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| EventHandler | AccountEnabledEventHandler | Recibir `AccountEnabled` y habilitar el inicio del flujo de vinculación para el usuario sin importar el modelo interno de Identidad y suscripción |

**Sub-capa Internal - OutboundServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Service | IDomainEventPublisher | Puerto para publicar en memoria `OlderAdultProfileRegistered`, `LinkingCodeGenerated` y `CareLinkConfirmed` para los módulos interesados |

#### 2.6.4.4. Infrastructure Layer

**Sub-capa Persistence (PostgreSQL):**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | OlderAdultProfileRepository | Implementación de IOlderAdultProfileRepository mediante Spring Data JPA; persiste OlderAdultProfile y su contacto de emergencia |
| Repository | CareLinkRepository | Implementación de ICareLinkRepository mediante Spring Data JPA; persiste el vínculo, el código temporal, el consentimiento y su estado |

**Sub-capa Module Adapters:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Adapter | AccountStatusAdapter | Implementación de IAccountStatusPort; consulta directamente la interfaz pública del módulo Identidad y suscripción dentro del mismo proceso |

**Sub-capa Domain Events:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Listener | AccountEnabledEventListener | Registra AccountEnabledEventConsumer como manejador del evento en memoria publicado por Identidad y suscripción |
| Publisher | CareLinkDomainEventPublisher | Implementación de IDomainEventPublisher mediante eventos de aplicación en memoria; publica `OlderAdultProfileRegistered`, `LinkingCodeGenerated` y `CareLinkConfirmed` |

#### 2.6.4.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo **Care Link BC** dentro del container Backend. `OlderAdultsController` y `CareLinksController` reciben las peticiones enrutadas por el API Gateway y activan los Command/Query Handlers correspondientes. `AccountEnabledEventListener` recibe el evento publicado por Identidad y suscripción y lo entrega a `AccountEnabledEventConsumer`. Los casos de uso operan sobre los agregados `OlderAdultProfile` y `CareLink` mediante sus respectivos repositories. `AccountStatusAdapter` consulta el estado autorizado de la cuenta en Identidad y suscripción, mientras `CareLinkDomainEventPublisher` publica en memoria `CareLinkConfirmed`. La interfaz pública de consulta del BC es utilizada por Gestión del tratamiento para validar un vínculo activo y por Seguimiento familiar para recuperar la relación y el contacto del adulto mayor.

![Component Diagram de Vínculo de cuidado](assets/bccarelink.png)

*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Vínculo de cuidado.*

#### 2.6.4.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.4.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases del Domain Layer presenta a `OlderAdultProfile` y `CareLink` como aggregate roots con ciclos de vida independientes dentro del mismo Bounded Context. `OlderAdultProfile` utiliza `OlderAdultBasicData` y `EmergencyContact`, mientras `CareLink` utiliza `LinkingCode`, `Consent` y `CareLinkStatus` para controlar el proceso de vinculación. Se incluyen además `IOlderAdultProfileRepository`, `ICareLinkRepository`, `IAccountStatusPort`, `OlderAdultProfileFactory`, `CareLinkFactory` y `CareLinkConfirmationPolicy`, manteniendo las reglas del vínculo independientes de PostgreSQL y del modelo interno de Identidad y suscripción.

![Class Diagram del Domain Layer de Vínculo de cuidado](assets/carelinkPlantUML.png)

*Figura. Domain Layer Class Diagram del Bounded Context Vínculo de cuidado.*

##### 2.6.4.6.2. Bounded Context Database Design Diagram

Aunque la persistencia de Tata comparte una misma instancia de PostgreSQL, `registered_by_caregiver_id` y `caregiver_id` se conservan como referencias lógicas sin foreign keys físicas hacia Identidad y suscripción. Las foreign keys se utilizan únicamente entre tablas propias de Vínculo de cuidado, preservando el aislamiento lógico entre Bounded Contexts.

![Database Design Diagram de Vínculo de cuidado](assets/carelinkDBmodel.png)

*Figura. Database Design Diagram del Bounded Context Vínculo de cuidado.*

**OLDER_ADULT_PROFILES**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del perfil del adulto mayor |
| registered_by_caregiver_id | Identificador lógico del familiar que registró el perfil, sin FK física hacia Identidad y suscripción |
| full_name | Nombre del adulto mayor utilizado en su perfil de cuidado |
| birth_date | Fecha de nacimiento registrada en el perfil |
| emergency_contact_name | Nombre del contacto de emergencia; nullable |
| emergency_contact_relationship | Relación del contacto con el adulto mayor; nullable |
| emergency_contact_phone | Número de contacto disponible; nullable |
| created_at / updated_at | Fechas de auditoría |

**CARE_LINKS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del vínculo de cuidado |
| caregiver_id | Identificador lógico del familiar o cuidador, sin FK física hacia Identidad y suscripción |
| older_adult_id (FK → OLDER_ADULT_PROFILES.id) | Perfil del adulto mayor asociado al vínculo |
| status | Estado del vínculo: PENDING, AWAITING_CONSENT, CONFIRMED o REVOKED |
| linking_code | Código temporal utilizado para iniciar la vinculación |
| code_expires_at | Fecha y hora de expiración del código |
| code_used_at | Fecha y hora de utilización del código; nullable |
| consent_granted | Indica si el adulto mayor otorgó consentimiento |
| consent_recorded_at | Fecha y hora de registro del consentimiento; nullable |
| confirmed_at | Fecha y hora de confirmación del vínculo; nullable |
| created_at / updated_at | Fechas de auditoría |

Relación: OLDER_ADULT_PROFILES (1) - (N) CARE_LINKS.

### 2.6.5. Bounded Context: Gestión del tratamiento

Siguiendo el modelo de arquitectura **Clean Architecture** combinado con **Domain-Driven Design**, este Bounded Context (**Treatment Management BC**) se organiza en las capas Domain, Interface, Application e Infrastructure, y se implementa como un módulo dentro del backend único de Tata (sección 2.5.3.2). Gestión del tratamiento es responsable de definir la pauta operativa del adulto mayor: qué medicamentos debe tomar, en qué dosis, con qué frecuencia, en qué horarios y bajo qué instrucciones, además de la configuración de sus recordatorios (ver Bounded Context Canvas, sección 2.5.1.3). Su responsabilidad culmina en decidir cuándo un tratamiento queda completamente configurado y puede activarse; no administra la ejecución de cada toma individual, responsabilidad que pertenece a Ejecución de tomas, a quien notifica mediante el evento **Tratamiento activado**.

#### 2.6.5.1. Domain Layer

**Sub-capa Model - Aggregates:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | Treatment | Representar la pauta completa de un adulto mayor y garantizar que solo se active cuando su configuración esté completa | `id`, `olderAdultId`, `status` (Draft / Active / Paused), `medicationId`, `dose`, `frequency`, `scheduledTimes`, `instructions`, `reminderLeadMinutes` - `activate()`, `pause()`, `resume()` | Referencia al agregado independiente Medication; referencia al adulto mayor por identificador (Vínculo de cuidado) |
| Aggregate Root | Medication | Registrar el medicamento antes de configurar un tratamiento | `id`, `olderAdultId`, `name`, `presentation`, `active` - `deactivate()` | Treatment referencia medicationId; el snapshot de la pauta alimenta Intake |

**Sub-capa Model - Value Objects:**

| Tipo | Nombre | Propósito | Atributos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | Dose | Encapsular la cantidad y unidad de una dosis | `amount`, `unit` | Usado en Medication |
| Value Object | Frequency | Encapsular la periodicidad de una toma | `timesPerDay`, `intervalHours` | Usado en Medication |
| Value Object | IntakeTime | Representar un horario programado de toma | `hour`, `minute` | Usado en Medication (colección) |
| Value Object | Instructions | Encapsular las indicaciones de administración | `text` | Usado en Medication |
| Value Object | ReminderConfig | Encapsular la configuración de recordatorio de un medicamento | `enabled`, `leadTimeMinutes`, `notificationChannel` | Referencia conceptos del Shared Kernel Accesibilidad y preferencias (canal de notificación) |

**Sub-capa Services y Repositories:**

| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Interface | ICareLinkVerificationPort | Puerto de dominio para verificar que el familiar solicitante posea un vínculo de cuidado activo con el adulto mayor | `isAuthorized(familiarId, olderAdultId): boolean` | Implementado en Infrastructure; invoca en el mismo proceso a Vínculo de cuidado (relación Customer/Supplier, sección 2.5.2) |
| Factory | TreatmentFactory | Crear un nuevo Treatment en estado Draft asociado a un adulto mayor | `createDraft(olderAdultId): Treatment` | Usado por CreateTreatmentCommandHandler |
| Interface | ITreatmentRepository | Contrato de persistencia para el agregado Treatment | `save(treatment)`, `findById(id): Treatment`, `findByOlderAdultId(id): List<Treatment>` | Implementado en la capa Infrastructure |

#### 2.6.5.2. Interface Layer

**Sub-capa REST - Resources:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Resource | TreatmentResource | Representar un tratamiento completo con sus medicamentos para el cliente |
| Resource | CreateTreatmentResource | Representar la petición para crear un tratamiento |
| Resource | RegisterMedicationResource | Representar la petición para registrar un medicamento (dosis, frecuencia, horarios, instrucciones) |
| Resource | ConfigureReminderResource | Representar la petición para configurar los recordatorios de un medicamento |

**Sub-capa REST - Transform:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Assembler | TreatmentResourceFromEntityAssembler | Convertir la entidad Treatment en TreatmentResource |
| Assembler | CreateTreatmentCommandFromResourceAssembler | Convertir CreateTreatmentResource en CreateTreatmentCommand |
| Assembler | RegisterMedicationCommandFromResourceAssembler | Convertir RegisterMedicationResource en RegisterMedicationCommand |

**Sub-capa REST - Controllers:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Controller | TreatmentsController | Exponer endpoints para crear, consultar, activar y pausar tratamientos (US-14, US-18, US-19), enrutados desde el API Gateway hacia este módulo |
| Controller | MedicationsController | Exponer endpoints para registrar, editar, desactivar y configurar medicamentos (US-03, US-04, US-15, US-16, US-17) |

Este Bounded Context no requiere Consumers de eventos en esta versión, ya que no reacciona a eventos publicados por otros módulos; únicamente invoca de forma síncrona y en el mismo proceso al módulo Vínculo de cuidado mediante `ICareLinkVerificationPort` (no existe bus de mensajes externo en la arquitectura actual, sección 2.5.3.2).

#### 2.6.5.3. Application Layer

**Sub-capa Internal - CommandServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | CreateTreatmentCommandHandler | Crear un tratamiento en estado Draft (US-14) |
| CommandHandler | RegisterMedicationCommandHandler | Registrar un medicamento dentro de un tratamiento (US-03) |
| CommandHandler | EditMedicationCommandHandler | Editar los datos de un medicamento (US-04) |
| CommandHandler | DeactivateMedicationCommandHandler | Desactivar un medicamento sin perder su historial (US-04) |
| CommandHandler | DefineDoseAndFrequencyCommandHandler | Definir dosis y frecuencia de un medicamento (US-15) |
| CommandHandler | ConfigureScheduleCommandHandler | Configurar horarios e instrucciones de un medicamento (US-16) |
| CommandHandler | ConfigureRemindersCommandHandler | Configurar los recordatorios de un tratamiento (US-17) |
| CommandHandler | ActivateTreatmentCommandHandler | Activar un tratamiento validando `isComplete()` y publicar el evento de dominio `TreatmentActivated` (US-18) |
| CommandHandler | PauseTreatmentCommandHandler | Pausar un tratamiento activo sin eliminar su historial (US-18) |

**Sub-capa Internal - QueryServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| QueryHandler | GetTreatmentDetailQueryHandler | Obtener el detalle completo de un tratamiento (US-19) |

**Sub-capa Internal - OutboundServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Service | IDomainEventPublisher | Puerto para publicar el evento de dominio `TreatmentActivated` dentro del mismo proceso; según el Domain Message Flow de la sección 2.5.1.2, es consumido por el módulo Ejecución de tomas para programar las tomas correspondientes |

#### 2.6.5.4. Infrastructure Layer

**Sub-capa Persistence (PostgreSQL):**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | TreatmentRepository | Implementación de ITreatmentRepository (Spring Data JPA); persiste Treatment; Medication tiene repositorio y agregado independientes en la base de datos PostgreSQL central, en las tablas propias de este Bounded Context |

**Sub-capa Module Adapters:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Adapter | CareLinkVerificationAdapter | Implementación de ICareLinkVerificationPort; invoca directamente, dentro del mismo proceso, la interfaz pública expuesta por el módulo Vínculo de cuidado |

**Sub-capa Domain Events:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Publisher | TreatmentDomainEventPublisher | Implementación de IDomainEventPublisher mediante el mecanismo de eventos de aplicación en memoria (por ejemplo, `ApplicationEventPublisher` de Spring); publica `TreatmentActivated` para que otros módulos del mismo backend lo escuchen |

#### 2.6.5.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo **Treatment Management BC** dentro del container Backend, mostrando cómo `TreatmentsController` y `MedicationsController` reciben las peticiones enrutadas por el API Gateway, invocan a los Command/Query Handlers de la capa Application, estos operan sobre el agregado `Treatment` (capa Domain) a través de `TreatmentRepository`, y cómo `CareLinkVerificationAdapter` invoca en el mismo proceso al módulo Vínculo de cuidado. Se incluye también la publicación en memoria del evento `TreatmentActivated`, consumido por Ejecución de tomas.

![Component Diagram de Gestión del tratamiento](assets/bctreatment.png)

*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Gestión del tratamiento.*

#### 2.6.5.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.5.6.1. Bounded Context Domain Layer Class Diagrams

El modelo implementado contiene dos agregados independientes: `Medication`, registrado primero, y `Treatment`, que referencia `medicationId` y posee la pauta con múltiples `scheduledTimes`. El diagrama de clases siguiente pertenece al diseño previo y está pendiente de regeneración; no representa composición vigente de Medication dentro de Treatment. Se incluyen además la enumeración `TreatmentStatus`, la interfaz `ITreatmentRepository` (que gestiona la persistencia del agregado) y la interfaz `ICareLinkVerificationPort`, junto con `TreatmentFactory` como responsable de la creación de nuevos tratamientos.

![Class Diagram del Domain Layer de Gestión del tratamiento](assets/treatmentPlantUML.png)

*Figura. Domain Layer Class Diagram del Bounded Context Gestión del tratamiento.*

##### 2.6.5.6.2. Bounded Context Database Design Diagram

Aunque toda la persistencia comparte la misma instancia de PostgreSQL (sección 2.5.3.2), las tablas de este Bounded Context no definen foreign keys físicas hacia tablas de otros módulos (por ejemplo, hacia el adulto mayor de Vínculo de cuidado); esa referencia se conserva únicamente como un identificador, para no acoplar los módulos a nivel de esquema.

![Database Design Diagram de Gestión del tratamiento](assets/treatmentDBmodel.png)

*Figura. Database Design Diagram del Bounded Context Gestión del tratamiento.*

**treatment_medications**

| Columna | Descripción |
| --- | --- |
| id (PK) | UUID String (JPA actual usa varchar(255) por defecto) |
| older_adult_id | Referencia lógica UUID, varchar(36), sin FK hacia Care Link |
| name / presentation / active | Identidad descriptiva del medicamento y estado |
| created_at | timestamptz |

**treatment_treatments**

| Columna | Descripción |
| --- | --- |
| id (PK) | UUID String (JPA actual usa varchar(255) por defecto) |
| older_adult_id / medication_id | Referencias lógicas UUID, varchar(36) |
| name / status | Nombre y DRAFT / ACTIVE / PAUSED |
| dose / frequency / instructions / reminder_lead_minutes | Pauta del tratamiento; admite valores incompletos mientras sea DRAFT |
| created_at | timestamptz |

**treatment_schedule_times**

| Columna | Descripción |
| --- | --- |
| treatment_id (FK) | Referencia al tratamiento dentro del mismo BC |
| schedule_order | Índice de la lista persistida |
| scheduled_time | Hora local, tipo time |

Treatment conserva una lista ordenada de horarios; Medication no es una entidad hija. La única FK física descrita aquí une los horarios con Treatment dentro del mismo BC. medicationId es una referencia lógica. El ancho de las PK UUID de Treatment todavía requiere normalización a varchar(36); no debe confundirse su ancho físico actual con su semántica UUID.

### 2.6.6. Bounded Context: Inventario y reposición

Inventario y reposición (**Inventory & Replenishment BC**) administra la disponibilidad física de los medicamentos definidos en Gestión del tratamiento y las acciones necesarias para mantener la continuidad del tratamiento del adulto mayor (ver Bounded Context Canvas, sección 2.5.1.3). Se implementa igualmente como un módulo dentro del backend único de Tata. Su responsabilidad inicia cuando se registra el stock de un medicamento y continúa detectando cuándo dicho stock se aproxima al umbral de reposición, hasta registrar una reposición y actualizar el stock disponible.

#### 2.6.6.1. Domain Layer

**Sub-capa Model - Aggregates:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | Inventory | Mantener el stock disponible de un medicamento y decidir cuándo se encuentra en estado de stock bajo | `id`, `medicationId`, `remainingStock`, `replenishmentThreshold`, `batches: List<Batch>` - `registerBatch()`, `consumeUnit()`, `isLowStock()` | Referencia a Medication (Gestión del tratamiento) por identificador; contiene entidades Batch |
| Entity | Batch | Representar un lote de unidades incorporado en una reposición | `id`, `quantity`, `registeredAt` | Entidad hija de Inventory |

**Sub-capa Model - Value Objects:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | StockLevel | Encapsular la comparación entre el stock restante y el umbral de reposición | `remaining`, `threshold` - `isLow(): boolean` | Usado dentro de Inventory |

**Sub-capa Services y Repositories:**

| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Factory | InventoryFactory | Crear un nuevo Inventory en cero para un medicamento existente | `createEmpty(medicationId): Inventory` | Usado por RegisterInitialInventoryCommandHandler |
| Interface | IInventoryRepository | Contrato de persistencia para el agregado Inventory | `save(inventory)`, `findByMedicationId(id): Inventory` | Implementado en la capa Infrastructure |

#### 2.6.6.2. Interface Layer

**Sub-capa REST - Resources, Transform y Controllers:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Resource | InventoryResource | Representar el estado de inventario de un medicamento para el cliente |
| Resource | RegisterReplenishmentResource | Representar la petición para registrar una reposición |
| Assembler | InventoryResourceFromEntityAssembler | Convertir Inventory en InventoryResource |
| Assembler | RegisterReplenishmentCommandFromResourceAssembler | Convertir RegisterReplenishmentResource en RegisterReplenishmentCommand |
| Controller | InventoryController | Exponer endpoints para registrar inventario inicial, consultar stock y registrar reposiciones (US-40, US-41, US-43) |

**Sub-capa Domain Event Listeners:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Consumer | IntakeConfirmedEventConsumer | Escuchar, dentro del mismo proceso, el evento de dominio `IntakeConfirmed` publicado por Ejecución de tomas para descontar una unidad del stock |

El registro inicial del inventario (US-40) no se modela como reacción automática a un evento de Gestión del tratamiento, sino como una acción explícita del familiar sobre un medicamento ya existente, tal como lo describe la historia de usuario; por ello `InventoryController` la expone directamente como comando y no como Consumer.

#### 2.6.6.3. Application Layer

**Sub-capa Internal - CommandServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | RegisterInitialInventoryCommandHandler | Registrar la cantidad disponible inicial de un medicamento (US-40) |
| CommandHandler | RegisterReplenishmentCommandHandler | Registrar una reposición y el lote incorporado (US-43) |
| CommandHandler | ConsumeUnitCommandHandler | Descontar una unidad del stock tras una toma confirmada (invocado internamente) |

**Sub-capa Internal - QueryServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| QueryHandler | GetRemainingStockQueryHandler | Consultar el stock restante y la estimación de días de disponibilidad (US-41) |

**Sub-capa Internal - EventServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| EventHandler | IntakeConfirmedEventHandler | Traducir el evento consumido en un ConsumeUnitCommand |

**Sub-capa Internal - OutboundServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Service | IDomainEventPublisher | Puerto para publicar `LowStockDetected` (US-42), consumido por Seguimiento familiar para generar el aviso al familiar, y `ReplenishmentRegistered`, consumido por Ejecución de tomas para mantener actualizada la planificación de futuras tomas (sección 2.5.1.2, "Reposición y continuidad del tratamiento") |

#### 2.6.6.4. Infrastructure Layer

**Sub-capa Persistence (PostgreSQL):**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | InventoryRepository | Implementación de IInventoryRepository (Spring Data JPA); persiste Inventory junto con sus Batch en la base de datos PostgreSQL central |

**Sub-capa Domain Events:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Listener | IntakeConfirmedEventListener | Registra `IntakeConfirmedEventConsumer` como manejador del evento en memoria publicado por Ejecución de tomas (por ejemplo, mediante `@EventListener` de Spring) |
| Publisher | InventoryDomainEventPublisher | Implementación de IDomainEventPublisher; publica `LowStockDetected` (hacia Seguimiento familiar) y `ReplenishmentRegistered` (hacia Ejecución de tomas) dentro del mismo proceso |

#### 2.6.6.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo **Inventory & Replenishment BC** dentro del container Backend, mostrando cómo `InventoryController` recibe peticiones enrutadas por el API Gateway, cómo `IntakeConfirmedEventListener` activa el Consumer, el EventHandler y los Command Handlers de Application, cómo estos operan sobre el agregado `Inventory` (capa Domain) a través de `InventoryRepository`, y la publicación en memoria de `LowStockDetected` (hacia Seguimiento familiar) y `ReplenishmentRegistered` (hacia Ejecución de tomas).

![Component Diagram de Inventario y reposición](assets/bcinventory&replenishment.png)

*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Inventario y reposición.*

#### 2.6.6.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.6.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases del Domain Layer muestra a `Inventory` como aggregate root en una relación de composición (1 a 0..*) con la entidad `Batch`, y su dependencia sobre el Value Object `StockLevel` para determinar el estado de stock bajo. Se incluyen también la interfaz `IInventoryRepository`, que gestiona la persistencia del agregado, y `InventoryFactory`, responsable de crear un nuevo registro de inventario en cero.

![Class Diagram del Domain Layer de Inventario y reposición](assets/inventory&replenishmentPlantUML.png)

*Figura. Domain Layer Class Diagram del Bounded Context Inventario y reposición.*

##### 2.6.6.6.2. Bounded Context Database Design Diagram

Igual que en Gestión del tratamiento, `medication_id` se conserva como referencia lógica (sin FK física) hacia la tabla MEDICATIONS de ese Bounded Context, ya que ambos módulos comparten la misma instancia de PostgreSQL pero mantienen sus esquemas lógicamente separados.

![Database Design Diagram de Inventario y reposición](assets/inventory&replensishmentDBmodel.png)

*Figura. Database Design Diagram del Bounded Context Inventario y reposición.*

**INVENTORIES**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del registro de inventario |
| medication_id | Referencia lógica al medicamento en Gestión del tratamiento (sin FK física) |
| remaining_stock | Unidades disponibles actualmente |
| replenishment_threshold | Umbral mínimo que dispara el aviso de stock bajo |
| created_at / updated_at | Fechas de auditoría |

**BATCHES**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del lote |
| inventory_id (FK → INVENTORIES.id) | Inventario al que pertenece el lote |
| quantity | Unidades incorporadas en el lote |
| registered_at | Fecha de registro de la reposición |

Relación: INVENTORIES (1) - (N) BATCHES.


### 2.6.7. Bounded Context: Seguimiento familiar

El Bounded Context **Seguimiento familiar** (**Family Monitoring BC**) consolida y presenta al familiar o cuidador la información necesaria para conocer el estado reciente del adulto mayor e intervenir cuando corresponda. Se implementa como un módulo dentro del backend único de Tata. Su responsabilidad no consiste en recalcular adherencia ni en decidir cuándo una toma se convierte en omisión; consume los resultados ya producidos por Ejecución de tomas, Omisión y escalamiento y Analítica de adherencia, y los hace accesibles al familiar mediante un resumen consolidado, un historial reciente, el detalle de alertas y la posibilidad de registrar notas de seguimiento (ver Bounded Context Canvas, sección 2.5.1.3).

#### 2.6.7.1. Domain Layer

**Sub-capa Model - Aggregates:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | FamilyMonitor | Representar el seguimiento activo de un familiar sobre un adulto mayor y mantener las alertas pendientes y las notas registradas | `id`, `careLinkId`, `olderAdultId`, `familiarId`, `alerts: List<AlertSummary>`, `notes: List<CaregiverNote>` `addAlert()`, `closeAlert()`, `addNote()` | Referencia al vínculo de cuidado por identificador (Vínculo de cuidado); contiene entidades AlertSummary y CaregiverNote |
| Entity | AlertSummary | Representar el estado de seguimiento de una alerta recibida desde Omisión y escalamiento | `id`, `intakeId`, `medicationName`, `scheduledAt`, `reason`, `status` (Open / Attended / Closed), `openedAt`, `closedAt` `markAttended()`, `close()` | Entidad hija de FamilyMonitor; su estado es actualizado mediante US-31 |
| Entity | CaregiverNote | Representar una nota registrada por el familiar sobre una intervención realizada | `id`, `text`, `recordedAt`, `familiarId` | Entidad hija de FamilyMonitor; asociada a US-30 |

**Sub-capa Model - Value Objects:**

| Tipo | Nombre | Propósito | Atributos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | OlderAdultStatus | Encapsular el estado reciente del adulto mayor: próxima toma y últimos resultados | `nextIntakeAt`, `lastIntakeStatus`, `hasOpenAlert` | Usado en las queries de resumen (US-25) |
| Value Object | IntakeSummary | Encapsular el resultado de una toma pasada para su presentación en el historial | `intakeId`, `medicationName`, `scheduledAt`, `status` (Confirmed / Late / Omitted) | Usado en el historial reciente (US-26) |
| Value Object | ContactChannel | Encapsular el canal de contacto disponible para comunicarse con el adulto mayor ante una alerta | `type` (phone / whatsapp), `value` | Usado en US-29 |

**Sub-capa Services y Repositories:**

| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Interface | IFamilyMonitorRepository | Contrato de persistencia para el agregado FamilyMonitor | `save(monitor)`, `findByCareLinkId(id): FamilyMonitor`, `findByOlderAdultId(id): FamilyMonitor` | Implementado en la capa Infrastructure |
| Interface | IIntakeHistoryPort | Puerto de dominio para recuperar el historial reciente de tomas del adulto mayor | `getRecentIntakes(olderAdultId, days): List<IntakeSummary>` | Implementado en Infrastructure; invoca al módulo Ejecución de tomas dentro del mismo proceso |
| Interface | IAdherenceSummaryPort | Puerto de dominio para recuperar los indicadores de adherencia calculados por Analítica de adherencia | `getWeeklySummary(olderAdultId): AdherenceSnapshot` | Implementado en Infrastructure; invoca al módulo Analítica de adherencia dentro del mismo proceso |

#### 2.6.7.2. Interface Layer

**Sub-capa REST - Resources:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Resource | OlderAdultStatusResource | Representar el estado reciente del adulto mayor para el cliente (US-25) |
| Resource | IntakeSummaryResource | Representar una entrada del historial reciente de tomas (US-26) |
| Resource | AlertSummaryResource | Representar el detalle de una alerta para el cliente (US-27) |
| Resource | CreateCaregiverNoteResource | Representar la petición para registrar una nota de seguimiento (US-30) |
| Resource | UpdateAlertStatusResource | Representar la petición para marcar una alerta como atendida o cerrada (US-31) |

**Sub-capa REST - Transform:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Assembler | OlderAdultStatusResourceFromEntityAssembler | Convertir OlderAdultStatus en OlderAdultStatusResource |
| Assembler | AlertSummaryResourceFromEntityAssembler | Convertir AlertSummary en AlertSummaryResource |
| Assembler | CreateCaregiverNoteCommandFromResourceAssembler | Convertir CreateCaregiverNoteResource en CreateCaregiverNoteCommand |
| Assembler | UpdateAlertStatusCommandFromResourceAssembler | Convertir UpdateAlertStatusResource en UpdateAlertStatusCommand |

**Sub-capa REST - Controllers:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Controller | FamilyMonitoringController | Exponer endpoints para consultar el estado reciente, el historial e iniciar contacto (US-25, US-26, US-29), enrutados desde el API Gateway hacia este módulo |
| Controller | AlertsController | Exponer endpoints para consultar el detalle y actualizar el seguimiento de alertas (US-27, US-31) |
| Controller | CaregiverNotesController | Exponer endpoint para registrar una nota de seguimiento (US-30) |

**Sub-capa Domain Event Listeners:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Consumer | IntakeOmittedEventConsumer | Escuchar el evento `IntakeOmitted` publicado por Omisión y escalamiento para crear una nueva AlertSummary en el FamilyMonitor correspondiente |
| Consumer | LowStockDetectedEventConsumer | Escuchar el evento `LowStockDetected` publicado por Inventario y reposición para incluir el aviso de stock bajo en el estado del adulto mayor |
| Consumer | AdherencePatternDetectedEventConsumer | Escuchar el evento `AdherencePatternDetected` publicado por Analítica de adherencia para actualizar los insights disponibles para el familiar |

#### 2.6.7.3. Application Layer

**Sub-capa Internal - CommandServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | CreateCaregiverNoteCommandHandler | Registrar una nota de seguimiento sobre una intervención realizada (US-30) |
| CommandHandler | MarkAlertAttendedCommandHandler | Registrar que el familiar atendió una alerta (US-31) |
| CommandHandler | CloseAlertCommandHandler | Cerrar una alerta resuelta sin eliminar su historial (US-31) |
| CommandHandler | RegisterAlertFromOmissionCommandHandler | Crear una AlertSummary en el FamilyMonitor al recibir el evento `IntakeOmitted` |

**Sub-capa Internal - QueryServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| QueryHandler | GetOlderAdultStatusQueryHandler | Construir el resumen del estado reciente del adulto mayor (US-25); utiliza IIntakeHistoryPort y consulta las alertas abiertas del FamilyMonitor |
| QueryHandler | GetRecentIntakeHistoryQueryHandler | Recuperar el historial reciente de tomas mediante IIntakeHistoryPort (US-26) |
| QueryHandler | GetAlertDetailQueryHandler | Obtener el detalle de una alerta y sus acciones de seguimiento (US-27) |
| QueryHandler | GetContactChannelQueryHandler | Recuperar el canal de contacto disponible ante una alerta (US-29) |

**Sub-capa Internal - EventServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| EventHandler | IntakeOmittedEventHandler | Traducir el evento consumido en un RegisterAlertFromOmissionCommand |
| EventHandler | LowStockDetectedEventHandler | Actualizar el flag de stock bajo en el estado del adulto mayor correspondiente |
| EventHandler | AdherencePatternDetectedEventHandler | Persistir el insight recibido para su presentación al familiar |

#### 2.6.7.4. Infrastructure Layer

**Sub-capa Persistence (PostgreSQL):**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | FamilyMonitorRepository | Implementación de IFamilyMonitorRepository (Spring Data JPA); persiste FamilyMonitor junto con AlertSummary y CaregiverNote en la base de datos PostgreSQL central |

**Sub-capa Module Adapters:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Adapter | IntakeHistoryAdapter | Implementación de IIntakeHistoryPort; invoca directamente, dentro del mismo proceso, la interfaz pública expuesta por el módulo Ejecución de tomas |
| Adapter | AdherenceSummaryAdapter | Implementación de IAdherenceSummaryPort; invoca directamente, dentro del mismo proceso, la interfaz pública expuesta por el módulo Analítica de adherencia |

**Sub-capa Domain Events:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Listener | IntakeOmittedEventListener | Registra IntakeOmittedEventConsumer como manejador del evento en memoria publicado por Omisión y escalamiento |
| Listener | LowStockDetectedEventListener | Registra LowStockDetectedEventConsumer como manejador del evento en memoria publicado por Inventario y reposición |
| Listener | AdherencePatternDetectedEventListener | Registra AdherencePatternDetectedEventConsumer como manejador del evento en memoria publicado por Analítica de adherencia |

#### 2.6.7.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo **Family Monitoring BC** dentro del container Backend, mostrando cómo `FamilyMonitoringController`, `AlertsController` y `CaregiverNotesController` reciben peticiones enrutadas por el API Gateway, cómo los Listeners activan los Consumer y EventHandlers al recibir eventos de Omisión y escalamiento, Inventario y reposición y Analítica de adherencia, y cómo los Query Handlers acceden a Ejecución de tomas y Analítica de adherencia mediante adaptadores en el mismo proceso. El agregado `FamilyMonitor` se persiste a través de `FamilyMonitorRepository`.

![Component Diagram de Seguimiento familiar](assets/bcfamilymonitoring.png)

*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Seguimiento familiar.*

#### 2.6.7.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.7.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases del Domain Layer muestra a `FamilyMonitor` como aggregate root en relación de composición (1 a 0..*) con las entidades `AlertSummary` y `CaregiverNote`. Se incluyen los Value Objects `OlderAdultStatus`, `IntakeSummary` y `ContactChannel`, la interfaz `IFamilyMonitorRepository` que gestiona la persistencia del agregado, y las interfaces de puerto `IIntakeHistoryPort` e `IAdherenceSummaryPort` que mantienen la colaboración con otros módulos sin acoplar el dominio.

![Class Diagram del Domain Layer de Seguimiento familiar](assets/familymonitoringPlantUML.png)

*Figura. Domain Layer Class Diagram del Bounded Context Seguimiento familiar.*

##### 2.6.7.6.2. Bounded Context Database Design Diagram

Las referencias a `care_link_id`, `older_adult_id` y `familiar_id` se conservan como identificadores lógicos sin FK físicas hacia los módulos Vínculo de cuidado e Identidad y suscripción, manteniendo el aislamiento de esquemas entre módulos.

![Database Design Diagram de Seguimiento familiar](assets/familymonitoringDBmodel.png)

*Figura. Database Design Diagram del Bounded Context Seguimiento familiar.*

**FAMILY_MONITORS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del monitor familiar |
| care_link_id | Referencia lógica al vínculo de cuidado (sin FK física) |
| older_adult_id | Referencia lógica al adulto mayor (sin FK física) |
| familiar_id | Referencia lógica al familiar (sin FK física) |
| created_at / updated_at | Fechas de auditoría |

**ALERT_SUMMARIES**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único de la alerta |
| family_monitor_id (FK → FAMILY_MONITORS.id) | Monitor al que pertenece la alerta |
| intake_id | Referencia lógica a la toma omitida en Ejecución de tomas (sin FK física) |
| medication_name | Nombre del medicamento al momento de la alerta |
| scheduled_at | Horario programado de la toma omitida |
| reason | Motivo de la alerta |
| status | Estado: OPEN, ATTENDED o CLOSED |
| opened_at / closed_at | Fechas de apertura y cierre |

**CAREGIVER_NOTES**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único de la nota |
| family_monitor_id (FK → FAMILY_MONITORS.id) | Monitor al que pertenece la nota |
| familiar_id | Referencia lógica al familiar que registró la nota (sin FK física) |
| text | Contenido de la nota |
| recorded_at | Fecha de registro |

Relaciones: FAMILY_MONITORS (1) - (N) ALERT_SUMMARIES; FAMILY_MONITORS (1) - (N) CAREGIVER_NOTES.

---

### 2.6.8. Bounded Context: Accesibilidad y preferencias

El Bounded Context **Accesibilidad y preferencias** (**Accessibility & Preferences BC**) administra las configuraciones que permiten adaptar la experiencia de Tata a las necesidades de cada usuario. Actúa como un **Shared Kernel** acotado (sección 2.5.2): un conjunto pequeño y estable de conceptos canal de notificación, horario de silencio y confirmación por voz es referenciado directamente por otros módulos como Ejecución de tomas, Omisión y escalamiento y Seguimiento familiar, sin que estos deban reimplementar la lógica de preferencias. El contexto persiste configuraciones de tamaño de texto, contraste, reducción de movimiento, ayuda de lectura, confirmación por voz, horario de silencio y canales de notificación (ver Bounded Context Canvas, sección 2.5.1.3).

#### 2.6.8.1. Domain Layer

**Sub-capa Model - Aggregates:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | UserPreferences | Mantener el conjunto de preferencias de accesibilidad e interacción de un usuario y garantizar su coherencia | `id`, `userId`, `textSize` (Small / Medium / Large / ExtraLarge), `highContrast: boolean`, `reducedMotion: boolean`, `readingAssistance: boolean`, `voiceConfirmationEnabled: boolean`, `quietHours: QuietHoursRange`, `notificationChannels: List<NotificationChannel>` `updateTextSize()`, `enableHighContrast()`, `enableVoiceConfirmation()`, `setQuietHours()`, `updateChannels()` | Referencia al usuario por identificador (Identidad y suscripción); expone conceptos del Shared Kernel utilizados por otros BCs |

**Sub-capa Model - Value Objects:**

| Tipo | Nombre | Propósito | Atributos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | QuietHoursRange | Encapsular el intervalo de tiempo durante el cual se suprimen notificaciones no críticas | `startHour`, `startMinute`, `endHour`, `endMinute` `contains(hour, minute): boolean` | Usado en UserPreferences; consultado por Omisión y escalamiento y Seguimiento familiar al evaluar envíos de avisos |
| Value Object | NotificationChannel | Encapsular un canal de notificación habilitado por el usuario | `type` (push / sms / email), `enabled: boolean` | Usado en UserPreferences (colección); referenciado como parte del Shared Kernel por Ejecución de tomas y Omisión y escalamiento |
| Value Object | TextSizeLevel | Encapsular el nivel de tamaño de texto seleccionado por el usuario | `level` (Small / Medium / Large / ExtraLarge) | Usado en UserPreferences |

**Sub-capa Services y Repositories:**

| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Interface | IUserPreferencesRepository | Contrato de persistencia para el agregado UserPreferences | `save(preferences)`, `findByUserId(id): UserPreferences` | Implementado en la capa Infrastructure |
| Factory | UserPreferencesFactory | Crear un registro de preferencias con valores por defecto para un usuario recién registrado | `createDefaults(userId): UserPreferences` | Usado al reaccionar al evento `AccountEnabled` de Identidad y suscripción |

#### 2.6.8.2. Interface Layer

**Sub-capa REST - Resources:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Resource | UserPreferencesResource | Representar el conjunto de preferencias de un usuario para el cliente |
| Resource | UpdateTextSizeResource | Representar la petición para ajustar el tamaño de texto (US-35) |
| Resource | UpdateContrastResource | Representar la petición para activar o desactivar el alto contraste (US-36) |
| Resource | UpdateReducedMotionResource | Representar la petición para activar o desactivar la reducción de movimiento (US-37) |
| Resource | UpdateReadingAssistanceResource | Representar la petición para activar o desactivar la ayuda de lectura (US-38) |
| Resource | UpdateQuietHoursResource | Representar la petición para configurar el horario de silencio y los canales de notificación (US-39) |

**Sub-capa REST - Transform:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Assembler | UserPreferencesResourceFromEntityAssembler | Convertir UserPreferences en UserPreferencesResource |
| Assembler | UpdateTextSizeCommandFromResourceAssembler | Convertir UpdateTextSizeResource en UpdateTextSizeCommand |
| Assembler | UpdateQuietHoursCommandFromResourceAssembler | Convertir UpdateQuietHoursResource en UpdateQuietHoursCommand |

**Sub-capa REST - Controllers:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Controller | AccessibilityController | Exponer endpoints para consultar y actualizar las preferencias de accesibilidad del adulto mayor (US-35, US-36, US-37, US-38), enrutados desde el API Gateway hacia este módulo |
| Controller | NotificationPreferencesController | Exponer endpoints para configurar horario de silencio y canales de notificación del familiar (US-39) |

**Sub-capa Domain Event Listeners:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Consumer | AccountEnabledEventConsumer | Escuchar el evento `AccountEnabled` publicado por Identidad y suscripción para crear un registro de preferencias con valores por defecto para el nuevo usuario |

#### 2.6.8.3. Application Layer

**Sub-capa Internal - CommandServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | UpdateTextSizeCommandHandler | Ajustar el nivel de tamaño de texto del usuario (US-35) |
| CommandHandler | UpdateContrastCommandHandler | Activar o desactivar el alto contraste (US-36) |
| CommandHandler | UpdateReducedMotionCommandHandler | Activar o desactivar la reducción de movimiento (US-37) |
| CommandHandler | UpdateReadingAssistanceCommandHandler | Activar o desactivar la ayuda de lectura (US-38) |
| CommandHandler | UpdateVoiceConfirmationCommandHandler | Habilitar o deshabilitar la confirmación por voz (parte de US-06 en su configuración) |
| CommandHandler | UpdateQuietHoursCommandHandler | Configurar el horario de silencio (US-39) |
| CommandHandler | UpdateNotificationChannelsCommandHandler | Habilitar o deshabilitar canales de notificación (US-39) |
| CommandHandler | InitializeDefaultPreferencesCommandHandler | Crear las preferencias por defecto al registrarse un nuevo usuario; invocado por AccountEnabledEventHandler |

**Sub-capa Internal - QueryServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| QueryHandler | GetUserPreferencesQueryHandler | Obtener el conjunto de preferencias de un usuario para presentarlo en la pantalla de configuración |

**Sub-capa Internal - EventServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| EventHandler | AccountEnabledEventHandler | Traducir el evento consumido en un InitializeDefaultPreferencesCommand |

**Sub-capa Internal - OutboundServices:**

Este Bounded Context no publica eventos de dominio hacia otros módulos. Su rol como Shared Kernel implica que los demás contextos lo consultan de forma directa (a través de su interfaz pública en el mismo proceso) en lugar de reaccionar a eventos emitidos por él.

#### 2.6.8.4. Infrastructure Layer

**Sub-capa Persistence (PostgreSQL):**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | UserPreferencesRepository | Implementación de IUserPreferencesRepository (Spring Data JPA); persiste UserPreferences y su colección de NotificationChannel en la base de datos PostgreSQL central |

**Sub-capa Domain Events:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Listener | AccountEnabledEventListener | Registra AccountEnabledEventConsumer como manejador del evento en memoria publicado por Identidad y suscripción (por ejemplo, mediante `@EventListener` de Spring) |

#### 2.6.8.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo **Accessibility & Preferences BC** dentro del container Backend, mostrando cómo `AccessibilityController` y `NotificationPreferencesController` reciben peticiones enrutadas por el API Gateway, cómo `AccountEnabledEventListener` activa el Consumer y el EventHandler correspondiente, y cómo los Command/Query Handlers operan sobre el agregado `UserPreferences` a través de `UserPreferencesRepository`. Se muestra también la consulta directa que otros módulos (Ejecución de tomas, Omisión y escalamiento, Seguimiento familiar) realizan sobre la interfaz pública del BC como parte del Shared Kernel.

![Component Diagram de Accesibilidad y preferencias](assets/bcaccessibility.png)

*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Accesibilidad y preferencias.*

#### 2.6.8.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.8.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases del Domain Layer muestra a `UserPreferences` como aggregate root, con dependencias de composición sobre los Value Objects `QuietHoursRange`, `NotificationChannel` (0..*) y `TextSizeLevel`, y la enumeración `TextSizeLevel`. Se incluyen la interfaz `IUserPreferencesRepository` que gestiona la persistencia del agregado y `UserPreferencesFactory` como responsable de la creación de preferencias por defecto.

![Class Diagram del Domain Layer de Accesibilidad y preferencias](assets/accessibilityPlantUML.png)

*Figura. Domain Layer Class Diagram del Bounded Context Accesibilidad y preferencias.*

##### 2.6.8.6.2. Bounded Context Database Design Diagram

La referencia a `user_id` se conserva como identificador lógico sin FK física hacia el módulo Identidad y suscripción, manteniendo el aislamiento de esquemas entre módulos.

![Database Design Diagram de Accesibilidad y preferencias](assets/accessibilityDBmodel.png)

*Figura. Database Design Diagram del Bounded Context Accesibilidad y preferencias.*

**USER_PREFERENCES**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del registro de preferencias |
| user_id | Referencia lógica al usuario en Identidad y suscripción (sin FK física) |
| text_size | Nivel de tamaño de texto: SMALL, MEDIUM, LARGE o EXTRA_LARGE |
| high_contrast | Indica si el alto contraste está habilitado |
| reduced_motion | Indica si la reducción de movimiento está habilitada |
| reading_assistance | Indica si la ayuda de lectura está habilitada |
| voice_confirmation_enabled | Indica si la confirmación por voz está habilitada |
| quiet_hours_start | Hora y minuto de inicio del horario de silencio |
| quiet_hours_end | Hora y minuto de fin del horario de silencio |
| created_at / updated_at | Fechas de auditoría |

**USER_NOTIFICATION_CHANNELS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del registro de canal |
| user_preferences_id (FK → USER_PREFERENCES.id) | Preferencias al que pertenece el canal |
| channel_type | Tipo de canal: push, sms o email |
| enabled | Indica si el canal está habilitado |

Relación: USER_PREFERENCES (1) - (N) USER_NOTIFICATION_CHANNELS.


### 2.6.9. Bounded Context: Omisión y escalamiento

El Bounded Context **Omisión y escalamiento** (**Omission & Escalation BC**) administra el flujo excepcional que se inicia cuando una toma permanece sin confirmación después de la ventana inicial definida por Ejecución de tomas. Se implementa como un módulo dentro del backend único de Tata y concentra las reglas relacionadas con el periodo de tolerancia, el recordatorio reforzado, el registro definitivo de la omisión, la generación de alertas y el escalamiento cuando la situación continúa sin resolverse.

Su responsabilidad comienza al recibir el evento `IntakeUnconfirmed` publicado por Ejecución de tomas. A partir de este evento se abre un `OmissionCase` en estado pendiente y se establece el `GracePeriod`. Si la toma es confirmada mientras la tolerancia continúa vigente, el caso se resuelve sin registrar una omisión. Si el periodo permitido finaliza sin confirmación, el contexto registra la omisión, genera la alerta correspondiente y publica los resultados necesarios para Analítica de adherencia y Seguimiento familiar. La entrega de recordatorios y alertas se realiza mediante un Anti-Corruption Layer hacia el servicio externo de notificaciones push, mientras que las preferencias de canal y horario se consultan desde Accesibilidad y preferencias mediante los conceptos compartidos definidos en el Shared Kernel.

#### 2.6.9.1. Domain Layer

**Sub-capa Model - Aggregates:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Aggregate Root | OmissionCase | Mantener el ciclo de vida de una toma no confirmada desde la apertura del periodo de tolerancia hasta su resolución, omisión, escalamiento o cierre | `id`, `intakeId`, `olderAdultId`, `status`, `gracePeriod`, `reinforcedReminderSentAt`, `omittedAt`, `alerts: List<CareAlert>`, `escalations: List<EscalationRecord>` - `markReminderSent()`, `resolve()`, `markOmitted()`, `addAlert()`, `escalate()`, `close()`, `isGraceExpired()` | Referencia la toma y al adulto mayor mediante identificadores lógicos; contiene CareAlert y EscalationRecord |
| Entity | CareAlert | Representar una alerta generada a partir de una omisión y conservar el resultado de su entrega | `id`, `status`, `generatedAt`, `sentAt`, `failureReason` - `markSent()`, `markFailed()` | Entidad hija de OmissionCase; su generación se comunica a Seguimiento familiar |
| Entity | EscalationRecord | Registrar cada incremento del nivel de atención aplicado a un caso de omisión | `id`, `level`, `reason`, `triggeredAt` | Entidad hija de OmissionCase; conserva el historial de escalamiento |

**Sub-capa Model - Value Objects:**

| Tipo | Nombre | Propósito | Atributos / Métodos principales | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Value Object | GracePeriod | Encapsular el intervalo adicional durante el cual una toma puede confirmarse antes de considerarse omitida | `startsAt`, `endsAt` - `isActive(now)`, `isExpired(now)` | Usado dentro de OmissionCase |
| Value Object | EscalationLevel | Encapsular el nivel de atención alcanzado por un caso | `value` - `next()` | Usado por OmissionCase y EscalationPolicy |
| Enumeration | OmissionCaseStatus | Representar el estado del caso | `PENDING`, `RESOLVED`, `OMITTED`, `ESCALATED`, `CLOSED` | Controla las transiciones de OmissionCase |
| Enumeration | AlertStatus | Representar el estado de entrega de una alerta | `GENERATED`, `SENT`, `FAILED` | Usado por CareAlert |

**Sub-capa Services y Repositories:**

| Tipo | Nombre | Propósito | Firma / Método principal | Relación con otros elementos |
| --- | --- | --- | --- | --- |
| Factory | OmissionCaseFactory | Crear un caso pendiente a partir de una toma no confirmada y el periodo de tolerancia configurado | `createPending(intakeId, olderAdultId, gracePeriod): OmissionCase` | Usado por OpenOmissionCaseCommandHandler |
| Domain Service | EscalationPolicy | Determinar si un caso debe incrementar su nivel de atención de acuerdo con su estado y el tiempo transcurrido | `shouldEscalate(omissionCase, now): boolean` | Consultado por EscalateOmissionCommandHandler |
| Interface | IOmissionCaseRepository | Contrato de persistencia del agregado OmissionCase | `save(case)`, `findByIntakeId(id): OmissionCase`, `findExpiredPending(now): List<OmissionCase>` | Implementado en Infrastructure |
| Interface | INotificationPreferencesPort | Recuperar las preferencias necesarias para decidir el canal y las restricciones de envío | `getPreferences(userId): NotificationPreferences` | Implementado en Infrastructure; consulta Accesibilidad y preferencias dentro del mismo proceso y reutiliza los conceptos compartidos del Shared Kernel |

#### 2.6.9.2. Interface Layer

**Sub-capa Domain Event Listeners:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Consumer | IntakeUnconfirmedEventConsumer | Escuchar el evento `IntakeUnconfirmed` publicado por Ejecución de tomas e iniciar el flujo de omisión |
| Consumer | IntakeConfirmedEventConsumer | Escuchar `IntakeConfirmed` para resolver un caso pendiente cuando la confirmación ocurre durante el periodo de tolerancia |

Este Bounded Context no requiere Controllers REST directos en la versión actual. El flujo principal es automático y se activa mediante eventos internos provenientes de Ejecución de tomas y mediante el proceso programado que evalúa los casos pendientes. Por ello, el API Gateway no necesita exponer una operación de usuario específica hacia este módulo.

#### 2.6.9.3. Application Layer

**Sub-capa Internal - CommandServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| CommandHandler | OpenOmissionCaseCommandHandler | Crear un OmissionCase al recibir una toma no confirmada e iniciar el periodo de tolerancia (TS-05) |
| CommandHandler | SendReinforcedReminderCommandHandler | Solicitar un recordatorio reforzado mientras la toma permanece pendiente (US-22) |
| CommandHandler | ResolveOmissionCaseCommandHandler | Resolver el caso si Ejecución de tomas informa una confirmación válida durante la tolerancia (US-23) |
| CommandHandler | EvaluateGracePeriodCommandHandler | Evaluar de forma idempotente los casos cuyo periodo de tolerancia puede haber vencido (TS-05) |
| CommandHandler | RegisterOmissionCommandHandler | Marcar el caso como omitido cuando finaliza el periodo permitido sin confirmación (TS-05) |
| CommandHandler | GenerateCaregiverAlertCommandHandler | Crear la alerta del caso y solicitar su entrega al familiar o cuidador (TS-05, TS-06) |
| CommandHandler | EscalateOmissionCommandHandler | Incrementar el nivel de atención cuando EscalationPolicy determina que la situación debe escalar |
| CommandHandler | CloseOmissionCaseCommandHandler | Cerrar el caso después de completar las acciones previstas sin eliminar su historial |

**Sub-capa Internal - EventServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| EventHandler | IntakeUnconfirmedEventHandler | Traducir `IntakeUnconfirmed` en la apertura de un caso y la programación del recordatorio reforzado |
| EventHandler | IntakeConfirmedEventHandler | Traducir `IntakeConfirmed` en la resolución del caso pendiente correspondiente |

**Sub-capa Internal - OutboundServices:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Service | INotificationPort | Puerto para solicitar el envío de recordatorios reforzados y alertas sin acoplar la aplicación al proveedor externo |
| Service | IDomainEventPublisher | Puerto para publicar dentro del mismo proceso los eventos `IntakeOmitted`, `CaregiverAlertGenerated` y `EscalationExecuted`; `IntakeOmitted` es consumido por Analítica de adherencia y Seguimiento familiar |

#### 2.6.9.4. Infrastructure Layer

**Sub-capa Persistence (PostgreSQL):**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Repository | OmissionCaseRepository | Implementación de IOmissionCaseRepository mediante Spring Data JPA; persiste OmissionCase junto con CareAlert y EscalationRecord en la base de datos PostgreSQL central |

**Sub-capa Module Adapters:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Adapter | NotificationPreferencesAdapter | Implementación de INotificationPreferencesPort; consulta directamente la interfaz pública de Accesibilidad y preferencias dentro del mismo proceso y conserva los conceptos compartidos del Shared Kernel |

**Sub-capa External Services:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Adapter | PushNotificationAdapter | Implementación de INotificationPort; actúa como Anti-Corruption Layer frente al proveedor externo de notificaciones push y registra el resultado del envío sin interrumpir el proceso principal (TS-06) |

**Sub-capa Scheduled Processing:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Scheduler | OmissionEvaluationScheduler | Ejecutar periódicamente la evaluación de casos pendientes y activar EvaluateGracePeriodCommandHandler de forma idempotente (TS-05) |

**Sub-capa Domain Events:**

| Tipo | Nombre | Propósito |
| --- | --- | --- |
| Listener | IntakeUnconfirmedEventListener | Registra IntakeUnconfirmedEventConsumer como manejador del evento en memoria publicado por Ejecución de tomas |
| Listener | IntakeConfirmedEventListener | Registra IntakeConfirmedEventConsumer para resolver casos pendientes cuando una toma se confirma dentro de la tolerancia |
| Publisher | OmissionDomainEventPublisher | Implementación de IDomainEventPublisher mediante eventos de aplicación en memoria; publica `IntakeOmitted`, `CaregiverAlertGenerated` y `EscalationExecuted` para los módulos interesados |

#### 2.6.9.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la descomposición interna del módulo **Omission & Escalation BC** dentro del container Backend. `IntakeUnconfirmedEventListener` e `IntakeConfirmedEventListener` reciben los eventos publicados por Ejecución de tomas y activan sus Consumers y EventHandlers correspondientes. `OmissionEvaluationScheduler` ejecuta la evaluación periódica de los casos pendientes. Los Command Handlers operan sobre el agregado `OmissionCase` mediante `OmissionCaseRepository`, consultan las preferencias de notificación mediante `NotificationPreferencesAdapter`, solicitan los envíos a través de `PushNotificationAdapter` y publican en memoria `IntakeOmitted`, `CaregiverAlertGenerated` y `EscalationExecuted` para Analítica de adherencia y Seguimiento familiar.

![Component Diagram de Omisión y escalamiento](assets/bcomission&escalation.png)

*Figura. Component Diagram (C4 Nivel 3) del Bounded Context Omisión y escalamiento.*

#### 2.6.9.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.9.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases del Domain Layer muestra a `OmissionCase` como aggregate root en relaciones de composición (1 a 0..*) con las entidades `CareAlert` y `EscalationRecord`. El agregado utiliza los Value Objects `GracePeriod` y `EscalationLevel`, así como las enumeraciones `OmissionCaseStatus` y `AlertStatus`, para controlar sus transiciones. Se incluyen además `IOmissionCaseRepository`, `INotificationPreferencesPort`, `EscalationPolicy` y `OmissionCaseFactory`, manteniendo las reglas del dominio independientes de la persistencia y de los proveedores externos.

![Class Diagram del Domain Layer de Omisión y escalamiento](assets/omission&escalationPlantUML.png)

*Figura. Domain Layer Class Diagram del Bounded Context Omisión y escalamiento.*

##### 2.6.9.6.2. Bounded Context Database Design Diagram

Las referencias `intake_id` y `older_adult_id` se conservan como identificadores lógicos sin foreign keys físicas hacia Ejecución de tomas y Vínculo de cuidado. De esta manera, las tablas del Bounded Context mantienen el mismo criterio de aislamiento lógico aplicado por los demás módulos, aunque toda la solución utilice una misma instancia de PostgreSQL.

![Database Design Diagram de Omisión y escalamiento](assets/omission&escalationDBmodel.png)

*Figura. Database Design Diagram del Bounded Context Omisión y escalamiento.*

**OMISSION_CASES**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del caso de omisión |
| intake_id | Referencia lógica a la toma en Ejecución de tomas (sin FK física) |
| older_adult_id | Referencia lógica al adulto mayor (sin FK física) |
| status | Estado del caso: PENDING, RESOLVED, OMITTED, ESCALATED o CLOSED |
| grace_started_at / grace_ends_at | Inicio y fin del periodo de tolerancia |
| reinforced_reminder_sent_at | Fecha del recordatorio reforzado; nullable |
| omitted_at | Fecha en la que se confirmó la omisión; nullable |
| closed_at | Fecha de cierre del caso; nullable |
| created_at / updated_at | Fechas de auditoría |

**CARE_ALERTS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único de la alerta |
| omission_case_id (FK → OMISSION_CASES.id) | Caso de omisión al que pertenece |
| status | Estado de entrega: GENERATED, SENT o FAILED |
| generated_at | Fecha de generación de la alerta |
| sent_at | Fecha de entrega al proveedor; nullable |
| failure_reason | Motivo del fallo de entrega cuando corresponda; nullable |

**ESCALATION_RECORDS**

| Columna | Descripción |
| --- | --- |
| id (PK) | Identificador único del registro de escalamiento |
| omission_case_id (FK → OMISSION_CASES.id) | Caso de omisión al que pertenece |
| level | Nivel de escalamiento aplicado |
| reason | Motivo que produjo el escalamiento |
| triggered_at | Fecha en la que se ejecutó el escalamiento |

Relaciones: OMISSION_CASES (1) - (N) CARE_ALERTS; OMISSION_CASES (1) - (N) ESCALATION_RECORDS.

 
 <br>


# Capítulo III: Solution UI/UX Design



## 3.1. Product design



### 3.1.1. Style Guidelines

Tata utiliza una identidad visual común en la landing y la aplicación: tipografía legible, superficies suaves y controles amplios.



#### 3.1.1.1. General Style Guidelines



##### Branding

La marca Tata utiliza un isotipo de mariposa y un logotipo en Dancing Script. El nombre expresa cercanía con el adulto mayor.

<p align="center">
  <img src="./assets/Tata.png" alt="Logotipo de Tata" width="320">
</p>

##### Typography

**Escala tipográfica:**

| Tipografía | Uso | Pesos disponibles |
| --- | --- | --- |
| DM Serif Display | Display / headings | Regular |
| Inter | UI / body | Regular, Medium, Semi Bold, Bold |
| Dancing Script | Brand only (wordmark "Tata") | Bold |

| Nivel | Tamaño | Fuente | Uso |
| --- | --- | --- | --- |
| Display / H1 | 34 sp | DM Serif Display | Títulos de pantalla y hitos importantes (p. ej. resumen semanal de adherencia) |
| Display / H2 | 29 sp | DM Serif Display | Subtítulos de sección |
| Page title | 24 sp | DM Serif Display | Título de pantalla |
| UI title | 20 sp | Inter Semi Bold | Acciones, navegación |
| Body | 16 sp | Inter Regular | Formularios y contenido, incluyendo dosis, medicamento y horario |
| Label | 13 sp | Inter Medium | Etiquetas de campos y estados |
| Caption | 11 sp | Inter Regular | Metadata secundaria o navegación |

<p align="center">
  <img src="./assets/tata-design-foundations-colors-typography.png" alt="Tata Design Foundations: paleta de colores y tipografía" width="960">
</p>

*Figura. Paleta de colores y sistema tipográfico de Tata Design Foundations.*

##### Colors

El sistema visual utiliza texto e iconos para identificar los estados y contempla contraste legible sobre las superficies.

| Token | Valor | Uso |
| --- | --- | --- |
| Primary | `#173B70` | Navegación, elementos activos y acentos de identidad. |
| Ink | `#0E1729` | Texto principal sobre fondos claros. |
| Secondary | `#7B879B` | Texto secundario e iconografía inactiva. |
| Lavender | `#F1ECFF` | Superficie para contenido de seguimiento y vínculo familiar. |
| Sage | `#E8F5EB` | Estados positivos o de confirmación (toma registrada). |
| Cream | `#FFF3E2` | Estados pendientes o de atención moderada (toma por confirmar). |
| Canvas | `#F8F8FE` | Fondo general de las pantallas. |

##### Spacing

El CTA principal (56-64 dp) es más alto que el touch target mínimo para reducir errores de precisión en el adulto mayor.

| Token | Valor | Descripción |
| --- | --- | --- |
| Grid base | 8 dp | Espaciado principal en múltiplos de 8, 4 dp solo para microajustes. |
| Touch target | 44  x  44 dp | Área táctil mínima para botones, íconos y controles. |
| Card radius | 16-24 dp | 16 dp en controles, 20-24 dp en cards, 28+ dp en superficies hero. |
| Page padding | 16-24 dp | 16 dp como mínimo, 20-24 dp recomendado para contenido principal. |
| Primary CTA | 56-64 dp de altura | Confirmaciones y acciones principales, como confirmar una toma. |
| Focus | 1 acción primaria | Una única acción dominante por pantalla. |

<p align="center">
  <img src="./assets/tata-design-foundations-layout-interaction.png" alt="Tata Design Foundations: escala tipográfica y reglas de layout e interacción" width="960">
</p>

*Figura. Escala tipográfica y reglas de Layout & Interaction de Tata Design Foundations.*

##### Tono de comunicación

| Dimensión | Posición de Tata | Sustento |
| --- | --- | --- |
| Divertido / Serio | Serio, con calidez | Tata acompaña decisiones de salud, el humor le restaría seriedad a un recordatorio o a una alerta de omisión. |
| Formal / Casual | Casual, sin jerga | El adulto mayor necesita frases simples y directas, el familiar recibe el mismo registro para mantener consistencia. |
| Respetuoso / Irreverente | Respetuoso | Nunca condescendiente con el adulto mayor con el familiar, los mensajes son objetivos, sin dramatizar. |
| Entusiasta / Sereno | Sereno | Incluso en alertas por tomas no confirmadas, el mensaje informa con calma y propone una acción, sin generar pánico. |

### 3.1.2. Information Architecture

La información se organiza para el adulto mayor, el familiar o cuidador y el visitante de la landing. Cada perfil dispone de navegación y contenido acordes con sus acciones principales.



#### 3.1.2.1. Organization Systems

El contenido se organiza por perfil, secuencia de acciones y estado de las tomas.

| Sistema | Aplicación |
| --- | --- |
| Jerárquico | Próxima toma en Inicio, alertas en el resumen familiar y propuesta de valor en la landing |
| Secuencial | Registro, verificación, vinculación y configuración del tratamiento |
| Matricial | Agenda por horarios e historial por periodos y estados |

| Categorización | Contenido |
| --- | --- |
| Por audiencia | Adulto mayor, familiar o cuidador y visitante |
| Cronológica | Tomas, alertas y notas de seguimiento |
| Por tema | Medicación, adherencia, alertas y cuenta |

#### 3.1.2.2. Labelling Systems

Todas las etiquetas de Tata siguen la convención **verbo + objeto** ya definida en Tata Design Foundations (p.



##### Etiquetas de acción

| Etiqueta | Historia relacionada | Aplica en |
| --- | --- | --- |
| Confirmar toma | US-06 | Adulto mayor |
| Ver medicación | US-19, US-21 | Adulto mayor y Familiar |
| Registrar medicamento | US-03 | Familiar |
| Editar horario | US-16 | Familiar |
| Pausar tratamiento | US-18 | Familiar |
| Registrar nota | US-30 | Familiar |
| Contactar al adulto mayor | US-29 | Familiar |
| Cambiar plan | US-45 | Familiar |
| Comenzar registro | US-49 | Visitante (Landing Page) |

##### Etiquetas de estado

| Etiqueta | Token de color | Refuerzo adicional | Significado |
| --- | --- | --- | --- |
| Confirmado | Sage | Ícono de check | La toma fue registrada dentro del horario esperado. |
| Pendiente | Cream | Ícono de reloj | La toma aún no se confirma, dentro de la ventana permitida. |
| Tardía | Cream | Ícono de reloj con alerta | La toma se confirmó después del horario, dentro del periodo de tolerancia (US-23). |
| Sin confirmar / Alerta | Cream | Ícono de alerta | La toma no fue confirmada y requiere atención del familiar (US-07, US-27); se evita un color rojo de alarma para mantener el tono "sereno" ya definido en 3.1.1. |

##### Etiquetas de navegación y formularios

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Íconos de navegación | Texto siempre visible junto al ícono, nunca solo | "Inicio", "Medicación", "Adherencia", "Alertas", "Cuenta" |
| Campos de formulario | Label persistente, no placeholder como único indicador | "Nombre del medicamento" visible aunque el campo tenga contenido de ejemplo |
| Unidades clínicas | Formato claro, sin abreviaturas ambiguas | "500 mg", "8:00 a.m.", nunca "500mg" pegado ni "8am" sin espacio |

#### 3.1.2.3. SEO Tags and Meta Tags

**Landing Page**

| Meta tag | Contenido |
| --- | --- |
| Title | Tata - Adherencia a la medicación para adultos mayores |
| Description | App que ayuda a adultos mayores a confirmar su medicación y a sus familiares a monitorear el tratamiento en tiempo real. |
| Keywords | adherencia al tratamiento, medicación adultos mayores, cuidado remoto, recordatorio de medicamentos, salud digital Perú |
| Author | VitaHealth |

| Elemento ASO | Contenido |
| --- | --- |
| App Title | Tata: Medicación y Cuidado |
| App subtitle | Confirma tus medicinas, cuida a tu familia |
| App keywords | medicación, adulto mayor, recordatorio, adherencia, cuidado familiar, salud |
| App description | Tata ayuda a adultos mayores a confirmar sus medicamentos con un solo toque o por voz, y permite a sus familiares monitorear el tratamiento desde cualquier lugar. Recibe alertas si una toma no se confirma y accede a reportes de adherencia para actuar a tiempo. |

#### 3.1.2.4. Searching Systems

Tata no tiene un buscador de texto libre en ninguna de sus experiencias. Lo resolvimos así porque el volumen de información es pequeño (los medicamentos, las tomas y las alertas de una persona o de pocas personas) y porque pedirle al adulto mayor que escriba el nombre de un medicamento contradice el principio "Reconocimiento > memoria". En lugar de buscar, el usuario filtra por los criterios que más necesita: qué toca hoy, cómo va la semana o el mes y qué alertas siguen pendientes. Así evitamos que se sienta perdido entre los datos.

| Pantalla | Perfil | Opción de búsqueda | Filtros disponibles | Cómo se ven los datos después |
| --- | --- | --- | --- | --- |
| Agenda de tomas (US-24) | Adulto mayor | Selección de día dentro de la semana y cambio de semana | Día de la semana, semana anterior o siguiente | Lista de las tomas del día elegido, cada una con su estado: pendiente, confirmada, tardía u omitida. |
| Alertas (US-27, US-31) | Familiar o cuidador | Chips de filtro sobre la lista | Todas, Pendientes, Atendidas | Lista de alertas de la más reciente a la más antigua. Si el filtro no tiene resultados aparece el mensaje "No hay alertas en este filtro." |
| Historial de adherencia (US-32) | Familiar o cuidador | Menú desplegable de período | Últimos 7 días, Últimos 30 días | Resumen del período con el porcentaje de adherencia y de puntualidad, la tendencia y las tomas recientes (a tiempo, tardías u omitidas). Si no hay tomas definitivas se muestra un estado vacío. |

Las recomendaciones de adherencia (US-34) usan siempre los últimos 30 días y no tienen filtros. El Landing Page tampoco tiene buscador: el visitante se mueve con la barra de navegación fija y las anclas de cada sección, como se describe en 3.1.2.5.

#### 3.1.2.5. Navigation Systems



##### App del adulto mayor

Navegación reducida a lo esencial, con un máximo de 3 accesos principales para minimizar la carga cognitiva identificada en las entrevistas:

| Sección | Contenido | Historias relacionadas |
| --- | --- | --- |
| Inicio | Próxima toma y confirmación por toque o voz | US-20, US-06, TS-11 |
| Mi medicación | Agenda diaria y detalle de cada tratamiento (solo lectura) | US-24, US-19, US-21 |
| Ajustes | Accesibilidad: tamaño de texto, contraste, lectura asistida | US-35, US-36, US-38 |

##### App del familiar o cuidador

Barra de navegación inferior con 5 secciones, el máximo definido en Tata Design Foundations:

| Tab | Contenido | Epic |
| --- | --- | --- |
| Inicio | Estado reciente del adulto mayor y alertas abiertas | EPIC-04 |
| Medicación | Tratamientos, medicamentos e inventario | EPIC-02, EPIC-07 |
| Adherencia | Resumen semanal, historial y patrones detectados | EPIC-05 |
| Alertas | Detalle, contacto y seguimiento de alertas | EPIC-04 |
| Cuenta | Vínculo, plan/suscripción y accesibilidad | EPIC-01, EPIC-08, EPIC-06 |

##### Landing Page

Navegación de una sola página con anclas, sin cambiar de URL entre secciones, para que el visitante recorra la propuesta de valor sin fricción:

| Sección (ancla) | Contenido | Historia relacionada |
| --- | --- | --- |
| Inicio | Propuesta de valor de Tata | US-46 |
| Funcionalidades | Principales funcionalidades del producto | US-47 |
| Planes | Comparación de planes disponibles | US-48 |
| Comenzar | CTA hacia registro o contacto | US-49 |

### 3.1.3. Landing Page UI Design

La landing presenta la propuesta de Tata, sus funcionalidades, planes y contacto. Las versiones desktop y mobile comparten el contenido y adaptan su distribución al ancho de pantalla.

<p align="center">
  <img src="assets/landing-foundations.png" alt="Fundamentos visuales de la landing" width="960">
</p>

*Figura. Fundamentos de diseño de la landing page. Nota. Elaboración propia; exportación del tablero de Figma.*

Enlace a tablero de figma:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=557-2


#### 3.1.3.1. Landing Page Wireframe

Los wireframes definen la navegación, el orden de las secciones y la distribución del contenido en desktop y mobile.

<p align="center">
  <img src="assets/landing-page-wireframe-desktop.png" alt="Wireframe de la landing page en versión desktop" width="960">
</p>

*Figura. Wireframe desktop de la landing page de Tata.*

*Nota. Elaboración propia.*

<p align="center">
  <img src="assets/landing-page-wireframe-mobile.png" alt="Wireframe de la landing page en versión mobile" width="960">
</p>

*Figura. Wireframe mobile de la landing page de Tata.*

*Nota. Elaboración propia.*

Wireframes originales: desktop y mobile:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=546-2


#### 3.1.3.2. Landing Page Mock-up

Los mockups aplican la identidad de Tata sobre la estructura de la landing, con fotografía, tarjetas, tipografía y botones adaptados a ambos formatos.

<p align="center">
  <img src="assets/landing-page-mockup-desktop.png" alt="Mock-up de la landing page en versión desktop" width="960">
</p>

*Figura. Mock-up desktop de la landing page de Tata.*

*Nota. Elaboración propia.*

<p align="center">
  <img src="assets/landing-page-mockup-mobile.png" alt="Mock-up de la landing page en versión mobile" width="960">
</p>

*Figura. Mock-up mobile responsive de la landing page de Tata.*

*Nota. Elaboración propia.*

Mock-ups originales: desktop y mobile:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=400-2


### 3.1.4. Mobile Applications UX/UI Design

El diseño móvil comprende 70 variantes en español, organizadas en diez filas de siete vistas. Incluye pantallas principales, validaciones y resultados de las acciones.



#### 3.1.4.1. Mobile Applications Wireframes

Las diez filas de wireframes presentan la estructura, los campos y las acciones de las 70 variantes.

Fuente: tablero de Figma:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=260-2


##### 01. Entry, Onboarding & Access

El acceso reúne la landing resumida, onboarding, registro, vinculación, PIN e inicio de sesión. Los campos y acciones conservan una jerarquía común.

**Pantallas incluidas:** 01 Landing - Value & Features; 02 Landing - Plans & Contact; 03 Onboarding; 04 Caregiver Registration; 05 Link & Consent; 06 PIN Access; 07 Login.

<p align="center">
  <img src="assets/mobile-app-wireframes-entry-onboarding-access.png" alt="Wireframes de entrada, onboarding y acceso" width="960">
</p>

*Figura. Wireframes de entrada, onboarding y acceso a Tata.*

*Nota. Elaboración propia.*

##### 02. Older Adult Daily Experience

La experiencia del adulto mayor reúne Inicio, medicamentos, detalle, agenda, confirmación de toma y accesibilidad. La próxima toma ocupa el primer nivel de atención.

**Pantallas incluidas:** 08 Home; 09 My Medications; 10 Medication Detail; 11 Weekly Schedule; 12 Voice Confirmation; 13 Dose Confirmed; 14 Accessibility.

<p align="center">
  <img src="assets/mobile-app-wireframes-older-adult-daily-experience.png" alt="Wireframes de la experiencia diaria del adulto mayor" width="960">
</p>

*Figura. Wireframes de la experiencia diaria del adulto mayor.*

*Nota. Elaboración propia.*

##### 03. Monitoring, Insights & Adult Notes

El seguimiento reúne el resumen familiar, persona vinculada, alertas, historial, recomendaciones y notas del adulto mayor. El estado reciente y las acciones de seguimiento se presentan en tarjetas.

**Pantallas incluidas:** 15 Family Summary; 16 Linked Person; 17 Alerts; 18 Alert Detail; 19 History & Insights; 20 Adherence Recommendations; 21 Notes - Adult.

<p align="center">
  <img src="assets/mobile-app-wireframes-monitoring-insights-adult-notes.png" alt="Wireframes de seguimiento, insights y notas del adulto mayor" width="960">
</p>

*Figura. Wireframes de seguimiento familiar, alertas, insights y notas del adulto mayor.*

*Nota. Elaboración propia.*

##### 04. Caregiver Treatment Management & Notes

La gestión del cuidador reúne el registro de medicamentos, la creación y administración del tratamiento, inventario, notificaciones, notas y suscripción.

**Pantallas incluidas:** 22 Add Medication - Caregiver; 23 Create Treatment; 24 Treatment Management; 25 Inventory & Restock; 26 Notification Preferences; 27 Notes - Caregiver; 28 Plan & Subscription.

<p align="center">
  <img src="assets/mobile-app-wireframes-caregiver-treatment-management-notes.png" alt="Wireframes de gestión del tratamiento y notas del cuidador" width="960">
</p>

*Figura. Wireframes de gestión del tratamiento, inventario, notificaciones, notas y suscripción.*

*Nota. Elaboración propia.*

##### 05. Access, Registration & Consent States

Las variantes de acceso muestran la creación de PIN, credenciales incorrectas, bloqueo, correo duplicado, verificación vencida, código inválido y consentimiento requerido.

**Pantallas incluidas:** 29 PIN Setup; 30 PIN Incorrect; 31 PIN Temporarily Blocked; 32 Duplicate Email; 33 Verification Expired; 34 Invalid Link Code; 35 Consent Required.

<p align="center">
  <img src="assets/mobile-app-wireframes-access-registration-consent-states.png" alt="Wireframes de validaciones de acceso, registro y consentimiento" width="960">
</p>

*Figura. Wireframes de validaciones de acceso, registro y consentimiento.*

*Nota. Elaboración propia.*

##### 06. Medication, Reminder & Adherence States

Las variantes de medicación muestran validaciones, edición, desactivación, recordatorio de toma, error de voz, toma ya confirmada y ausencia de datos de adherencia.

**Pantallas incluidas:** 36 Medication Required Fields Error; 37 Medication Updated; 38 Medication Deactivated; 39 Medication Reminder Due; 40 Voice Not Recognized; 41 Dose Already Confirmed; 42 No Adherence Data.

<p align="center">
  <img src="assets/mobile-app-wireframes-medication-reminder-adherence-states.png" alt="Wireframes de estados de medicamentos, recordatorios y adherencia" width="960">
</p>

*Figura. Wireframes de validaciones de medicamentos, recordatorios y adherencia.*

*Nota. Elaboración propia.*

##### 07. Treatment & Dose States

Las variantes del tratamiento muestran datos incompletos, pausa, acceso restringido, ausencia de próxima toma y detalle de toma pendiente, confirmada o tardía.

**Pantallas incluidas:** 43 Treatment Incomplete; 44 Treatment Paused; 45 Treatment Access Denied; 46 No Next Dose; 47 Dose Detail - Pending; 48 Dose Detail - Confirmed; 49 Dose Detail - Late.

<p align="center">
  <img src="assets/mobile-app-wireframes-treatment-dose-states.png" alt="Wireframes de estados de tratamiento y toma" width="960">
</p>

*Figura. Wireframes de estados de tratamiento y de una toma.*

*Nota. Elaboración propia.*

##### 08. Omission, Reinforcement & Follow-up States

Las variantes de seguimiento de la toma muestran omisión, recordatorio reforzado, confirmación tardía, agenda con estados, historial vacío y contacto no disponible.

**Pantallas incluidas:** 50 Dose Detail - Omitted; 51 Reinforced Reminder; 52 Late Dose Confirmed; 53 Omission Preserved; 54 Agenda With Statuses; 55 Empty Intake History; 56 Contact Unavailable.

<p align="center">
  <img src="assets/mobile-app-wireframes-omission-reinforcement-follow-up.png" alt="Wireframes de omisiones, recordatorios reforzados y seguimiento" width="960">
</p>

*Figura. Wireframes de omisiones, recordatorios reforzados y seguimiento.*

*Nota. Elaboración propia.*

##### 09. Follow-up & Accessibility States

Las variantes de seguimiento y accesibilidad muestran notas guardadas, alertas atendidas, cambio de periodo, evidencia insuficiente, texto grande, contraste y movimiento reducido.

**Pantallas incluidas:** 57 Follow-up Note Saved; 58 Alert Attended; 59 Adherence Period Changed; 60 Insufficient Evidence; 61 Large Text Enabled; 62 High Contrast Enabled; 63 Reduced Motion Enabled.

<p align="center">
  <img src="assets/mobile-app-wireframes-follow-up-accessibility-states.png" alt="Wireframes de seguimiento y accesibilidad" width="960">
</p>

*Figura. Wireframes de seguimiento, evidencia y configuraciones de accesibilidad.*

*Nota. Elaboración propia.*

##### 10. Preferences, Inventory, Subscription & Internationalization

Las variantes finales muestran ayuda de lectura, preferencias guardadas, validación de inventario, reposición, suscripción, destino externo e idioma.

**Pantallas incluidas:** 64 Reading Assistance Enabled; 65 Notification Preferences Saved; 66 Invalid Inventory Quantity; 67 Stock Replenished; 68 Subscription Updated; 69 External Destination Unavailable; 70 Internationalization.

<p align="center">
  <img src="assets/mobile-app-wireframes-preferences-inventory-subscription-states.png" alt="Wireframes de preferencias, inventario, suscripción e internacionalización" width="960">
</p>

*Figura. Wireframes de preferencias guardadas, inventario, suscripción, destino externo e internacionalización.*

*Nota. Elaboración propia.*

#### 3.1.4.2. Mobile Applications Wireflow Diagrams

Los dieciséis wireflows relacionan los objetivos de ambos perfiles con las vistas y sus resultados alternos.



##### WF01. Acceso con PIN y consulta de próxima toma

El adulto mayor crea o ingresa su PIN y consulta la próxima toma. El recorrido incluye PIN incorrecto, bloqueo y ausencia de una toma programada.

<p align="center">
  <img src="assets/mobile-app-wireflow-pin-access-next-dose.png" alt="WF01 acceso con PIN y próxima toma" width="960">
</p>

*Figura. WF01, acceso con PIN y consulta de la próxima toma.*

*Nota. Elaboración propia.*

##### WF02. Confirmación de una toma por toque o por voz

El adulto mayor confirma una toma por toque o voz. El flujo incluye voz no reconocida, toma ya confirmada, registro tardío y omisión.

<p align="center">
  <img src="assets/mobile-app-wireflow-dose-confirmation.png" alt="WF02 confirmación de toma" width="960">
</p>

*Figura. WF02, confirmación de una toma por toque o por voz y estados posteriores.*

*Nota. Elaboración propia.*

##### WF03. Consulta de medicamentos y estados de una pauta

El adulto mayor consulta sus medicamentos y abre el detalle de una toma. Los estados distinguen tomas pendientes, confirmadas, tardías y omitidas.

<p align="center">
  <img src="assets/mobile-app-wireflow-medications-dose-states.png" alt="WF03 medicamentos y estados de toma" width="960">
</p>

*Figura. WF03, consulta de medicamentos y estados de una pauta.*

*Nota. Elaboración propia.*

##### WF04. Consulta de agenda y visualización de estados

El adulto mayor consulta la agenda y reconoce el estado de las tomas programadas.

<p align="center">
  <img src="assets/mobile-app-wireflow-schedule-dose-statuses.png" alt="WF04 agenda y estados" width="960">
</p>

*Figura. WF04, consulta de agenda semanal y visualización de estados.*

*Nota. Elaboración propia.*

##### WF05. Configuración de accesibilidad

El adulto mayor ajusta texto, contraste, movimiento, ayuda de lectura e idioma desde Accesibilidad.

<p align="center">
  <img src="assets/mobile-app-wireflow-accessibility-preferences.png" alt="WF05 accesibilidad" width="960">
</p>

*Figura. WF05, configuración y persistencia de preferencias de accesibilidad.*

*Nota. Elaboración propia.*

##### WF06. Registro y vinculación del familiar o cuidador

El familiar crea su cuenta, verifica el correo y solicita un vínculo con consentimiento del adulto mayor. El flujo incluye validaciones del registro y del código.

<p align="center">
  <img src="assets/mobile-app-wireflow-registration-link-consent.png" alt="WF06 registro y vinculación" width="960">
</p>

*Figura. WF06, registro, verificación y vinculación con consentimiento.*

*Nota. Elaboración propia.*

##### WF07. Registro de medicamento y gestión del tratamiento

El familiar registra un medicamento, define la pauta y administra el tratamiento. Las variantes muestran datos incompletos, pausa y acceso restringido.

<p align="center">
  <img src="assets/mobile-app-wireflow-medication-treatment-management.png" alt="WF07 medicamento y tratamiento" width="960">
</p>

*Figura. WF07, registro de medicamento y gestión del tratamiento.*

*Nota. Elaboración propia.*

##### WF08. Seguimiento familiar, historial y alertas

El familiar consulta el resumen, historial y alertas. Los resultados incluyen historial vacío, ausencia de datos y cambio de periodo.

<p align="center">
  <img src="assets/mobile-app-wireflow-family-history-alerts.png" alt="WF08 seguimiento historial y alertas" width="960">
</p>

*Figura. WF08, seguimiento familiar, historial y alertas.*

*Nota. Elaboración propia.*

##### WF09. Atención de alertas e intervención del cuidador

El familiar abre una alerta y registra una intervención mediante contacto o nota. El resultado identifica la alerta atendida y la indisponibilidad del contacto.

<p align="center">
  <img src="assets/mobile-app-wireflow-alert-intervention.png" alt="WF09 atención de alertas" width="960">
</p>

*Figura. WF09, atención de alertas y registro de intervención.*

*Nota. Elaboración propia.*

##### WF10. Recomendaciones basadas en evidencia

El familiar consulta recomendaciones y revisa el tratamiento asociado. El flujo distingue los periodos con datos y los resultados con evidencia insuficiente.

<p align="center">
  <img src="assets/mobile-app-wireflow-evidence-recommendations.png" alt="WF10 recomendaciones y evidencia" width="960">
</p>

*Figura. WF10, análisis de adherencia y recomendaciones basadas en evidencia.*

*Nota. Elaboración propia.*

##### WF11. Inventario y reposición

El familiar consulta el stock y registra una reposición. La validación conserva el inventario ante cantidades inválidas.

<p align="center">
  <img src="assets/mobile-app-wireflow-inventory-restock.png" alt="WF11 inventario y reposición" width="960">
</p>

*Figura. WF11, control de inventario y registro de reposición.*

*Nota. Elaboración propia.*

##### WF12. Preferencias de notificación

El familiar configura las preferencias de notificación y guarda los cambios.

<p align="center">
  <img src="assets/mobile-app-wireflow-notification-preferences.png" alt="WF12 preferencias de notificación" width="960">
</p>

*Figura. WF12, configuración y guardado de preferencias de notificación.*

*Nota. Elaboración propia.*

##### WF13. Plan y suscripción

El familiar consulta su plan, elige una opción y recibe la confirmación del cambio de suscripción.

<p align="center">
  <img src="assets/mobile-app-wireflow-plan-subscription.png" alt="WF13 plan y suscripción" width="960">
</p>

*Figura. WF13, consulta y actualización del plan de suscripción.*

*Nota. Elaboración propia.*

##### WF14. Edición o desactivación de un medicamento

El familiar edita o desactiva un medicamento desde la gestión del tratamiento.

<p align="center">
  <img src="assets/mobile-app-wireflow-edit-disable-medication.png" alt="WF14 editar y desactivar medicamento" width="960">
</p>

*Figura. WF14, edición y desactivación de un medicamento.*

*Nota. Elaboración propia.*

##### WF15. Recordatorio reforzado, confirmación tardía y omisión

El adulto mayor recibe un recordatorio reforzado y confirma la toma dentro del periodo de tolerancia. La omisión conserva su estado cuando corresponde.

<p align="center">
  <img src="assets/mobile-app-wireflow-reinforced-reminder-late-omission.png" alt="WF15 recordatorio reforzado confirmación tardía y omisión" width="960">
</p>

*Figura. WF15, recordatorio reforzado, confirmación tardía y omisión.*

*Nota. Elaboración propia.*

##### WF16. Landing, comparación de planes y destino externo no disponible

El visitante consulta la propuesta de Tata, compara planes y continúa hacia acceso, registro o contacto. El recorrido incluye un destino externo no disponible.

<p align="center">
  <img src="assets/mobile-app-wireflow-landing-plans-external-destination.png" alt="WF16 landing planes y destino externo" width="960">
</p>

*Figura. WF16, navegación del visitante, comparación de planes y destino externo no disponible.*

*Nota. Elaboración propia.*

#### 3.1.4.3. Mobile Applications Mock-ups

Los mockups presentan las mismas 70 variantes con el sistema visual de Tata y conservan la numeración de los wireframes.

tablero de mock-ups:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=31-2


##### 01. Entry, Onboarding & Access

El acceso reúne la landing resumida, onboarding, registro, vinculación, PIN e inicio de sesión. Los campos y acciones conservan una jerarquía común.

**Pantallas incluidas:** 01 Landing - Value & Features; 02 Landing - Plans & Contact; 03 Onboarding; 04 Caregiver Registration; 05 Link & Consent; 06 PIN Access; 07 Login.

<p align="center">
  <img src="assets/mobile-app-mockups-entry-onboarding-access.png" alt="Mock-ups de entrada, onboarding y acceso" width="960">
</p>

*Figura. Mock-ups de entrada, onboarding y acceso a Tata.*

*Nota. Elaboración propia.*

##### 02. Older Adult Daily Experience

La experiencia del adulto mayor reúne Inicio, medicamentos, detalle, agenda, confirmación de toma y accesibilidad. La próxima toma ocupa el primer nivel de atención.

**Pantallas incluidas:** 08 Home; 09 My Medications; 10 Medication Detail; 11 Weekly Schedule; 12 Voice Confirmation; 13 Dose Confirmed; 14 Accessibility.

<p align="center">
  <img src="assets/mobile-app-mockups-older-adult-daily-experience.png" alt="Mock-ups de la experiencia diaria del adulto mayor" width="960">
</p>

*Figura. Mock-ups de la experiencia diaria del adulto mayor.*

*Nota. Elaboración propia.*

##### 03. Monitoring, Insights & Adult Notes

El seguimiento reúne el resumen familiar, persona vinculada, alertas, historial, recomendaciones y notas del adulto mayor. El estado reciente y las acciones de seguimiento se presentan en tarjetas.

**Pantallas incluidas:** 15 Family Summary; 16 Linked Person; 17 Alerts; 18 Alert Detail; 19 History & Insights; 20 Adherence Recommendations; 21 Notes - Adult.

<p align="center">
  <img src="assets/mobile-app-mockups-monitoring-insights-adult-notes.png" alt="Mock-ups de seguimiento, insights y notas del adulto mayor" width="960">
</p>

*Figura. Mock-ups de seguimiento familiar, alertas, insights y notas del adulto mayor.*

*Nota. Elaboración propia.*

##### 04. Caregiver Treatment Management & Notes

La gestión del cuidador reúne el registro de medicamentos, la creación y administración del tratamiento, inventario, notificaciones, notas y suscripción.

**Pantallas incluidas:** 22 Add Medication - Caregiver; 23 Create Treatment; 24 Treatment Management; 25 Inventory & Restock; 26 Notification Preferences; 27 Notes - Caregiver; 28 Plan & Subscription.

<p align="center">
  <img src="assets/mobile-app-mockups-caregiver-treatment-management-notes.png" alt="Mock-ups de gestión del tratamiento y notas del cuidador" width="960">
</p>

*Figura. Mock-ups de gestión del tratamiento, inventario, notificaciones, notas y suscripción.*

*Nota. Elaboración propia.*

##### 05. Access, Registration & Consent States

Las variantes de acceso muestran la creación de PIN, credenciales incorrectas, bloqueo, correo duplicado, verificación vencida, código inválido y consentimiento requerido.

**Pantallas incluidas:** 29 PIN Setup; 30 PIN Incorrect; 31 PIN Temporarily Blocked; 32 Duplicate Email; 33 Verification Expired; 34 Invalid Link Code; 35 Consent Required.

<p align="center">
  <img src="assets/mobile-app-mockups-access-registration-consent-states.png" alt="Mock-ups de validaciones de acceso registro y consentimiento" width="960">
</p>

*Figura. Mock-ups de validaciones de acceso, registro y consentimiento.*

*Nota. Elaboración propia.*

##### 06. Medication, Reminder & Adherence States

Las variantes de medicación muestran validaciones, edición, desactivación, recordatorio de toma, error de voz, toma ya confirmada y ausencia de datos de adherencia.

**Pantallas incluidas:** 36 Medication Required Fields Error; 37 Medication Updated; 38 Medication Deactivated; 39 Medication Reminder Due; 40 Voice Not Recognized; 41 Dose Already Confirmed; 42 No Adherence Data.

<p align="center">
  <img src="assets/mobile-app-mockups-medication-reminder-adherence-states.png" alt="Mock-ups de medicamentos recordatorios y adherencia" width="960">
</p>

*Figura. Mock-ups de validaciones de medicamentos, recordatorios y adherencia.*

*Nota. Elaboración propia.*

##### 07. Treatment & Dose States

Las variantes del tratamiento muestran datos incompletos, pausa, acceso restringido, ausencia de próxima toma y detalle de toma pendiente, confirmada o tardía.

**Pantallas incluidas:** 43 Treatment Incomplete; 44 Treatment Paused; 45 Treatment Access Denied; 46 No Next Dose; 47 Dose Detail - Pending; 48 Dose Detail - Confirmed; 49 Dose Detail - Late.

<p align="center">
  <img src="assets/mobile-app-mockups-treatment-dose-states.png" alt="Mock-ups de estados de tratamiento y toma" width="960">
</p>

*Figura. Mock-ups de estados de tratamiento y de una toma.*

*Nota. Elaboración propia.*

##### 08. Omission, Reinforcement & Follow-up States

Las variantes de seguimiento de la toma muestran omisión, recordatorio reforzado, confirmación tardía, agenda con estados, historial vacío y contacto no disponible.

**Pantallas incluidas:** 50 Dose Detail - Omitted; 51 Reinforced Reminder; 52 Late Dose Confirmed; 53 Omission Preserved; 54 Agenda With Statuses; 55 Empty Intake History; 56 Contact Unavailable.

<p align="center">
  <img src="assets/mobile-app-mockups-omission-reinforcement-follow-up.png" alt="Mock-ups de omisiones y seguimiento" width="960">
</p>

*Figura. Mock-ups de omisiones, recordatorios reforzados y seguimiento.*

*Nota. Elaboración propia.*

##### 09. Follow-up & Accessibility States

Las variantes de seguimiento y accesibilidad muestran notas guardadas, alertas atendidas, cambio de periodo, evidencia insuficiente, texto grande, contraste y movimiento reducido.

**Pantallas incluidas:** 57 Follow-up Note Saved; 58 Alert Attended; 59 Adherence Period Changed; 60 Insufficient Evidence; 61 Large Text Enabled; 62 High Contrast Enabled; 63 Reduced Motion Enabled.

<p align="center">
  <img src="assets/mobile-app-mockups-follow-up-accessibility-states.png" alt="Mock-ups de seguimiento y accesibilidad" width="960">
</p>

*Figura. Mock-ups de seguimiento, evidencia y configuraciones de accesibilidad.*

*Nota. Elaboración propia.*

##### 10. Preferences, Inventory, Subscription & Internationalization

Las variantes finales muestran ayuda de lectura, preferencias guardadas, validación de inventario, reposición, suscripción, destino externo e idioma.

**Pantallas incluidas:** 64 Reading Assistance Enabled; 65 Notification Preferences Saved; 66 Invalid Inventory Quantity; 67 Stock Replenished; 68 Subscription Updated; 69 External Destination Unavailable; 70 Internationalization.

<p align="center">
  <img src="assets/mobile-app-mockups-preferences-inventory-subscription-states.png" alt="Mock-ups de preferencias inventario suscripción e internacionalización" width="960">
</p>

*Figura. Mock-ups de preferencias guardadas, inventario, suscripción, destino externo e internacionalización.*

*Nota. Elaboración propia.*

#### 3.1.4.4. Mobile Applications User Flow Diagrams

Los recorridos agrupan las acciones por perfil y objetivo. La tabla relaciona los puntos de entrada, decisiones y resultados con sus wireflows.

| Perfil | Objetivo | Recorrido y decisiones | Diagrama |
| --- | --- | --- | --- |
| Adulto mayor | Acceder y consultar la próxima toma | Ingresar PIN  /  validar acceso  /  Inicio  /  próxima toma; el PIN incorrecto y el bloqueo ofrecen estados alternos. | WF01 |
| Adulto mayor | Confirmar una toma | Próxima toma  /  confirmar por toque o voz  /  resultado; la voz no reconocida permite reintentar y una toma confirmada conserva su registro. | WF02 |
| Adulto mayor | Consultar medicación y agenda | Medicamentos  /  detalle; Agenda  /  toma  /  estado pendiente, confirmado, tardío u omitido. | WF03-WF04 |
| Adulto mayor | Ajustar accesibilidad | Más  /  Accesibilidad  /  elegir preferencia  /  interfaz con ajuste aplicado. | WF05 |
| Familiar/cuidador | Crear cuenta y vincular al adulto | Registro  /  verificación  /  código de vínculo  /  solicitud  /  consentimiento; los datos inválidos permiten corregir el paso. | WF06 |
| Familiar/cuidador | Configurar y administrar un tratamiento | Registrar medicamento  /  definir pauta  /  gestionar tratamiento; editar, pausar o desactivar según la acción elegida. | WF07, WF14 |
| Familiar/cuidador | Revisar adherencia y actuar ante una alerta | Resumen  /  persona vinculada  /  historial o alertas  /  detalle  /  contacto o nota  /  alerta atendida. | WF08-WF10 |
| Familiar/cuidador | Mantener la continuidad del cuidado | Inventario  /  reposición  /  cantidad actualizada; preferencias  /  guardar; plan  /  elegir  /  suscripción actualizada. | WF11-WF13 |
| Adulto mayor y familiar | Gestionar una toma fuera de horario | Recordatorio reforzado  /  confirmación tardía u omisión conservada  /  agenda e historial. | WF15 |
| Visitante | Conocer Tata y elegir un plan | Propuesta de valor  /  funciones  /  comparación de planes  /  registro o contacto; el destino externo dispone de un estado de indisponibilidad. | WF16 |

tablero de wireflows:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=283-2


#### 3.1.4.5. Mobile Applications Prototyping

El prototipo conecta las vistas y sus acciones para recorrer el acceso, tratamiento, tomas y seguimiento familiar. La función de idioma permite utilizar la interfaz en inglés mediante la variante EN.

<p align="center">
  <img src="assets/mobile-app-prototyping-overview.png" alt="Vista general del prototipo móvil" width="960">
</p>

*Figura. Vista general de las 70 pantallas utilizadas en el prototipo interactivo de Tata.*

*Nota. Elaboración propia.*

<p align="center">
  <img src="assets/mobile-app-prototyping-older-adult-bottom-navigation.png" alt="Prototipo de navegación inferior del adulto mayor" width="960">
</p>

*Figura. Navegación inferior interactiva correspondiente al perfil del adulto mayor.*

*Nota. Elaboración propia.*

<p align="center">
  <img src="assets/mobile-app-prototyping-caregiver-bottom-navigation.png" alt="Prototipo de navegación inferior del familiar o cuidador" width="960">
</p>

*Figura. Navegación inferior interactiva correspondiente al perfil del familiar o cuidador.*

*Nota. Elaboración propia.*

Enlace a prototipo:

https://www.figma.com/proto/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=563-5


Enlace a archivo de diseño:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=563-2


prototipo original de Figma:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=563-2

 <br><br>

# Capítulo IV: Product Implementation & Validation

## 4.1. Software Configuration Management

### 4.1.1. Software Development Environment Configuration

El equipo utiliza herramientas de planificación, diseño, desarrollo y despliegue para la landing, los servicios web y la aplicación Android.

| Actividad | Herramientas | Uso |
| --- | --- | --- |
| Planificación | Trello y GitHub | Historias, tareas y control de versiones |
| Diseño | Figma, UXPressia y Miro | Interfaces y artefactos de diseño |
| Landing | WebStorm, HTML, CSS y JavaScript | Desarrollo del sitio responsive |
| Servicios web | IntelliJ IDEA, Java, Spring Boot y Maven | API REST y pruebas |
| Android | Android Studio, Kotlin, Compose y Gradle | Aplicación nativa y pruebas |
| Persistencia | PostgreSQL y Room | Datos del servicio y almacenamiento local |
| Integración y despliegue | GitHub Actions, Render, Neon y GitHub Pages | Compilación, pruebas y publicación |

Enlace a tablero:

https://trello.com/b/wuHmMypU/apps-moviles

Enlace a Figma:

https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth

Enlace a Android Studio:

https://developer.android.com/studio

Enlace a Spring Boot:

https://spring.io/projects/spring-boot

### 4.1.2. Source Code Management

El equipo trabaja con GitFlow. Las historias se desarrollan en ramas feature, se revisan mediante Pull Requests y se integran en develop; las versiones estables se publican desde main con una etiqueta de release.

| Rama | Uso |
| --- | --- |
| main | Versiones estables |
| develop | Integración del trabajo |
| feature/ | Desarrollo de historias |
| fix/ | Correcciones |
| release/ | Preparación de versiones |
| hotfix/ | Correcciones de una versión publicada |

Los commits utilizan Conventional Commits, con tipo, alcance y descripción. Las releases siguen Semantic Versioning; v1.0.0 identifica la versión publicada de los productos.

**Landing Page**

<p align="center">
  <img src="assets/repository-evidence/landing-repository.png" alt="Repositorio de Landing Page en GitHub" width="960">
</p>

*Figura. Repositorio de Landing Page en GitHub.*

Enlace a repositorio:

https://github.com/vitaHealth-UPC/landing-page/tree/develop

**Web Services**

<p align="center">
  <img src="assets/repository-evidence/backend-repository.png" alt="Repositorio de Web Services en GitHub" width="960">
</p>

*Figura. Repositorio de Web Services en GitHub.*

Enlace a repositorio:

https://github.com/vitaHealth-UPC/web-services/tree/develop

**Aplicación Android**

<p align="center">
  <img src="assets/repository-evidence/android-repository.png" alt="Repositorio de Aplicación Android en GitHub" width="960">
</p>

*Figura. Repositorio de Aplicación Android en GitHub.*

Enlace a repositorio:

https://github.com/vitaHealth-UPC/mobile-android/tree/develop

### 4.1.3. Source Code Style Guide & Conventions

El código utiliza nombres en inglés y conceptos del dominio. Los textos de la interfaz se mantienen en recursos; el español es el idioma inicial y la función de idioma habilita la variante EN.

| Tecnología | Convenciones |
| --- | --- |
| HTML | Elementos semánticos, etiquetas y atributos en minúsculas |
| CSS | Clases descriptivas, variables de diseño y reglas responsive |
| JavaScript | lowerCamelCase, funciones breves y textos de interfaz separados |
| Java | Clases en PascalCase, métodos en lowerCamelCase y paquetes por bounded context y capa |
| Kotlin | Composables en PascalCase, estado en ViewModels y módulos por bounded context |
| SQL | Nombres consistentes y relaciones definidas mediante claves |
| Pruebas | Nombres que describen el comportamiento y resultado esperado |
| Git | Commits con tipo y alcance; Pull Requests con descripción y validación |

### 4.1.4. Software Deployment Configuration

GitHub Actions publica la landing en GitHub Pages. Render construye el backend desde su Dockerfile y utiliza PostgreSQL en Neon; Android recibe la URL del servicio mediante TATA_API_BASE_URL.

| Producto | Configuración |
| --- | --- |
| Landing | Workflow .github/workflows/pages.yml y publicación en GitHub Pages |
| Backend | Dockerfile, perfil prod, PORT y variables de conexión a PostgreSQL |
| Base de datos | Conexión administrada con credenciales en el entorno del servicio |
| Android | Compilación de APK con Gradle y API_BASE_URL en BuildConfig |

```powershell
.\gradlew.bat :app:assembleDebug -PTATA_API_BASE_URL=https://web-services-yzxl.onrender.com/
```

<p align="center">
  <img src="assets/software-architecture-deployment-diagram.svg" alt="Diagrama de despliegue de Tata" width="960">
</p>

*Figura. Diagrama de despliegue de Tata.*

Enlace a landing:

https://vitahealth-upc.github.io/landing-page/

Enlace a Swagger UI:

https://web-services-yzxl.onrender.com/swagger-ui/index.html

## 4.2. Landing Page & Mobile Application Implementation

### 4.2.1. Sprint 1

#### 4.2.1.1. Sprint Planning 1

Sprint 1 reúne el acceso y la vinculación familiar, la configuración del tratamiento, la próxima toma y la landing. El alcance comprende 25 historias y 81 Story Points.

| Campo | Detalle |
| --- | --- |
| **Sprint #** | Sprint 1 |
| **Sprint Planning Background** | |
| Date | 2026-09-28 (fecha propuesta para el cronograma del Sprint 1) |
| Time | 19:00, hora de Perú (horario propuesto) |
| Location | Reunión virtual (modalidad propuesta) |
| Prepared By | Diaz Yurivilca, Sofia |
| Attendees (to the meeting) | Quispe Pérez, Eder Edu / Diaz Yurivilca, Sofia / Morales Venegas, David Joel / Cabrera Novoa, Leonardo Moises / Alfaro Mallma, Joaquín Alberto / Velasquez Laquihuanaco, Eduardo David |
| **Sprint 0 Review Summary** | |
| Review | El antecedente del Sprint 1 comprende la definición del producto, requisitos y diseño de la solución. |
| Retrospective Summary | El equipo organiza el trabajo por historias y bounded contexts, con revisión de cambios mediante Pull Requests. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | Nuestro foco es ofrecer al familiar un recorrido desde conocer Tata hasta configurar el cuidado del adulto mayor. Esto facilita el acceso al producto y la organización de su medicación. El cumplimiento se evalúa mediante registro, vínculo con consentimiento, tratamiento y consulta de la próxima toma. |
| Sprint 1 Velocity | 81 Story Points (asignación inicial del Product Backlog; primer sprint, sin velocidad histórica previa) |
| Sum of Story Points | 81 Story Points |

**User Stories incluidas en el Sprint 1**

| Story ID | Título | Epic | Story Points |
| --- | --- | --- | --- |
| US-05 | Recordatorio de toma de medicamento | EPIC-03 | 3 |
| US-03 | Registro de un nuevo medicamento | EPIC-02 | 5 |
| US-02 | Vinculación con la cuenta del adulto mayor | EPIC-01 | 5 |
| US-14 | Creación de un tratamiento | EPIC-02 | 3 |
| US-15 | Definición de dosis y frecuencia | EPIC-02 | 3 |
| US-16 | Configuración de horarios e instrucciones | EPIC-02 | 3 |
| US-17 | Configuración de recordatorios | EPIC-02 | 3 |
| US-20 | Consulta de la próxima toma | EPIC-03 | 2 |
| US-46 | Consulta de la propuesta de valor de Tata | EPIC-09 | 2 |
| US-47 | Consulta de funcionalidades principales | EPIC-09 | 2 |
| US-49 | Continuación hacia registro o contacto | EPIC-09 | 2 |
| US-50 | Acceso adaptable al Landing Page | EPIC-09 | 3 |
| US-48 | Comparación de planes disponibles | EPIC-09 | 2 |
| US-10 | Registro de cuenta del familiar | EPIC-01 | 3 |
| US-11 | Verificación del correo del familiar | EPIC-01 | 2 |
| US-01 | Ingreso simplificado a la aplicación | EPIC-01 | 3 |
| US-12 | Registro del perfil del adulto mayor | EPIC-01 | 3 |
| US-13 | Consentimiento para establecer el vínculo | EPIC-01 | 3 |
| TS-03 | API de medicamentos y tratamientos | EPIC-02 | 5 |
| TS-08 | Servicio de generación de agenda de tomas | EPIC-03 | 5 |
| TS-02 | API de vinculación de cuidado | EPIC-01 | 5 |
| TS-07 | API de cuenta y sesión del familiar | EPIC-01 | 5 |
| TS-01 | Servicio de autenticación mediante PIN | EPIC-01 | 3 |
| SP-01 | Investigación de reconocimiento de voz | EPIC-03 | 3 |
| SP-03 | Investigación de ejecución en segundo plano | EPIC-03 | 3 |
| **Total** | | | **81** |

#### 4.2.1.2. Aspect Leaders and Collaborators

La matriz distribuye el liderazgo y la colaboración en los aspectos del Sprint 1. L identifica al líder y C al colaborador.

| Integrante | GitHub Username | Landing y UI | Backend | Pruebas | Reporte | Integración y release |
| --- | --- | --- | --- | --- | --- | --- |
| Morales Venegas, David Joel | David-std2 | L | C | C | C | C |
| Velasquez Laquihuanaco, Eduardo David | lalo-dev8 | C | L | C | C | C |
| Cabrera Novoa, Leonardo Moises | u202415820 | C | C | C | C | C |
| Diaz Yurivilca, Sofía | u20241a195-cmd | C | C | L | C | C |
| Alfaro Mallma, Alberto Joaquín | elprrr / elperro123xd | C | C | C | L | C |
| Quispe Pérez, Eder Edu | DuDu-0912 | C | C | C | C | L |

#### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog organiza las 25 historias de Sprint 1 en tareas de implementación y revisión. Las estimaciones expresan horas de trabajo para cada tarea.

<p align="center">
  <img src="assets/repository-evidence/sprint1-board.png" alt="Tablero de Trello con las historias de Sprint 1" width="960">
</p>

*Figura. Tablero de Trello con las historias de Sprint 1.*

Enlace a tablero:

https://trello.com/b/wuHmMypU/apps-moviles

| Historia | Título | Task ID | Tarea | Estimación (horas) | Responsable | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| US-05 | Recordatorio de toma de medicamento | S1-T01 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| US-03 | Registro de un nuevo medicamento | S1-T02 | Implementar vista, validaciones y consumo de API | 10 | David Morales | To-review |
| US-02 | Vinculación con la cuenta del adulto mayor | S1-T03 | Implementar vista, validaciones y consumo de API | 10 | David Morales | To-review |
| US-14 | Creación de un tratamiento | S1-T04 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| US-15 | Definición de dosis y frecuencia | S1-T05 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| US-16 | Configuración de horarios e instrucciones | S1-T06 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| US-17 | Configuración de recordatorios | S1-T07 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| US-20 | Consulta de la próxima toma | S1-T08 | Implementar vista, validaciones y consumo de API | 4 | David Morales | To-review |
| US-46 | Consulta de la propuesta de valor de Tata | S1-T09 | Implementar sección, adaptación responsive e idioma | 4 | David Morales | Done |
| US-47 | Consulta de funcionalidades principales | S1-T10 | Implementar sección, adaptación responsive e idioma | 4 | David Morales | Done |
| US-49 | Continuación hacia registro o contacto | S1-T11 | Implementar sección, adaptación responsive e idioma | 4 | David Morales | Done |
| US-50 | Acceso adaptable al Landing Page | S1-T12 | Implementar sección, adaptación responsive e idioma | 6 | David Morales | Done |
| US-48 | Comparación de planes disponibles | S1-T13 | Implementar sección, adaptación responsive e idioma | 4 | David Morales | Done |
| US-10 | Registro de cuenta del familiar | S1-T14 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| US-11 | Verificación del correo del familiar | S1-T15 | Implementar vista, validaciones y consumo de API | 4 | David Morales | To-review |
| US-01 | Ingreso simplificado a la aplicación | S1-T16 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| US-12 | Registro del perfil del adulto mayor | S1-T17 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| US-13 | Consentimiento para establecer el vínculo | S1-T18 | Implementar vista, validaciones y consumo de API | 6 | David Morales | To-review |
| TS-03 | API de medicamentos y tratamientos | S1-T19 | Implementar contrato y pruebas del servicio | 10 | Eduardo Velasquez | Done |
| TS-08 | Servicio de generación de agenda de tomas | S1-T20 | Implementar contrato y pruebas del servicio | 10 | Eduardo Velasquez | Done |
| TS-02 | API de vinculación de cuidado | S1-T21 | Implementar contrato y pruebas del servicio | 10 | Eduardo Velasquez | Done |
| TS-07 | API de cuenta y sesión del familiar | S1-T22 | Implementar contrato y pruebas del servicio | 10 | Eduardo Velasquez | Done |
| TS-01 | Servicio de autenticación mediante PIN | S1-T23 | Implementar contrato y pruebas del servicio | 6 | Eduardo Velasquez | Done |
| SP-01 | Investigación de reconocimiento de voz | S1-T24 | Revisar APIs Android y documentar el enfoque | 6 | Leonardo Cabrera | To-review |
| SP-03 | Investigación de ejecución en segundo plano | S1-T25 | Revisar APIs Android y documentar el enfoque | 6 | Leonardo Cabrera | To-review |

#### 4.2.1.4. Development Evidence for Sprint Review

La landing, el backend y Android se desarrollan en sus repositorios y se integran mediante Pull Requests. Los commits muestran la implementación y los ajustes de las historias.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| `vitaHealth-UPC/landing-page` | `feature/pricing-support` | `f1c6d8e` | `feat: localize pricing and support` | - | 02/10/2026 |
| `vitaHealth-UPC/landing-page` | `develop` | `82d1449` | `feat: implement pricing and support` | * feat: add Figma assets for pricing and support | 02/10/2026 |
| `vitaHealth-UPC/landing-page` | `feature/cta-footer` | `f3fda48` | `feat: add Figma assets for CTA and footer` | - | 02/10/2026 |
| `vitaHealth-UPC/landing-page` | `develop` | `b43b5b3` | `feat: implement pricing and support` | * feat: add Figma assets for pricing and support | 02/10/2026 |
| `vitaHealth-UPC/landing-page` | `develop` | `8121db2` | `feat: align English and mobile landing variants with Figma` | * feat: add English and mobile Figma assets | 02/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `e4b7f33` | `feat: list medications and treatments, expose medication lookup and document with OpenAPI` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `a20c0ba` | `feat: respect the voice confirmation preference when confirming by voice` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `8604122` | `feat: publish adherence patterns and consolidate weekly on a schedule` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `e8b4039` | `feat: show low stock and adherence insights in the older adult status` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `feature/ts-10-adherence-frontend-views` | `f362d4c` | `feat(analytics): add adherence summary and insights views for the family app` | - | 06/10/2026 |
| `vitaHealth-UPC/mobile-android` | `feature/ts-10-adherence-entry-point` | `84c8ee7` | `feat(analytics): show recent intakes classified as on time, late or omitted` | - | 06/10/2026 |
| `vitaHealth-UPC/mobile-android` | `feature/ts-10-adherence-entry-point` | `73ea0e4` | `feat(analytics): show detected omission pattern card linked to recommendations` | - | 06/10/2026 |
| `vitaHealth-UPC/mobile-android` | `feature/ts-10-adherence-entry-point` | `22b494f` | `feat(analytics): connect the adherence screens to the backend endpoints` | - | 06/10/2026 |
| `vitaHealth-UPC/mobile-android` | `feature/ts-10-adherence-entry-point` | `b3a71dc` | `feat(app): open the adherence history from the family summary` | - | 07/10/2026 |
| `vitaHealth-UPC/mobile-android` | `feature/ts-10-adherence-entry-point` | `ec5b326` | `feat(analytics): show the caregiver tab bar in the adherence screens` | - | 07/10/2026 |

<p align="center">
  <img src="assets/repository-evidence/landing-commits.png" alt="Historial de commits de landing-page" width="960">
</p>

*Figura. Historial de commits de landing-page.*

Enlace a commits:

https://github.com/vitaHealth-UPC/landing-page/commits/develop/

<p align="center">
  <img src="assets/repository-evidence/backend-commits.png" alt="Historial de commits de web-services" width="960">
</p>

*Figura. Historial de commits de web-services.*

Enlace a commits:

https://github.com/vitaHealth-UPC/web-services/commits/develop/

<p align="center">
  <img src="assets/repository-evidence/android-commits.png" alt="Historial de commits de mobile-android" width="960">
</p>

*Figura. Historial de commits de mobile-android.*

Enlace a commits:

https://github.com/vitaHealth-UPC/mobile-android/commits/develop/

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

El backend utiliza JUnit y pruebas de integración con Spring Boot y MockMvc. Android incorpora pruebas unitarias y pruebas instrumentadas de Compose; la ejecución visual en el emulador registra 21 pruebas, sin fallos ni errores.

| Prueba | Historias | Comportamiento |
| --- | --- | --- |
| AccountTest y PinCredentialTest | US-01, US-10, US-11 | Cuenta, credenciales y PIN |
| CareLinkTest | US-02, US-13 | Solicitud y consentimiento del vínculo |
| TreatmentTest y TreatmentAuthorizationTest | US-14 a US-19 | Pauta, activación, pausa y autorización |
| GenerateIntakesCommandHandlerTest | TS-08, US-20 | Generación de tomas programadas |
| IntakeAgendaIntegrationTest | US-24 | Orden, rango temporal y aislamiento por adulto mayor |
| IntakeConfirmationIntegrationTest | US-06 | Confirmación de tomas y resultados de la API |
| InventoryControllerTest e IntakeInventoryIntegrationTest | US-40 a US-43 | Stock y reposición |
| ExistingScreensVisualAuditTest | Vistas Android | Estados, idioma, navegación y capturas de componentes |

Enlace a pruebas del backend:

https://github.com/vitaHealth-UPC/web-services/tree/develop/src/test

Enlace a pruebas Android:

https://github.com/vitaHealth-UPC/mobile-android/tree/develop/app/src

Enlace a pruebas instrumentadas:

https://github.com/vitaHealth-UPC/mobile-android/blob/develop/app/src/androidTest/kotlin/com/vitahealth/tata/ExistingScreensVisualAuditTest.kt

**Prueba de tratamiento**

```java
@Test
void incompleteTreatmentCannotActivate() {
    var treatment = Treatment.create("adult-1", "Control de presión",
        Instant.parse("2026-10-05T12:00:00Z"));
    assertEquals(TreatmentStatus.DRAFT, treatment.status());
    assertThrows(IllegalStateException.class, treatment::activate);
}
```

Enlace a TreatmentTest:

https://github.com/vitaHealth-UPC/web-services/blob/develop/src/test/java/com/tata/treatmentmanagement/domain/model/aggregates/TreatmentTest.java

| Repositorio | Commit | Avance en pruebas | Fecha |
| --- | --- | --- | --- |
| web-services | 7618f5e | Sesiones, consentimiento y autorización | 07/10/2026 |
| mobile-android | 686eebb | Inicio de sesión e idioma en pruebas instrumentadas | 07/10/2026 |

<p align="center">
  <img src="assets/repository-evidence/backend-ci.png" alt="Backend CI con ejecución exitosa" width="960">
</p>

*Figura. Backend CI con ejecución exitosa.*

Enlace a ejecución:

https://github.com/vitaHealth-UPC/web-services/actions/runs/37647569632

<p align="center">
  <img src="assets/repository-evidence/android-ci.png" alt="Android CI con ejecución exitosa" width="960">
</p>

*Figura. Android CI con ejecución exitosa.*

Enlace a ejecución:

https://github.com/vitaHealth-UPC/mobile-android/actions/runs/37727256292

#### 4.2.1.6. Execution Evidence for Sprint Review

La landing presenta la propuesta, funcionalidades, planes y contacto. Android reúne las vistas de acceso, tratamiento y seguimiento; las siguientes capturas muestran su ejecución en el emulador con datos de prueba.

Enlace a landing:

https://vitahealth-upc.github.io/landing-page/

<p align="center">
  <img src="assets/execution-evidence/landing-hero.png" alt="Encabezado y propuesta de valor" width="960">
</p>

*Figura. Encabezado y propuesta de valor.*

<p align="center">
  <img src="assets/execution-evidence/landing-value-features.png" alt="Funcionalidades de Tata" width="960">
</p>

*Figura. Funcionalidades de Tata.*

<p align="center">
  <img src="assets/execution-evidence/landing-app-how.png" alt="Presentación de la aplicación y pasos de uso" width="960">
</p>

*Figura. Presentación de la aplicación y pasos de uso.*

<p align="center">
  <img src="assets/execution-evidence/landing-testimonial-about.png" alt="Testimonio e historia del producto" width="960">
</p>

*Figura. Testimonio e historia del producto.*

<p align="center">
  <img src="assets/execution-evidence/landing-plans-faq.png" alt="Planes y soporte" width="960">
</p>

*Figura. Planes y soporte.*

<p align="center">
  <img src="assets/execution-evidence/landing-cta-footer.png" alt="Contacto y pie de página" width="960">
</p>

*Figura. Contacto y pie de página.*

<p align="center">
  <img src="assets/execution-evidence/landing-mobile.png" alt="Landing en formato móvil" width="480">
</p>

*Figura. Landing en formato móvil.*

<p align="center">
  <img src="assets/execution-evidence/android-access.png" alt="Acceso, registro y vinculación en Android" width="960">
</p>

*Figura. Acceso, registro y vinculación en Android.*

<p align="center">
  <img src="assets/execution-evidence/android-treatment.png" alt="Medicamento, tratamiento e inventario en Android" width="960">
</p>

*Figura. Medicamento, tratamiento e inventario en Android.*

<p align="center">
  <img src="assets/execution-evidence/android-followup.png" alt="Resumen familiar, adherencia y notificaciones en Android" width="960">
</p>

*Figura. Resumen familiar, adherencia y notificaciones en Android.*

**Video de ejecución**

<p align="center">
  <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQCB84CBuGz_T5NngWc1a80SAdKHBcArMUcdP7DEkmu17-M?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=N23NX3">
    <img src="assets/execution-evidence/video-ejecucion.png" alt="Video de ejecución del Sprint 1" width="720">
  </a>
</p>

*Figura. Video de ejecución del Sprint 1: recorrido por el Landing Page desplegado y las vistas de la aplicación Android conectadas al backend en Render.*

Enlace a video: [Video de ejecución del Sprint 1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQCB84CBuGz_T5NngWc1a80SAdKHBcArMUcdP7DEkmu17-M?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=N23NX3) (duración: 5:25).

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

En este Sprint documentamos el backend con OpenAPI y lo publicamos junto con los Web Services en Swagger UI. En total son 64 operaciones: 62 de los Bounded Contexts Identity & Subscription, Care Link, Treatment Management, Intake Execution, Family Monitoring, Adherence Analytics, Inventory & Replenishment y Accessibility & Preferences, y 2 de estado del servicio. Omission & Escalation no tiene endpoints REST, así que no aparece. Algunos endpoints pertenecen a historias que el Product Backlog asigna a sprints posteriores, pero ya estaban implementados al cerrar el Sprint 1 y por eso se documentaron aquí. Todas las llamadas llevan el encabezado `Authorization: Bearer <token>`, menos las que la tabla marca como públicas; sin el token responden `401 AUTHENTICATION_REQUIRED`. Los ejemplos de respuesta de la tabla son respuestas reales del backend desplegado, que obtuvimos con la cuenta de demostración. Tres ejemplos los armamos con la misma estructura de la respuesta real, porque no se pueden ejecutar con esa cuenta: la verificación del correo (necesita el código que todavía no se envía), la confirmación por voz (necesita el proveedor de voz) y el cambio de plan. Los endpoints de adherencia devuelven listas vacías o `204` porque la cuenta demo aún no tiene tomas pasadas.

Repositorio de Web Services: https://github.com/vitaHealth-UPC/web-services

Documentación desplegada: https://web-services-yzxl.onrender.com/swagger-ui/index.html

**Treatment Management**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/older-adults/{olderAdultId}/treatments` | Crear un tratamiento (US-14) | POST | `POST /api/v1/older-adults/{olderAdultId}/treatments` | Path: `olderAdultId`.<br>Body: `caregiverId`, `name`. | `201` `{"id":"3f6c1d0e-8a52-4f0b-9c55-2f1f4d9a7b10","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Control de presión","status":"DRAFT","medicationId":null,"dose":null,"frequency":null,"scheduledTimes":null,"instructions":null,"reminderLeadMinutes":null}` | Crea el tratamiento en estado `DRAFT`, sin pauta. `400` si falta un dato; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Treatments |
| `/api/v1/older-adults/{olderAdultId}/treatments` | Listar los tratamientos de un adulto mayor (US-19) | GET | `GET /api/v1/older-adults/{olderAdultId}/treatments?caregiverId={caregiverId}` | Path: `olderAdultId`.<br>Query: `caregiverId`. | `200` `[{"id":"3f6c1d0e-8a52-4f0b-9c55-2f1f4d9a7b10","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Control de presión","status":"DRAFT","medicationId":null,"dose":null,"frequency":null,"scheduledTimes":null,"instructions":null,"reminderLeadMinutes":null}]` | Devuelve la lista, del más antiguo al más reciente; vacía si no hay tratamientos. 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Treatments |
| `/api/v1/treatments/{treatmentId}/regimen` | Configurar dosis, frecuencia, horarios, instrucciones y recordatorio (US-15, US-16, US-17) | PUT | `PUT /api/v1/treatments/{treatmentId}/regimen` | Path: `treatmentId`.<br>Body: `caregiverId`, `medicationId`, `dose`, `frequency`, `scheduledTimes` (al menos un horario), `instructions`, `reminderLeadMinutes` (0 a 1440). | `200` `{"id":"3f6c1d0e-8a52-4f0b-9c55-2f1f4d9a7b10","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Control de presión","status":"DRAFT","medicationId":"7a1b2c3d-1111-4222-8333-444455556666","dose":"1 comprimido","frequency":"DAILY","scheduledTimes":["08:00:00","20:00:00"],"instructions":"Con un vaso de agua","reminderLeadMinutes":10}` | Devuelve el tratamiento con su pauta. `400` si la pauta es inválida; `404` si no existe el tratamiento o el medicamento; `409` si el medicamento está inactivo; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Treatments |
| `/api/v1/treatments/{treatmentId}/activation` | Activar un tratamiento (US-18) | POST | `POST /api/v1/treatments/{treatmentId}/activation?caregiverId={caregiverId}` | Path: `treatmentId`.<br>Query: `caregiverId`. | `200` `{"id":"3f6c1d0e-8a52-4f0b-9c55-2f1f4d9a7b10","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Control de presión","status":"ACTIVE","medicationId":"7a1b2c3d-1111-4222-8333-444455556666","dose":"1 comprimido","frequency":"DAILY","scheduledTimes":["08:00:00","20:00:00"],"instructions":"Con un vaso de agua","reminderLeadMinutes":10}` | El tratamiento pasa a `ACTIVE`. `409` si la pauta está incompleta o el medicamento está inactivo; `404` si no existe; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Treatments |
| `/api/v1/treatments/{treatmentId}/pause` | Pausar un tratamiento (US-18) | POST | `POST /api/v1/treatments/{treatmentId}/pause?caregiverId={caregiverId}` | Path: `treatmentId`.<br>Query: `caregiverId`. | `200` `{"id":"3f6c1d0e-8a52-4f0b-9c55-2f1f4d9a7b10","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Control de presión","status":"PAUSED","medicationId":"7a1b2c3d-1111-4222-8333-444455556666","dose":"1 comprimido","frequency":"DAILY","scheduledTimes":["08:00:00","20:00:00"],"instructions":"Con un vaso de agua","reminderLeadMinutes":10}` | El tratamiento pasa a `PAUSED` y conserva la pauta y el historial. `409` si no estaba activo; `404` si no existe; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Treatments |
| `/api/v1/treatments/{treatmentId}/resume` | Reanudar un tratamiento pausado | POST | `POST /api/v1/treatments/{treatmentId}/resume?caregiverId={caregiverId}` | Path: `treatmentId`.<br>Query: `caregiverId`. | `200` `{"id":"3f6c1d0e-8a52-4f0b-9c55-2f1f4d9a7b10","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Control de presión","status":"ACTIVE","medicationId":"7a1b2c3d-1111-4222-8333-444455556666","dose":"1 comprimido","frequency":"DAILY","scheduledTimes":["08:00:00","20:00:00"],"instructions":"Con un vaso de agua","reminderLeadMinutes":10}` | El tratamiento vuelve a `ACTIVE`. `409` si no estaba pausado o su medicamento está inactivo; `404` si no existe; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Treatments |
| `/api/v1/treatments/{treatmentId}` | Consultar el detalle de un tratamiento (US-19) | GET | `GET /api/v1/treatments/{treatmentId}?caregiverId={caregiverId}` | Path: `treatmentId`.<br>Query: `caregiverId`. | `200` `{"id":"3f6c1d0e-8a52-4f0b-9c55-2f1f4d9a7b10","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Control de presión","status":"ACTIVE","medicationId":"7a1b2c3d-1111-4222-8333-444455556666","dose":"1 comprimido","frequency":"DAILY","scheduledTimes":["08:00:00","20:00:00"],"instructions":"Con un vaso de agua","reminderLeadMinutes":10}` | Devuelve el tratamiento con su pauta; los campos de la pauta son `null` mientras esté incompleto. `404` si no existe; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Treatments |
| `/api/v1/older-adults/{olderAdultId}/medications` | Registrar un medicamento (US-03) | POST | `POST /api/v1/older-adults/{olderAdultId}/medications` | Path: `olderAdultId`.<br>Body: `caregiverId`, `name`, `presentation`. | `201` `{"id":"7a1b2c3d-1111-4222-8333-444455556666","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Losartán","presentation":"50 mg, tableta","active":true}` | Crea el medicamento activo del adulto mayor. `400` si falta un dato obligatorio; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Medications |
| `/api/v1/older-adults/{olderAdultId}/medications` | Listar los medicamentos de un adulto mayor (US-03) | GET | `GET /api/v1/older-adults/{olderAdultId}/medications?caregiverId={caregiverId}` | Path: `olderAdultId`.<br>Query: `caregiverId`. | `200` `[{"id":"7a1b2c3d-1111-4222-8333-444455556666","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Losartán","presentation":"50 mg, tableta","active":true}]` | Devuelve los medicamentos ordenados por nombre, incluidos los inactivos; vacía si no hay ninguno. 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Medications |
| `/api/v1/medications/{medicationId}` | Editar un medicamento (US-04) | PUT | `PUT /api/v1/medications/{medicationId}` | Path: `medicationId`.<br>Body: `caregiverId`, `name`, `presentation`. | `200` `{"id":"7a1b2c3d-1111-4222-8333-444455556666","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Losartán","presentation":"100 mg, tableta","active":true}` | Cambia el nombre y la presentación; los tratamientos que lo usan republican su agenda. `400` si falta un dato; `404` si no existe; `409` si está inactivo; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Medications |
| `/api/v1/medications/{medicationId}/deactivation` | Desactivar un medicamento (US-04) | POST | `POST /api/v1/medications/{medicationId}/deactivation?caregiverId={caregiverId}` | Path: `medicationId`.<br>Query: `caregiverId`. | `200` `{"id":"7a1b2c3d-1111-4222-8333-444455556666","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Losartán","presentation":"50 mg, tableta","active":false}` | El medicamento queda inactivo y conserva su historial; un tratamiento activo que lo use se pausa. `404` si no existe; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Medications |
| `/api/v1/medications/{medicationId}` | Consultar el detalle de un medicamento | GET | `GET /api/v1/medications/{medicationId}?caregiverId={caregiverId}` | Path: `medicationId`.<br>Query: `caregiverId`. | `200` `{"id":"7a1b2c3d-1111-4222-8333-444455556666","olderAdultId":"00000000-0000-0000-0000-000000000001","name":"Losartán","presentation":"50 mg, tableta","active":true}` | Devuelve el medicamento. `404` si no existe; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Medications |

**Accessibility & Preferences**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/users/{userId}/preferences` | Consultar las preferencias de un usuario (US-35, US-36) | GET | `GET /api/v1/users/{userId}/preferences` | Path: `userId`. | `200` `{"userId":"00000000-0000-0000-0000-000000000001","textSize":"LARGE","highContrast":false,"reducedMotion":false,"readingAssistance":false,"voiceConfirmationEnabled":true,"quietHours":{"start":"22:00:00","end":"07:00:00"},"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false}]}` | Devuelve las preferencias de accesibilidad y de notificación. Un usuario que nunca guardó nada recibe los valores por defecto, que se guardan en esa primera lectura. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Accessibility |
| `/api/v1/users/{userId}/preferences/text-size` | Cambiar el tamaño de texto (US-35) | PUT | `PUT /api/v1/users/{userId}/preferences/text-size` | Path: `userId`.<br>Body: `textSize` (`SMALL`, `MEDIUM`, `LARGE` o `EXTRA_LARGE`). | `200` `{"userId":"00000000-0000-0000-0000-000000000001","textSize":"LARGE","highContrast":false,"reducedMotion":false,"readingAssistance":false,"voiceConfirmationEnabled":true,"quietHours":{"start":"22:00:00","end":"07:00:00"},"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false}]}` | Devuelve las preferencias actualizadas. Cada cambio se conserva para las próximas sesiones. `400` si el tamaño no es válido. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Accessibility |
| `/api/v1/users/{userId}/preferences/contrast` | Activar o desactivar el contraste reforzado (US-36) | PUT | `PUT /api/v1/users/{userId}/preferences/contrast` | Path: `userId`.<br>Body: `enabled` (booleano). | `200` `{"userId":"00000000-0000-0000-0000-000000000001","textSize":"LARGE","highContrast":true,"reducedMotion":false,"readingAssistance":false,"voiceConfirmationEnabled":true,"quietHours":{"start":"22:00:00","end":"07:00:00"},"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false}]}` | Devuelve las preferencias actualizadas. Cada cambio se conserva para las próximas sesiones. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Accessibility |
| `/api/v1/users/{userId}/preferences/reduced-motion` | Activar o desactivar la reducción de movimiento (US-37) | PUT | `PUT /api/v1/users/{userId}/preferences/reduced-motion` | Path: `userId`.<br>Body: `enabled` (booleano). | `200` `{"userId":"00000000-0000-0000-0000-000000000001","textSize":"LARGE","highContrast":false,"reducedMotion":true,"readingAssistance":false,"voiceConfirmationEnabled":true,"quietHours":{"start":"22:00:00","end":"07:00:00"},"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false}]}` | Devuelve las preferencias actualizadas. Cada cambio se conserva para las próximas sesiones. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Accessibility |
| `/api/v1/users/{userId}/preferences/reading-assistance` | Activar o desactivar la ayuda de lectura (US-38) | PUT | `PUT /api/v1/users/{userId}/preferences/reading-assistance` | Path: `userId`.<br>Body: `enabled` (booleano). | `200` `{"userId":"00000000-0000-0000-0000-000000000001","textSize":"LARGE","highContrast":false,"reducedMotion":false,"readingAssistance":true,"voiceConfirmationEnabled":true,"quietHours":{"start":"22:00:00","end":"07:00:00"},"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false}]}` | Devuelve las preferencias actualizadas. Cada cambio se conserva para las próximas sesiones. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Accessibility |
| `/api/v1/users/{userId}/preferences/voice-confirmation` | Activar o desactivar la confirmación por voz (US-06) | PUT | `PUT /api/v1/users/{userId}/preferences/voice-confirmation` | Path: `userId`.<br>Body: `enabled` (booleano). | `200` `{"userId":"00000000-0000-0000-0000-000000000001","textSize":"LARGE","highContrast":false,"reducedMotion":false,"readingAssistance":false,"voiceConfirmationEnabled":false,"quietHours":{"start":"22:00:00","end":"07:00:00"},"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false}]}` | Devuelve las preferencias actualizadas. Solo guarda la preferencia; el reconocimiento de voz pertenece a Intake Execution. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Accessibility |
| `/api/v1/users/{userId}/notification-preferences` | Configurar el horario de silencio y los canales de notificación (US-39) | PUT | `PUT /api/v1/users/{userId}/notification-preferences` | Path: `userId`.<br>Body: `quietHours` (`start` y `end`, o `null` para quitarlo), `channels` (lista de `type` y `enabled`; `PUSH`, `SMS` o `EMAIL`, sin repetir). | `200` `{"userId":"00000000-0000-0000-0000-000000000001","textSize":"LARGE","highContrast":false,"reducedMotion":false,"readingAssistance":false,"voiceConfirmationEnabled":true,"quietHours":{"start":"22:00:00","end":"07:00:00"},"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false}]}` | Reemplaza ambos ajustes a la vez y devuelve las preferencias. El horario puede cruzar la medianoche. `400` si inicio y fin son iguales o se repite un canal. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Notification Preferences |

**Identity & Subscription**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/email-verification-requests` | Solicitar el código de verificación del correo | POST | `POST /api/v1/email-verification-requests` | Body: `email`. | `202` `{"id":"171efb94-a7d9-48b6-b968-73f09cdc7e31","name":"Ana Torres","email":"ana.torres.docs@tata.app","status":"PENDING_VERIFICATION","accessToken":null,"expiresAt":null}` | Solicita el envío del código de verificación; responde `202`. `400` si el correo falta o no es válido. No requiere token. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · email-verification-requests-controller |
| `/api/v1/accounts` | Crear una cuenta | POST | `POST /api/v1/accounts` | Body: `name`, `email`, `password`. | `201` `{"id":"171efb94-a7d9-48b6-b968-73f09cdc7e31","name":"Ana Torres","email":"ana.torres.docs@tata.app","status":"PENDING_VERIFICATION","accessToken":null,"expiresAt":null}` | Crea la cuenta y devuelve sus datos y el token de acceso. `400` si faltan datos. No requiere token. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · accounts-controller |
| `/api/v1/accounts/verification` | Verificar el correo con el código recibido | POST | `POST /api/v1/accounts/verification` | Body: `email`, `code`. | `200` `{"id":"171efb94-a7d9-48b6-b968-73f09cdc7e31","name":"Ana Torres","email":"ana.torres.docs@tata.app","status":"ACTIVE","accessToken":"0a1b2c3d-...","expiresAt":"2026-10-10T11:20:00Z"}` | Valida el código y devuelve los datos de la cuenta con el token de acceso. `401` si el código es inválido. No requiere token. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · accounts-controller |
| `/api/v1/sessions` | Iniciar sesión de un cuidador o familiar | POST | `POST /api/v1/sessions` | Body: `email`, `password`. | `200` `{"accountId":"d3a10000-0000-4000-8000-000000000001","accessToken":"b646cff2-...","expiresAt":"2026-10-10T11:14:56.502817859Z"}` | Devuelve el `accessToken` y su vencimiento. `400` si faltan datos. No requiere token. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · sessions-controller |
| `/api/v1/sessions/current` | Consultar la sesión actual | GET | `GET /api/v1/sessions/current` | Ninguno. | `200` `{"subjectId":"d3a10000-0000-4000-8000-000000000001","role":"CAREGIVER","expiresAt":"2026-10-10T11:14:56.502818Z","careLinkId":null,"name":"d3a10000-0000-4000-8000-000000000001"}` | Devuelve el sujeto de la sesión, su rol (`CAREGIVER` u otro), el vínculo de cuidado y el vencimiento. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · session-lifecycle-controller |
| `/api/v1/sessions` | Cerrar la sesión | DELETE | `DELETE /api/v1/sessions` | Header: `Authorization`. | `204` Sin cuerpo | Invalida el token enviado en `Authorization`; responde `204` sin cuerpo. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · session-lifecycle-controller |
| `/api/v1/pin-credentials` | Registrar el PIN de un adulto mayor | POST | `POST /api/v1/pin-credentials` | Body: `olderAdultId`, `pin`. | `201` Sin cuerpo | Guarda el PIN con el que el adulto mayor iniciará sesión; responde `201` sin cuerpo. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · pin-credentials-controller |
| `/api/v1/pin-sessions` | Iniciar sesión de un adulto mayor con PIN | POST | `POST /api/v1/pin-sessions` | Body: `olderAdultId`, `pin`. | `200` `{"olderAdultId":"d3a10000-0000-4000-8000-000000000002","accessToken":"fb448982-...","expiresAt":"2026-10-10T11:15:00.089889817Z"}` | Devuelve el `accessToken` de la sesión del adulto mayor y su vencimiento. `400` si faltan datos. No requiere token. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · pin-sessions-controller |
| `/api/v1/plans` | Listar los planes disponibles | GET | `GET /api/v1/plans` | Ninguno. | `200` `[{"code":"ESSENTIAL","name":"Esencial","monthlyPrice":9.90,"currency":"PEN","capabilities":["AGENDA","REMINDERS","INTAKE_CONFIRMATION"]},{"code":"FAMILY","name":"Familiar","monthlyPrice":19.90,"currency":"PEN","capabilities":["ADHERENCE_INSIGHTS","AGENDA","FAMILY_MONITORING","INTAKE_CONFIRMATION","REMINDERS","FAMILY_ALERTS"]}]` | Devuelve los planes con su precio mensual, moneda y capacidades. No requiere token. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Plans and subscriptions |
| `/api/v1/accounts/{accountId}/subscription` | Consultar la suscripción de una cuenta (US-44) | GET | `GET /api/v1/accounts/{accountId}/subscription` | Path: `accountId`. | `200` `{"accountId":"d3a10000-0000-4000-8000-000000000001","plan":{"code":"ESSENTIAL","name":"Esencial","monthlyPrice":9.90,"currency":"PEN","capabilities":["AGENDA","REMINDERS","INTAKE_CONFIRMATION"]},"status":"ACTIVE","renewsAt":null}` | Devuelve el plan vigente, el estado de la suscripción, la fecha de renovación y las capacidades habilitadas. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Plans and subscriptions |
| `/api/v1/accounts/{accountId}/subscription` | Activar o cambiar el plan de una cuenta (US-45) | PUT | `PUT /api/v1/accounts/{accountId}/subscription` | Path: `accountId`.<br>Body: `planCode`. | `200` `{"accountId":"d3a10000-0000-4000-8000-000000000001","plan":{"code":"FAMILY","name":"Familiar","monthlyPrice":19.90,"currency":"PEN","capabilities":["ADHERENCE_INSIGHTS","AGENDA","FAMILY_MONITORING","INTAKE_CONFIRMATION","REMINDERS","FAMILY_ALERTS"]},"status":"ACTIVE","renewsAt":"2026-11-09T12:00:00Z"}` | Aplica el plan indicado por `planCode` y devuelve la suscripción resultante. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Plans and subscriptions |

**Care Link**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/older-adults` | Registrar un adulto mayor | POST | `POST /api/v1/older-adults` | Body: `caregiverId`, `fullName`, `birthDate`, `emergencyContactName`, `emergencyContactRelationship`, `emergencyContactPhone`. | `201` `{"id":"b4dcad92-3ce9-41b4-a184-980fb819ea4e","registeredByCaregiverId":"d3a10000-0000-4000-8000-000000000001","fullName":"Carlos Mendoza","birthDate":"1950-03-02","emergencyContactName":"Lucía Mendoza","emergencyContactRelationship":"Hija","emergencyContactPhone":"+51 999 111 222","createdAt":"2026-10-09T23:15:42.388079448Z"}` | Crea el adulto mayor con su contacto de emergencia y devuelve sus datos; responde `201`. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · older-adults-controller |
| `/api/v1/older-adults/{olderAdultId}` | Consultar los datos de un adulto mayor | GET | `GET /api/v1/older-adults/{olderAdultId}` | Path: `olderAdultId`. | `200` `{"id":"d3a10000-0000-4000-8000-000000000002","registeredByCaregiverId":"d3a10000-0000-4000-8000-000000000001","fullName":"Rosa Vargas","birthDate":"1948-05-12","emergencyContactName":"Diego Vargas","emergencyContactRelationship":"Son","emergencyContactPhone":"999888777","createdAt":"2026-10-09T11:23:14.137645Z"}` | Devuelve los datos del adulto mayor y de su contacto de emergencia. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · older-adults-controller |
| `/api/v1/care-links/linking-codes` | Generar un código de vinculación | POST | `POST /api/v1/care-links/linking-codes` | Body: `caregiverId`, `olderAdultId`. | `201` `{"id":"73e804c9-7a0a-47a0-8f3f-c440c790c2e7","caregiverId":"d3a10000-0000-4000-8000-000000000001","olderAdultId":"b4dcad92-3ce9-41b4-a184-980fb819ea4e","status":"PENDING","linkingCode":"TATA-9620","codeExpiresAt":"2026-10-09T23:30:43.475096019Z","codeUsedAt":null,"consentGranted":false,"consentRecordedAt":null,"confirmedAt":null,"accessToken":null,"expiresAt":null}` | Crea un vínculo en estado `PENDING` con un código y su vencimiento; responde `201`. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links-controller |
| `/api/v1/care-links/acceptances` | Aceptar un código de vinculación | POST | `POST /api/v1/care-links/acceptances` | Body: `caregiverId`, `code`. | `200` `{"id":"73e804c9-7a0a-47a0-8f3f-c440c790c2e7","caregiverId":"d3a10000-0000-4000-8000-000000000001","olderAdultId":"b4dcad92-3ce9-41b4-a184-980fb819ea4e","status":"AWAITING_CONSENT","linkingCode":"TATA-9620","codeExpiresAt":"2026-10-09T23:30:43.475096Z","codeUsedAt":"2026-10-09T23:15:44.113778030Z","consentGranted":false,"consentRecordedAt":null,"confirmedAt":null,"accessToken":"1f760672-...","expiresAt":"2026-10-09T23:30:44.114526343Z"}` | Usa el código para asociar al cuidador con el vínculo y devuelve el vínculo actualizado. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links-controller |
| `/api/v1/care-links/{careLinkId}/consent` | Registrar el consentimiento del adulto mayor | POST | `POST /api/v1/care-links/{careLinkId}/consent` | Path: `careLinkId`.<br>Body: `accepted`. | `200` `{"id":"73e804c9-7a0a-47a0-8f3f-c440c790c2e7","caregiverId":"d3a10000-0000-4000-8000-000000000001","olderAdultId":"b4dcad92-3ce9-41b4-a184-980fb819ea4e","status":"CONFIRMED","linkingCode":"TATA-9620","codeExpiresAt":"2026-10-09T23:30:43.475096Z","codeUsedAt":"2026-10-09T23:15:44.113778Z","consentGranted":true,"consentRecordedAt":"2026-10-09T23:15:45.096617372Z","confirmedAt":"2026-10-09T23:15:45.096651403Z","accessToken":"caf137bd-...","expiresAt":"2026-10-10T11:15:45.454296317Z"}` | Guarda si el adulto mayor aceptó (`accepted`) y devuelve el vínculo con la fecha del consentimiento. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links-controller |
| `/api/v1/care-links` | Listar los vínculos confirmados de un cuidador | GET | `GET /api/v1/care-links?caregiverId={caregiverId}` | Query: `caregiverId`. | `200` `[{"id":"d3a10000-0000-4000-8000-000000000003","olderAdultId":"d3a10000-0000-4000-8000-000000000002","olderAdultName":"Rosa Vargas","confirmedAt":"2026-10-09T11:23:14.137645Z"}]` | Devuelve los vínculos activos con consentimiento, del más reciente al más antiguo; vacía si no hay ninguno. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links-controller |
| `/api/v1/care-links/{careLinkId}` | Consultar un vínculo de cuidado | GET | `GET /api/v1/care-links/{careLinkId}` | Path: `careLinkId`. | `200` `{"id":"73e804c9-7a0a-47a0-8f3f-c440c790c2e7","caregiverId":"d3a10000-0000-4000-8000-000000000001","olderAdultId":"b4dcad92-3ce9-41b4-a184-980fb819ea4e","status":"CONFIRMED","linkingCode":"TATA-9620","codeExpiresAt":"2026-10-09T23:30:43.475096Z","codeUsedAt":"2026-10-09T23:15:44.113778Z","consentGranted":true,"consentRecordedAt":"2026-10-09T23:15:45.096617Z","confirmedAt":"2026-10-09T23:15:45.096651Z","accessToken":null,"expiresAt":null}` | Devuelve el vínculo con su estado, código y consentimiento. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links-controller |
| `/api/v1/care-links/authorization` | Verificar si un cuidador está autorizado sobre un adulto mayor | GET | `GET /api/v1/care-links/authorization?caregiverId={caregiverId}&olderAdultId={olderAdultId}` | Query: `caregiverId`, `olderAdultId`. | `200` `true` | Devuelve `true` si existe un vínculo activo entre ambos y `false` en caso contrario. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links-controller |

**Intake Execution**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/older-adults/{olderAdultId}/intakes/next` | Consultar la próxima toma | GET | `GET /api/v1/older-adults/{olderAdultId}/intakes/next` | Path: `olderAdultId`. | `200` `{"id":"ed24bf3d-af04-4866-9d1a-49450670cb91","treatmentId":"a8809b8e-fafe-4d25-83d7-cc9529dc988e","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","olderAdultId":"d3a10000-0000-4000-8000-000000000002","medicationName":"Losartán","dose":"1 comprimido","instructions":"Con un vaso de agua","scheduledAt":"2026-10-10T08:00:00Z","status":"PENDING","confirmedAt":null,"confirmationChannel":null,"alreadyConfirmed":false}` | Devuelve la próxima toma programada del adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · intakes-controller |
| `/api/v1/older-adults/{olderAdultId}/intakes/agenda` | Consultar la agenda de tomas de un período | GET | `GET /api/v1/older-adults/{olderAdultId}/intakes/agenda?from={from}&to={to}` | Path: `olderAdultId`.<br>Query: `from`, `to`. | `200` `[{"id":"ed24bf3d-af04-4866-9d1a-49450670cb91","treatmentId":"a8809b8e-fafe-4d25-83d7-cc9529dc988e","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","olderAdultId":"d3a10000-0000-4000-8000-000000000002","medicationName":"Losartán","dose":"1 comprimido","instructions":"Con un vaso de agua","scheduledAt":"2026-10-10T08:00:00Z","status":"PENDING","confirmedAt":null,"confirmationChannel":null,"alreadyConfirmed":false},{"id":"59ac9071-9827-4f35-9796-bcd17fcf38ec","treatmentId":"a8809b8e-fafe-4d25-83d7-cc9529dc988e","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","olderAdultId":"d3a10000-0000-4000-8000-000000000002","medicationName":"Losartán","dose":"1 comprimido","instructions":"Con un vaso de agua","scheduledAt":"2026-10-10T20:00:00Z","status":"PENDING","confirmedAt":null,"confirmationChannel":null,"alreadyConfirmed":false},{"id":"09a16e35-2de1-4df0-92b9-7dabeaf96dfe","treatmentId":"a8809b8e-fafe-4d25-83d7-cc9529dc988e","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","olderAdultId":"d3a10000-0000-4000-8000-000000000002","medicationName":"Losartán","dose":"1 comprimido","instructions":"Con un vaso de agua","scheduledAt":"2026-10-11T08:00:00Z","status":"PENDING","confirmedAt":null,"confirmationChannel":null,"alreadyConfirmed":false},{"id":"76ed82b9-29d5-434e-bb8b-7cc9f053ae65","treatmentId":"a8809b8e-fafe-4d25-83d7-cc9529dc988e","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","olderAdultId":"d3a10000-0000-4000-8000-000000000002","medicationName":"Losartán","dose":"1 comprimido","instructions":"Con un vaso de agua","scheduledAt":"2026-10-11T20:00:00Z","status":"PENDING","confirmedAt":null,"confirmationChannel":null,"alreadyConfirmed":false}]` | Devuelve las tomas programadas entre `from` y `to`. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · intakes-controller |
| `/api/v1/intakes/{intakeId}` | Consultar una toma | GET | `GET /api/v1/intakes/{intakeId}` | Path: `intakeId`. | `200` `{"id":"ed24bf3d-af04-4866-9d1a-49450670cb91","treatmentId":"a8809b8e-fafe-4d25-83d7-cc9529dc988e","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","olderAdultId":"d3a10000-0000-4000-8000-000000000002","medicationName":"Losartán","dose":"1 comprimido","instructions":"Con un vaso de agua","scheduledAt":"2026-10-10T08:00:00Z","status":"PENDING","confirmedAt":null,"confirmationChannel":null,"alreadyConfirmed":false}` | Devuelve el medicamento, la dosis, las instrucciones, el horario y el estado de la toma. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · intakes-controller |
| `/api/v1/intakes/{intakeId}/confirmation` | Confirmar una toma (US-05) | POST | `POST /api/v1/intakes/{intakeId}/confirmation` | Path: `intakeId`.<br>Body: `channel`. | `200` `{"id":"ed24bf3d-af04-4866-9d1a-49450670cb91","treatmentId":"a8809b8e-fafe-4d25-83d7-cc9529dc988e","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","olderAdultId":"d3a10000-0000-4000-8000-000000000002","medicationName":"Losartán","dose":"1 comprimido","instructions":"Con un vaso de agua","scheduledAt":"2026-10-10T08:00:00Z","status":"CONFIRMED","confirmedAt":"2026-10-09T23:15:06.388841Z","confirmationChannel":"TOUCH","alreadyConfirmed":false}` | Registra la confirmación por el canal indicado (`TOUCH`) y devuelve la toma actualizada. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · intakes-controller |
| `/api/v1/intakes/{intakeId}/voice-confirmation` | Confirmar una toma por voz (US-06) | POST | `POST /api/v1/intakes/{intakeId}/voice-confirmation?language={language}` | Path: `intakeId`.<br>Query: `language` (opcional).<br>Body: `audio`. | `200` `{"status":"CONFIRMED","transcript":"ya tomé mi pastilla","confidence":0.93,"intake":{"id":"ed24bf3d-af04-4866-9d1a-49450670cb91","treatmentId":"a8809b8e-fafe-4d25-83d7-cc9529dc988e","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","olderAdultId":"d3a10000-0000-4000-8000-000000000002","medicationName":"Losartán","dose":"1 comprimido","instructions":"Con un vaso de agua","scheduledAt":"2026-10-10T08:00:00Z","status":"CONFIRMED","confirmedAt":"2026-10-09T23:15:06.388841Z","confirmationChannel":"TOUCH","alreadyConfirmed":false}}` | Procesa el audio con el servicio de reconocimiento de voz; solo una confirmación reconocida y validada cambia el estado de la toma. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · intakes-controller |

**Family Monitoring**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/older-adults/{olderAdultId}/status` | Consultar el estado reciente de un adulto mayor (US-25) | GET | `GET /api/v1/older-adults/{olderAdultId}/status?caregiverId={caregiverId}` | Path: `olderAdultId`.<br>Query: `caregiverId`. | `200` `{"nextIntakeAt":"2026-10-05T21:00:00Z","lastIntakeStatus":"CONFIRMED","hasOpenAlert":true,"openAlerts":[{"id":1,"intakeId":"101","medicationName":"Losartan 50 mg","scheduledAt":"2026-10-05T13:00:00Z","reason":"Intake not confirmed within the grace period","status":"OPEN","openedAt":"2026-10-05T13:30:00Z","closedAt":null}],"weeklyAdherence":{"confirmedIntakes":1,"totalIntakes":1},"lowStock":[{"medicationId":"7a1b2c3d-1111-4222-8333-444455556666","medicationName":"Losartán","remainingStock":4,"replenishmentThreshold":5,"detectedAt":"2026-10-06T12:00:00Z"}],"adherenceInsights":[{"medicationId":"7a1b2c3d-1111-4222-8333-444455556666","medicationName":"Losartán","omissionDays":3,"firstDay":"2026-10-01","lastDay":"2026-10-03","detectedAt":"2026-10-06T08:00:00Z"}]}` | Devuelve la próxima toma, el resultado de la última y las alertas pendientes. `404` si el adulto mayor no tiene seguimiento activo. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Family Monitoring |
| `/api/v1/older-adults/{olderAdultId}/intakes` | Consultar el historial reciente de tomas (US-26) | GET | `GET /api/v1/older-adults/{olderAdultId}/intakes?caregiverId={caregiverId}&days={days}` | Path: `olderAdultId`.<br>Query: `caregiverId`, `days` (opcional). | `200` `[{"intakeId":"101","medicationName":"Losartan 50 mg","scheduledAt":"2026-10-05T13:00:00Z","status":"CONFIRMED"}]` | Devuelve las tomas de los últimos días, de la más reciente a la más antigua; vacía si no hay registros. `400` si `days` es inválido; `404` si no hay seguimiento activo. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Family Monitoring |
| `/api/v1/older-adults/{olderAdultId}/contact-channel` | Consultar el canal de contacto de un adulto mayor (US-29) | GET | `GET /api/v1/older-adults/{olderAdultId}/contact-channel?caregiverId={caregiverId}` | Path: `olderAdultId`.<br>Query: `caregiverId`. | `200` `{"type":"PHONE","value":"+51 999 888 777"}` | Devuelve el canal con el que el cuidador puede comunicarse tras una alerta. `404` si no hay seguimiento o canal. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Family Monitoring |
| `/api/v1/older-adults/{olderAdultId}/alerts/{alertId}` | Consultar el detalle de una alerta (US-27) | GET | `GET /api/v1/older-adults/{olderAdultId}/alerts/{alertId}?caregiverId={caregiverId}` | Path: `olderAdultId`, `alertId`.<br>Query: `caregiverId`. | `200` `{"id":1,"intakeId":"101","medicationName":"Losartan 50 mg","scheduledAt":"2026-10-05T13:00:00Z","reason":"Intake not confirmed within the grace period","status":"OPEN","openedAt":"2026-10-05T13:30:00Z","closedAt":null}` | Devuelve el medicamento, el horario, el estado y el motivo de la alerta. `404` si no existe. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Alerts |
| `/api/v1/older-adults/{olderAdultId}/alerts/{alertId}/status` | Actualizar el estado de seguimiento de una alerta (US-31) | PUT | `PUT /api/v1/older-adults/{olderAdultId}/alerts/{alertId}/status?caregiverId={caregiverId}` | Path: `olderAdultId`, `alertId`.<br>Query: `caregiverId`.<br>Body: `status`. | `200` `{"id":1,"intakeId":"101","medicationName":"Losartan 50 mg","scheduledAt":"2026-10-05T13:00:00Z","reason":"Intake not confirmed within the grace period","status":"OPEN","openedAt":"2026-10-05T13:30:00Z","closedAt":null}` | `ATTENDED` registra que el cuidador actuó; `CLOSED` la quita de las pendientes y la conserva en el historial. `400` si el estado no es válido; `404` si no existe; `409` si no puede pasar a ese estado. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Alerts |
| `/api/v1/older-adults/{olderAdultId}/notes` | Listar las notas de seguimiento (US-30) | GET | `GET /api/v1/older-adults/{olderAdultId}/notes?caregiverId={caregiverId}` | Path: `olderAdultId`.<br>Query: `caregiverId`. | `200` `[{"id":1,"text":"I called her and she had already taken the pill.","recordedAt":"2026-10-05T14:10:00Z","familiarId":"1"}]` | Devuelve las notas registradas, de la más reciente a la más antigua; vacía si no hay. `404` si no hay seguimiento activo. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Caregiver Notes |
| `/api/v1/older-adults/{olderAdultId}/notes` | Registrar una nota de seguimiento (US-30) | POST | `POST /api/v1/older-adults/{olderAdultId}/notes` | Path: `olderAdultId`.<br>Body: `familiarId`, `text`. | `201` `{"id":1,"text":"I called her and she had already taken the pill.","recordedAt":"2026-10-05T14:10:00Z","familiarId":"1"}` | Guarda la nota con su fecha y su autor; responde `201`. `400` si la nota es inválida; `404` si no hay seguimiento activo. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Caregiver Notes |

**Adherence Analytics**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/older-adults/{olderAdultId}/adherence/weekly` | Consultar la adherencia semanal | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/weekly?from={from}&to={to}` | Path: `olderAdultId`.<br>Query: `from`, `to`. | `200` `{"olderAdultId":"d3a10000-0000-4000-8000-000000000002","from":"2026-10-03T00:00:00Z","to":"2026-10-10T00:00:00Z","confirmedIntakes":0,"totalIntakes":0,"percentage":0.0,"onTimeIntakes":0,"lateIntakes":0,"omittedIntakes":0}` | Devuelve las tomas confirmadas, a tiempo, tardías y omitidas del período, con el porcentaje de adherencia. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · adherence-controller |
| `/api/v1/older-adults/{olderAdultId}/adherence/summary` | Consultar el resumen de adherencia | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/summary?days={days}&zone={zone}` | Path: `olderAdultId`.<br>Query: `days` (opcional), `zone` (opcional). | `204` Sin cuerpo | Devuelve los porcentajes de adherencia y puntualidad con el cambio frente al período anterior, la tendencia y las tomas recientes. `204` si no hay tomas definitivas; `400` si el período o la zona son inválidos. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Adherence Analytics |
| `/api/v1/older-adults/{olderAdultId}/adherence/recommendations` | Consultar las recomendaciones de adherencia | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/recommendations?from={from}&to={to}&zone={zone}` | Path: `olderAdultId`.<br>Query: `from`, `to`, `zone` (opcional). | `200` `[]` | Devuelve recomendaciones por medicamento con los días de evidencia; la lista va vacía si el período no tiene omisiones. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · adherence-controller |
| `/api/v1/older-adults/{olderAdultId}/adherence/patterns` | Consultar los patrones de omisión | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/patterns?from={from}&to={to}&zone={zone}` | Path: `olderAdultId`.<br>Query: `from`, `to`, `zone` (opcional). | `200` `[]` | Devuelve, por medicamento, los días de omisión y el primer y último día; la lista va vacía si no hay patrones. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · adherence-controller |
| `/api/v1/older-adults/{olderAdultId}/adherence/insights` | Consultar las recomendaciones de seguimiento según patrones | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/insights?days={days}&zone={zone}` | Path: `olderAdultId`.<br>Query: `days` (opcional), `zone` (opcional). | `204` Sin cuerpo | Devuelve el patrón detectado, la concentración por franja y las recomendaciones; solo tratan recordatorios, horarios y seguimiento, nunca la dosis. `204` si no hay evidencia suficiente; `400` si el período o la zona son inválidos. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Adherence Analytics |
| `/api/v1/older-adults/{olderAdultId}/adherence/insight` | Consultar las recomendaciones de seguimiento según patrones (ruta alterna) | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/insight?days={days}&zone={zone}` | Path: `olderAdultId`.<br>Query: `days` (opcional), `zone` (opcional). | `204` Sin cuerpo | Misma respuesta que `/adherence/insights`. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Adherence Analytics |
| `/api/v1/older-adults/{olderAdultId}/adherence/history` | Consultar el historial de tomas del período | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/history?from={from}&to={to}` | Path: `olderAdultId`.<br>Query: `from`, `to`. | `200` `[]` | Devuelve cada toma con su medicamento, horario y estado entre `from` y `to`; la lista va vacía si todavía no hay tomas en el período. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · adherence-controller |
| `/api/v1/older-adults/{olderAdultId}/adherence/consolidations` | Consolidar la adherencia de un período | POST | `POST /api/v1/older-adults/{olderAdultId}/adherence/consolidations?from={from}&to={to}&zone={zone}` | Path: `olderAdultId`.<br>Query: `from`, `to`, `zone` (opcional). | `200` `{"id":"969c2d55-5383-3507-8e83-5093803bd0be","olderAdultId":"d3a10000-0000-4000-8000-000000000002","from":"2026-10-03T00:00:00Z","to":"2026-10-10T00:00:00Z","zone":"Z","consolidatedAt":"2026-10-09T23:15:18.371490Z","confirmedIntakes":0,"totalIntakes":0,"percentage":0.0,"onTimeIntakes":0,"lateIntakes":0,"omittedIntakes":0,"patterns":[],"minimumOmissionDays":3}` | Calcula y guarda una captura de la adherencia entre `from` y `to` y la devuelve. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · adherence-controller |
| `/api/v1/older-adults/{olderAdultId}/adherence/consolidations/{snapshotId}` | Consultar una consolidación de adherencia | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/consolidations/{snapshotId}` | Path: `olderAdultId`, `snapshotId`. | `200` `{"id":"969c2d55-5383-3507-8e83-5093803bd0be","olderAdultId":"d3a10000-0000-4000-8000-000000000002","from":"2026-10-03T00:00:00Z","to":"2026-10-10T00:00:00Z","zone":"Z","consolidatedAt":"2026-10-09T23:15:18.371490Z","confirmedIntakes":0,"totalIntakes":0,"percentage":0.0,"onTimeIntakes":0,"lateIntakes":0,"omittedIntakes":0,"patterns":[],"minimumOmissionDays":3}` | Devuelve la captura guardada con sus totales y porcentajes. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · adherence-controller |

**Inventory & Replenishment**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/inventories` | Registrar el inventario inicial de un medicamento (US-40) | POST | `POST /api/v1/inventories` | Body: `medicationId`, `initialQuantity`, `replenishmentThreshold`. | `201` `{"id":"d58ca5d0-ea63-499a-947b-4cd872537e11","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","remainingStock":30,"replenishmentThreshold":5,"lowStock":false,"batches":[{"id":"117270be-c2c4-4a1e-ac18-1e62eb5bf84f","quantity":30,"registeredAt":"2026-10-09T23:15:07.775052975Z","lot":null}],"createdAt":"2026-10-09T23:15:07.775052975Z","updatedAt":"2026-10-09T23:15:07.775052975Z","daysRemaining":15,"dailyConsumptionUnits":2}` | Crea el stock con su primer lote y el umbral de reposición; solo existe un inventario por medicamento. `400` si faltan datos o la cantidad es inválida; `404` si el medicamento no existe; `409` si está inactivo o ya tiene inventario. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Inventory |
| `/api/v1/inventories/{medicationId}/replenishments` | Registrar una reposición (US-43) | POST | `POST /api/v1/inventories/{medicationId}/replenishments` | Path: `medicationId`.<br>Body: `quantity`, `lot`. | `201` `{"id":"d58ca5d0-ea63-499a-947b-4cd872537e11","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","remainingStock":40,"replenishmentThreshold":5,"lowStock":false,"batches":[{"id":"117270be-c2c4-4a1e-ac18-1e62eb5bf84f","quantity":30,"registeredAt":"2026-10-09T23:15:07.775053Z","lot":null},{"id":"b4bbf371-bd2f-4df9-9e27-a429938eec8f","quantity":10,"registeredAt":"2026-10-09T23:15:09.889009393Z","lot":"L-2026-10"}],"createdAt":"2026-10-09T23:15:07.775053Z","updatedAt":"2026-10-09T23:15:09.889009393Z","daysRemaining":20,"dailyConsumptionUnits":2}` | Agrega un lote y aumenta el stock; devuelve el inventario actualizado. `400` si faltan datos; `404` si no hay inventario; `409` si hubo una modificación concurrente. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Inventory |
| `/api/v1/inventories/{medicationId}` | Consultar el stock de un medicamento (US-41, US-42) | GET | `GET /api/v1/inventories/{medicationId}` | Path: `medicationId`. | `200` `{"id":"d58ca5d0-ea63-499a-947b-4cd872537e11","medicationId":"f66da084-42d4-4faa-ba33-996027441d07","remainingStock":40,"replenishmentThreshold":5,"lowStock":false,"batches":[{"id":"117270be-c2c4-4a1e-ac18-1e62eb5bf84f","quantity":30,"registeredAt":"2026-10-09T23:15:07.775053Z","lot":null},{"id":"b4bbf371-bd2f-4df9-9e27-a429938eec8f","quantity":10,"registeredAt":"2026-10-09T23:15:09.889009Z","lot":"L-2026-10"}],"createdAt":"2026-10-09T23:15:07.775053Z","updatedAt":"2026-10-09T23:15:09.889009Z","daysRemaining":20,"dailyConsumptionUnits":2}` | Devuelve las unidades restantes, el umbral, el indicador de stock bajo y los lotes. `404` si no hay inventario. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Inventory |

**Estado del servicio**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/health` | Verificar que el servicio está activo | GET | `GET /health` | Ninguno. | `200` `{"status":"UP"}` | Devuelve el estado del servicio (`UP`). No requiere token. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · health-controller |
| `/actuator/health` | Verificar el estado del servicio (Actuator) | GET | `GET /actuator/health` | Ninguno. | `200` `{"status":"UP"}` | Devuelve el estado del servicio (`UP`). No requiere token. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · health-controller |

**Capturas de la documentación**

Las primeras capturas las tomamos con el backend corriendo en local, con una base de datos en memoria y datos de muestra, usando la opción *Try it out* de Swagger UI.

![Swagger UI: operaciones del grupo Treatments.](assets/services-documentation/00-swagger-treatments.png)

*Figura 1. Swagger UI: operaciones del grupo Treatments.*

![Swagger UI: operaciones del grupo Medications.](assets/services-documentation/00-swagger-medications.png)

*Figura 2. Swagger UI: operaciones del grupo Medications.*

![Swagger UI: operaciones del grupo Accessibility.](assets/services-documentation/00-swagger-accessibility.png)

*Figura 3. Swagger UI: operaciones del grupo Accessibility.*

![Swagger UI: operación del grupo Notification Preferences.](assets/services-documentation/00-swagger-notification-preferences.png)

*Figura 4. Swagger UI: operación del grupo Notification Preferences.*

![POST /api/v1/older-adults/{olderAdultId}/medications: registra Losartán 50 mg y responde 201 con el medicamento creado.](assets/services-documentation/01-registrar-medicamento.png)

*Figura 5. `POST /api/v1/older-adults/{olderAdultId}/medications`: registra Losartán 50 mg y responde `201` con el medicamento creado.*

![GET /api/v1/older-adults/{olderAdultId}/medications: responde 200 con la lista de medicamentos.](assets/services-documentation/02-listar-medicamentos.png)

*Figura 6. `GET /api/v1/older-adults/{olderAdultId}/medications`: responde `200` con la lista de medicamentos.*

![PUT /api/v1/medications/{medicationId}: cambia la presentación a 100 mg y responde 200.](assets/services-documentation/03-editar-medicamento.png)

*Figura 7. `PUT /api/v1/medications/{medicationId}`: cambia la presentación a 100 mg y responde `200`.*

![POST /api/v1/older-adults/{olderAdultId}/treatments: crea el tratamiento en estado DRAFT y responde 201.](assets/services-documentation/04-crear-tratamiento.png)

*Figura 8. `POST /api/v1/older-adults/{olderAdultId}/treatments`: crea el tratamiento en estado `DRAFT` y responde `201`.*

![PUT /api/v1/treatments/{treatmentId}/regimen: asigna medicamento, dosis, frecuencia, horarios, instrucciones y recordatorio; responde 200.](assets/services-documentation/05-configurar-pauta.png)

*Figura 9. `PUT /api/v1/treatments/{treatmentId}/regimen`: asigna medicamento, dosis, frecuencia, horarios, instrucciones y recordatorio; responde `200`.*

![POST /api/v1/treatments/{treatmentId}/activation: el tratamiento pasa a ACTIVE.](assets/services-documentation/06-activar-tratamiento.png)

*Figura 10. `POST /api/v1/treatments/{treatmentId}/activation`: el tratamiento pasa a `ACTIVE`.*

![GET /api/v1/treatments/{treatmentId}: devuelve el tratamiento con su pauta.](assets/services-documentation/07-detalle-tratamiento.png)

*Figura 11. `GET /api/v1/treatments/{treatmentId}`: devuelve el tratamiento con su pauta.*

![POST /api/v1/treatments/{treatmentId}/pause: el tratamiento pasa a PAUSED.](assets/services-documentation/08-pausar-tratamiento.png)

*Figura 12. `POST /api/v1/treatments/{treatmentId}/pause`: el tratamiento pasa a `PAUSED`.*

![POST /api/v1/medications/{medicationId}/deactivation: el medicamento queda inactivo.](assets/services-documentation/09-desactivar-medicamento.png)

*Figura 13. `POST /api/v1/medications/{medicationId}/deactivation`: el medicamento queda inactivo.*

![GET /api/v1/older-adults/{olderAdultId}/medications con un cuidador sin vínculo activo: responde 403 CARE_LINK_NOT_AUTHORIZED.](assets/services-documentation/10-error-403-sin-vinculo.png)

*Figura 14. `GET /api/v1/older-adults/{olderAdultId}/medications` con un cuidador sin vínculo activo: responde `403 CARE_LINK_NOT_AUTHORIZED`.*

![GET /api/v1/users/{userId}/preferences: devuelve las preferencias del usuario.](assets/services-documentation/11-consultar-preferencias.png)

*Figura 15. `GET /api/v1/users/{userId}/preferences`: devuelve las preferencias del usuario.*

![PUT /api/v1/users/{userId}/preferences/text-size: cambia el tamaño de texto a LARGE.](assets/services-documentation/12-cambiar-tamano-texto.png)

*Figura 16. `PUT /api/v1/users/{userId}/preferences/text-size`: cambia el tamaño de texto a `LARGE`.*

![PUT /api/v1/users/{userId}/preferences/contrast: activa el contraste reforzado.](assets/services-documentation/13-activar-contraste.png)

*Figura 17. `PUT /api/v1/users/{userId}/preferences/contrast`: activa el contraste reforzado.*

![PUT /api/v1/users/{userId}/notification-preferences: configura el horario de silencio (22:00 a 07:00) y los canales de notificación.](assets/services-documentation/14-horario-silencio-y-canales.png)

*Figura 18. `PUT /api/v1/users/{userId}/notification-preferences`: configura el horario de silencio (22:00 a 07:00) y los canales de notificación.*

Las capturas siguientes son del Swagger UI desplegado en Render y muestran los grupos de endpoints de los demás Bounded Contexts.

![Swagger UI desplegado](assets/services-documentation/swagger-identity-subscription.png)

*Figura 19. Swagger UI desplegado: operaciones de Identity & Subscription.*

![Swagger UI desplegado](assets/services-documentation/swagger-care-link.png)

*Figura 20. Swagger UI desplegado: operaciones de Care Link.*

![Swagger UI desplegado](assets/services-documentation/swagger-intake-execution.png)

*Figura 21. Swagger UI desplegado: operaciones de Intake Execution.*

![Swagger UI desplegado](assets/services-documentation/swagger-family-monitoring.png)

*Figura 22. Swagger UI desplegado: operaciones de Family Monitoring (estado, alertas y notas).*

![Swagger UI desplegado](assets/services-documentation/swagger-adherence-analytics.png)

*Figura 23. Swagger UI desplegado: operaciones de Adherence Analytics.*

![Swagger UI desplegado](assets/services-documentation/swagger-inventory.png)

*Figura 24. Swagger UI desplegado: operaciones de Inventory & Replenishment.*
 

**Commits de documentación del Sprint**

Estos son los commits de `develop` que agregan o cambian la documentación OpenAPI de los endpoints.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| `vitaHealth-UPC/web-services` | `develop` | `f0cbd66` | `feat(family-monitoring): add REST controllers with OpenAPI documentation` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `6bdc2cc` | `feat(inventory): expose inventory REST API` | - InventoryController under /api/v1/inventories documented with OpenAPI<br>- Register initial inventory (US-40), get remaining stock (US-41, US-42) and register replenishment (US-43)<br>- Request/response resources and InventoryResourceAssembler<br>- InventoryExceptionHandler with stable error codes and localized messages | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `6f19a6d` | `feat(monitoring): expose real intake history and status endpoints` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `a75faae` | `feat(subscription): implement TS-14 plans and subscriptions API` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `c4fbb3a` | `feat(voice): implement TS-11 speech-to-text confirmation flow` | Integrate configurable speech-to-text confirmation, validate recognized intent and confidence, preserve intake idempotency, and keep provider failures non-mutating. | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `b171f31` | `feat: add accessibility and notification preferences endpoints` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `e4b7f33` | `feat: list medications and treatments, expose medication lookup and document with OpenAPI` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `f362d4c` | `feat(analytics): add adherence summary and insights views for the family app` | - | 06/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `c084872` | `docs(adherence): group view endpoints under Adherence Analytics in Swagger and describe parameters` | - | 06/10/2026 |

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

En este Sprint desplegamos el Landing Page en GitHub Pages y los Web Services en Render, con la base de datos PostgreSQL en Neon. También distribuimos la aplicación Android con Firebase App Distribution. Los pasos de configuración están en la sección 4.1.4.

| Producto | Plataforma | Estado en el Sprint 1 | URL |
| --- | --- | --- | --- |
| Landing Page | GitHub Pages (GitHub Actions) | Desplegado | https://vitahealth-upc.github.io/landing-page/ |
| Web Services | Render (Web Service con Docker, plan Free; rama `develop`) | Desplegado | https://web-services-yzxl.onrender.com |
| Base de datos | Neon (PostgreSQL 16, proyecto TATA, branch `production`, base `tata`) | Desplegada | (conexión privada) |
| Aplicación Android | Firebase App Distribution (proyecto `tata-vitahealth`, app `com.vitahealth.tata`) | Distribuida (versión 0.1.0, APK debug) | Invitación por correo a los testers |

**Landing Page: GitHub Pages**

El repositorio `landing-page` tiene el workflow `.github/workflows/pages.yml` (*Deploy landing page to GitHub Pages*), que se ejecuta con cada push a `develop` o `main` y también se puede lanzar a mano. Hace el checkout, configura Pages, sube el sitio estático y lo publica con `actions/deploy-pages`. En *Settings > Pages* la fuente es *GitHub Actions* y dejamos activa la opción *Enforce HTTPS*.

![GitHub Pages del repositorio landing-page: sitio publicado con GitHub Actions como fuente y HTTPS forzado.](assets/githubPageEvidence.png)

*Figura 1. GitHub Pages del repositorio `landing-page`: sitio publicado con GitHub Actions como fuente y HTTPS forzado.*

![Landing Page publicada en https://vitahealth-upc.github.io/landing-page/.](assets/landingPageEvidence.png)

*Figura 2. Landing Page publicada en https://vitahealth-upc.github.io/landing-page/.*

**Base de datos: Neon**

En Neon creamos el proyecto TATA con el plan Free, en la región AWS US East 2 (Ohio), con el branch `production` y la base `tata`. La cadena de conexión la copiamos desde *Connect*, con *connection pooling* activo y el rol `tata_owner`. La contraseña no se muestra en las capturas.

![Neon: resumen del proyecto TATA, branch production.](assets/deployment-evidence/neon-proyecto.png)

*Figura 3. Neon: resumen del proyecto TATA, branch `production`.*

![Neon: cadena de conexión con la contraseña oculta.](assets/deployment-evidence/neon-connect.png)

*Figura 4. Neon: cadena de conexión con la contraseña oculta.*

**Web Services: Render**

En Render creamos un Web Service enlazado al repositorio `vitaHealth-UPC/web-services`, rama `develop`, con entorno Docker (el `Dockerfile` está en la raíz) y plan Free. La conexión a la base de datos va en las variables de entorno `SPRING_DATASOURCE_URL` (`jdbc:postgresql://<host>.neon.tech:5432/tata?sslmode=require`), `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD`, así que ningún secreto queda en el repositorio. En producción las tablas se crean al arrancar con `spring.jpa.hibernate.ddl-auto=update`. Después agregamos la variable `TATA_DEMO_SEED=true`, que crea una cuenta de demostración al arrancar, porque el envío del código de verificación por correo todavía no está integrado.

![Render: variables de entorno del servicio con los valores ocultos.](assets/deployment-evidence/render-env.png)

*Figura 5. Render: variables de entorno del servicio con los valores ocultos.*

Lanzamos el primer despliegue a mano; terminó con *Deploy succeeded* y el servicio quedó en estado *Live*.

![Render: despliegue exitoso y servicio en estado Live.](assets/deployment-evidence/render-deploy.png)

*Figura 6. Render: despliegue exitoso y servicio en estado Live.*

**Verificación**

`GET /health` responde `{"status":"UP"}` y Swagger UI abre en la URL pública. Como el plan Free de Render suspende la instancia cuando no recibe tráfico, la primera petición después de un rato puede tardar en responder.

![Verificación de GET /health en la URL pública.](assets/deployment-evidence/health.png)

*Figura 7. Verificación de `GET /health` en la URL pública.*

![Swagger UI en la URL pública del backend.](assets/deployment-evidence/swagger-desplegado.png)

*Figura 8. Swagger UI en la URL pública del backend.*

**Aplicación Android: Firebase App Distribution**

Para distribuir la aplicación Android creamos el proyecto `tata-vitahealth` en Firebase, con el plan Spark, y registramos la app `Tata` con el identificador `com.vitahealth.tata`.

![Firebase: resumen del proyecto tata-vitahealth con la app Tata registrada.](assets/deployment-evidence/FirebaseDeployment1.png)

*Figura 9. Firebase: resumen del proyecto `tata-vitahealth` con la app Tata registrada.*

Generamos el APK con `./gradlew :app:assembleDebug`, que apunta por defecto al backend desplegado en Render, y lo subimos a App Distribution. Firebase confirmó la carga de `app-debug.apk` y creó la versión 0.1.0 (1). Para este Sprint usamos el APK de debug; la versión firmada de release queda pendiente.

![Firebase: se subió app-debug.apk correctamente y se crea la versión 0.1.0.](assets/deployment-evidence/FirebaseDeployment2.png)

*Figura 10. Firebase App Distribution: carga correcta de `app-debug.apk`.*

Después invitamos a un verificador y escribimos las notas de la versión ("Segundo Hito App Moviles"). El panel de versiones muestra la 0.1.0 con 1 invitado, 1 invitación aceptada y 1 descarga.

![Firebase: versión 0.1.0 con 1 invitado, 1 aceptada y 1 descargada.](assets/deployment-evidence/FirebaseDeployment.png)

*Figura 11. Firebase App Distribution: versión 0.1.0 distribuida a un verificador.*

El verificador recibió un correo con la invitación a probar Tata (`com.vitahealth.tata`), desde el que acepta la invitación con su cuenta de Google, habilita la instalación desde orígenes desconocidos y descarga la app con Firebase App Distribution.

![Correo de invitación de Firebase App Distribution para probar Tata.](assets/deployment-evidence/pruebaFirebase.jpeg)

*Figura 12. Correo de invitación de Firebase App Distribution para probar Tata.*

**Commits de despliegue del Sprint**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| `vitaHealth-UPC/web-services` | `develop` | `67511a1` | `chore(deploy): add Docker packaging, health and DATABASE_URL mapping Prepare the Spring Boot API so Railway can build and run it.` | - | 07/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `7582274` | `fix(deploy): use published Temurin 26 Docker base images` | - | 07/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `aebd362` | `fix(deploy): map DATABASE_URL into Spring datasource for Neon/Render` | - | 07/10/2026 |
| `vitaHealth-UPC/landing-page` | `develop` | `01ef128` | `ci: add GitHub Pages preview from develop` | - | 02/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `a941b15` | `feat: add demo account seeders enabled by TATA_DEMO_SEED` | - | 09/10/2026 |
| `vitaHealth-UPC/web-services` | `develop` | `d9d2518` | `fix: create the demo caregiver by id and use a free default email` | - | 09/10/2026 |


#### 4.2.1.9. Team Collaboration Insights during Sprint

<p align="center">
  <img src="assets/repository-evidence/android-collaboration.png" alt="Contribuciones de Android en GitHub" width="960">
</p>

*Figura. Contribuciones en main del repositorio Android, sin commits de merge.*

<p align="center">
  <img src="assets/repository-evidence/backend-collaboration.png" alt="Contribuciones del backend en GitHub" width="960">
</p>

*Figura. Contribuciones en main del backend, sin commits de merge.*

El equipo distribuye el trabajo por historias y bounded contexts. Los Pull Requests reúnen implementación, revisión e integración; los historiales muestran la participación de los integrantes en los productos.

| Producto | Colaboración |
| --- | --- |
| Landing | Propuesta de valor, funcionalidades, planes y adaptación responsive |
| Backend | Cuenta, vínculo, tratamiento, tomas, seguimiento y servicios de apoyo |
| Android | Vistas, contratos de API, navegación y validación visual |
| Reporte | Diseño, evidencias del Sprint y documentación del producto |

Enlace a colaboración de landing-page:

https://github.com/vitaHealth-UPC/landing-page/graphs/contributors

Enlace a colaboración de web-services:

https://github.com/vitaHealth-UPC/web-services/graphs/contributors

Enlace a colaboración de mobile-android:

https://github.com/vitaHealth-UPC/mobile-android/graphs/contributors

Enlace a colaboración de project-report:

https://github.com/vitaHealth-UPC/project-report/graphs/contributors

### 4.2.2. Sprint 2

En el Sprint 2 implementamos la aplicación multiplataforma de Tata con Flutter y Dart, reutilizando los contratos REST y las 45 historias móviles definidas para Android. La planificación comprende 15 User Stories, seis Technical Stories y un Spike Story (81 Story Points), centrados en la confirmación de tomas, alertas, seguimiento familiar, tratamientos y accesibilidad.

#### 4.2.2.1. Sprint Planning 2

El objetivo del Sprint 2 es consolidar el cuidado cotidiano del adulto mayor y trasladar los recorridos nativos a Flutter con los mismos contratos REST.

| Campo | Detalle |
| --- | --- |
| Sprint # | Sprint 2 |
| **Sprint Planning Background** | |
| Date | 2026-10-10 (fecha propuesta para el cronograma del Sprint 2) |
| Time | 19:00, hora de Perú (horario propuesto) |
| Location | Reunión virtual (modalidad propuesta) |
| Prepared By | Diaz Yurivilca, Sofia |
| Attendees (to the meeting) | Integrantes convocados: Quispe Pérez, Eder Edu / Diaz Yurivilca, Sofia / Morales Venegas, David Joel / Cabrera Novoa, Leonardo Moises / Alfaro Mallma, Joaquín Alberto / Velasquez Laquihuanaco, Eduardo David |
| Sprint 1 Review Summary | Landing desplegada; contratos de acceso, vinculación, tratamientos y agenda disponibles; recorridos iniciales en Android. |
| Sprint 1 Retrospective Summary | Como acción de mejora, se prioriza la integración de contratos, los estados de error, la automatización de pruebas y la migración multiplataforma. |
| Sprint 2 Goal | Integrar confirmación, seguimiento familiar, gestión de tratamientos y accesibilidad, preservando el catálogo de Android en Flutter. |
| Sprint 2 Velocity | 81 Story Points planificados; la velocidad efectiva corresponde a las historias aceptadas. |
| Sum of Story Points | 81 |

**Historias y tareas técnicas asignadas al Sprint 2**

| Story ID | Título | Epic | Story Points |
| --- | --- | --- | --- |
| US-06 | Confirmación accesible de una toma | EPIC-03 | 5 |
| US-07 | Alerta ante una toma no confirmada | EPIC-04 | 5 |
| US-25 | Consulta del estado reciente del adulto mayor | EPIC-04 | 3 |
| US-24 | Consulta de agenda diaria de tomas | EPIC-03 | 3 |
| US-26 | Consulta del historial reciente de tomas | EPIC-04 | 3 |
| US-27 | Consulta del detalle de una alerta | EPIC-04 | 2 |
| US-22 | Recordatorio reforzado por falta de confirmación | EPIC-03 | 3 |
| US-23 | Confirmación dentro del periodo de tolerancia | EPIC-03 | 3 |
| US-18 | Activación y pausa de un tratamiento | EPIC-02 | 3 |
| US-04 | Edición y desactivación de un medicamento | EPIC-02 | 3 |
| US-21 | Consulta del detalle de una toma | EPIC-03 | 2 |
| US-19 | Consulta del detalle de un tratamiento | EPIC-02 | 2 |
| US-29 | Contacto con el adulto mayor ante una alerta | EPIC-04 | 2 |
| US-35 | Ajuste del tamaño de texto | EPIC-06 | 2 |
| US-36 | Activación de mayor contraste | EPIC-06 | 2 |
| TS-04 | API de confirmación de tomas | EPIC-03 | 5 |
| TS-09 | API de resumen familiar e historial | EPIC-04 | 5 |
| TS-05 | Proceso automático de tomas sin confirmar | EPIC-04 | 5 |
| TS-06 | Integración del servicio de notificaciones push | EPIC-04 | 5 |
| TS-11 | Integración de reconocimiento de voz | EPIC-03 | 5 |
| TS-13 | Almacenamiento local y sincronización | EPIC-03 | 8 |
| SP-02 | Investigación de detección de patrones de olvido | EPIC-05 | 5 |
| **Total** |  |  | 81 |

#### 4.2.2.2. Aspect Leaders and Collaborators

La matriz organiza las responsabilidades previstas del Sprint 2. L identifica al líder y C al colaborador.

| Integrante | GitHub Username | Confirmación de tomas | Alertas y seguimiento familiar | Gestión de tratamientos | Accesibilidad | Procesos de soporte | Migración a Flutter |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Morales Venegas, David Joel | David-std2 | C | C | C | C | L | L |
| Velasquez Laquihuanaco, Eduardo David | lalo-dev8 | - | L | L | L | C | C |
| Cabrera Novoa, Leonardo Moises | u202415820 | L | C | - | - | C | C |
| Diaz Yurivilca, Sofía | u20241a195-cmd | - | C | - | C | - | C |
| Alfaro Mallma, Joaquín Alberto | elprrr / elperro123xd | - | - | - | - | - | - |
| Quispe Pérez, Eder Edu | DuDu-0912 | - | - | - | - | - | - |

Eduardo aporta a tratamientos, accesibilidad y seguimiento familiar; Leonardo a confirmación por voz, recordatorios y persistencia; Sofía a adherencia y navegación accesible; David a integración, notificaciones y arquitectura.

#### 4.2.2.3. Sprint Backlog 2

El Sprint Backlog organiza las tareas de implementación y revisión de las historias en Trello. Las estimaciones de esfuerzo utilizan dos horas por Story Point y un timebox de ocho horas para SP-02.

<p align="center"><img src="assets/sprint2/trello-board.png" alt="Tablero público Trello consultado el 24/11/2026" width="900"></p>

*Figura. Tablero público Trello consultado el 24/11/2026.*

Enlace: https://trello.com/b/wuHmMypU/apps-moviles

| Historia | Título | Task ID | Tarea | Estimación (horas) | Responsable propuesto | Estado técnico |
| --- | --- | --- | --- | --- | --- | --- |
| US-06 | Confirmación accesible de una toma | S2-T01 | Confirmación por toque y voz, estados y pruebas | 10 | Leonardo / David | Done |
| US-07 | Alerta ante una toma no confirmada | S2-T02 | Integrar omisiones, alertas y detalle | 10 | Eduardo / David | Done |
| US-25 | Consulta del estado reciente del adulto mayor | S2-T03 | Consultar y mostrar resumen familiar | 6 | Eduardo / David | Done |
| US-24 | Consulta de agenda diaria de tomas | S2-T04 | Agenda de tomas por fecha | 6 | Leonardo / David | Done |
| US-26 | Consulta del historial reciente de tomas | S2-T05 | Historial de tomas y resultados | 6 | Eduardo / David | Done |
| US-27 | Consulta del detalle de una alerta | S2-T06 | Detalle y estado de alerta | 4 | Eduardo / David | Done |
| US-22 | Recordatorio reforzado por falta de confirmación | S2-T07 | Recordatorio reforzado y dosis pendientes | 6 | Leonardo / David | Done |
| US-23 | Confirmación dentro del periodo de tolerancia | S2-T08 | Confirmación dentro de tolerancia | 6 | David | Done |
| US-18 | Activación y pausa de un tratamiento | S2-T09 | Activar, pausar y reanudar tratamiento | 6 | Eduardo / David | Done |
| US-04 | Edición y desactivación de un medicamento | S2-T10 | Editar, desactivar y reactivar medicamentos | 6 | Eduardo / David | Done |
| US-21 | Consulta del detalle de una toma | S2-T11 | Detalle y estado de toma | 4 | Leonardo / David | Done |
| US-19 | Consulta del detalle de un tratamiento | S2-T12 | Consultar detalle de tratamiento | 4 | Eduardo / David | Done |
| US-29 | Contacto con el adulto mayor ante una alerta | S2-T13 | Resolver canal de contacto autorizado | 4 | Eduardo / David | Done |
| US-35 | Ajuste del tamaño de texto | S2-T14 | Aplicar escala de texto y verificar vistas | 4 | Eduardo / David | Done |
| US-36 | Activación de mayor contraste | S2-T15 | Aplicar contraste y persistir preferencias | 4 | Eduardo / David | Done |
| TS-04 | API de confirmación de tomas | S2-T16 | Contrato de confirmación e idempotencia | 10 | David | Done |
| TS-09 | API de resumen familiar e historial | S2-T17 | Contratos de resumen familiar e historial | 10 | David | Done |
| TS-05 | Proceso automático de tomas sin confirmar | S2-T18 | Procesamiento de omisiones, concurrencia y aislamiento | 10 | David | Done |
| TS-06 | Integración del servicio de notificaciones push | S2-T19 | Registro de dispositivos, política y recepción push | 10 | David / Eduardo | Done |
| TS-11 | Integración de reconocimiento de voz | S2-T20 | Captura de voz y contrato WAV multipart | 10 | Leonardo / David | Done |
| TS-13 | Almacenamiento local y sincronización | S2-T21 | Persistencia por sesión y sincronización de confirmaciones | 16 | Leonardo / David | Done |
| SP-02 | Investigación de detección de patrones de olvido | S2-T22 | Evaluar criterios de patrones y recomendaciones | 8 | Sofía / David | Done |

**Backlog de implementación multiplataforma**

Las 45 historias móviles se organizan por su sprint de origen y su rama de implementación en Flutter.

| Historia | Título | Sprint original | Rama de Flutter | Commit de referencia | Autor registrado |
| --- | --- | --- | --- | --- | --- |
| US-01 | Ingreso simplificado a la aplicación | Sprint 1 | `feature/us-01-pin-access` | [`b2493b3`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/b2493b3) | u202415820 |
| US-02 | Vinculación con la cuenta del adulto mayor | Sprint 1 | `feature/us-02-care-link` | [`ce70f0d`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/ce70f0d) | David Joel Morales Venegas |
| US-03 | Registro de un nuevo medicamento | Sprint 1 | `feature/us-03-register-medication` | [`8cce4df`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/8cce4df) | Eduardo |
| US-04 | Edición y desactivación de un medicamento | Sprint 2 | `feature/us-04-update-deactivate-medication` | [`8cce4df`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/8cce4df) | Eduardo |
| US-05 | Recordatorio de toma de medicamento | Sprint 1 | `feature/us-05-dose-reminder` | [`e604dd3`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/e604dd3) | u202415820 |
| US-06 | Confirmación accesible de una toma | Sprint 2 | `feature/us-06-dose-confirmation` | [`ca0faf9`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/ca0faf9) | u202415820 |
| US-07 | Alerta ante una toma no confirmada | Sprint 2 | `feature/us-07-missed-dose-alert` | [`efc6d20`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/efc6d20) | Eduardo |
| US-08 | Resumen semanal de adherencia | Sprint 3 | `feature/us-08-weekly-adherence-summary` | [`911a8a2`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/911a8a2) | u20241a195-cmd |
| US-09 | Alerta de patrón de olvido recurrente | Sprint 3 | `feature/us-09-recurring-omission-pattern` | [`643caf1`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/643caf1) | u20241a195-cmd |
| US-10 | Registro de cuenta del familiar | Sprint 1 | `feature/us-10-caregiver-registration` | [`ce70f0d`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/ce70f0d) | David Joel Morales Venegas |
| US-11 | Verificación del correo del familiar | Sprint 1 | `feature/us-11-email-verification` | [`cd772b4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/cd772b4) | u202415820 |
| US-12 | Registro del perfil del adulto mayor | Sprint 1 | `feature/us-12-older-adult-profile` | [`a0aa276`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/a0aa276) | u202415820 |
| US-13 | Consentimiento para establecer el vínculo | Sprint 1 | `feature/us-13-care-consent` | [`ce70f0d`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/ce70f0d) | David Joel Morales Venegas |
| US-14 | Creación de un tratamiento | Sprint 1 | `feature/us-14-create-treatment` | [`8cce4df`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/8cce4df) | Eduardo |
| US-15 | Definición de dosis y frecuencia | Sprint 1 | `feature/us-15-dose-frequency` | [`7c4b3a6`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/7c4b3a6) | David Joel Morales Venegas |
| US-16 | Configuración de horarios e instrucciones | Sprint 1 | `feature/us-16-schedule-instructions` | [`7c4b3a6`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/7c4b3a6) | David Joel Morales Venegas |
| US-17 | Configuración de recordatorios | Sprint 1 | `feature/us-17-treatment-reminders` | [`157acea`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/157acea) | David Joel Morales Venegas |
| US-18 | Activación y pausa de un tratamiento | Sprint 2 | `feature/us-18-treatment-activation-pause` | [`157acea`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/157acea) | David Joel Morales Venegas |
| US-19 | Consulta del detalle de un tratamiento | Sprint 2 | `feature/us-19-treatment-detail` | [`157acea`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/157acea) | David Joel Morales Venegas |
| US-20 | Consulta de la próxima toma | Sprint 1 | `feature/us-20-next-dose` | [`b2493b3`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/b2493b3) | u202415820 |
| US-21 | Consulta del detalle de una toma | Sprint 2 | `feature/us-21-dose-detail` | [`6d2d8ab`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/6d2d8ab) | u202415820 |
| US-22 | Recordatorio reforzado por falta de confirmación | Sprint 2 | `feature/us-22-reinforced-reminder` | [`6b336c1`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/6b336c1) | u202415820 |
| US-23 | Confirmación dentro del periodo de tolerancia | Sprint 2 | `feature/us-23-late-dose-confirmation` | [`6d2d8ab`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/6d2d8ab) | u202415820 |
| US-24 | Consulta de agenda diaria de tomas | Sprint 2 | `feature/us-24-daily-schedule` | [`6d2d8ab`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/6d2d8ab) | u202415820 |
| US-25 | Consulta del estado reciente del adulto mayor | Sprint 2 | `feature/us-25-recent-care-status` | [`efc6d20`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/efc6d20) | Eduardo |
| US-26 | Consulta del historial reciente de tomas | Sprint 2 | `feature/us-26-intake-history` | [`341810e`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/341810e) | u20241a195-cmd |
| US-27 | Consulta del detalle de una alerta | Sprint 2 | `feature/us-27-alert-detail` | [`efc6d20`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/efc6d20) | Eduardo |
| US-28 | Configuración de preferencias de notificación | Sprint 3 | `feature/us-28-notification-preferences` | [`c9533e4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) | Eduardo |
| US-29 | Contacto con el adulto mayor ante una alerta | Sprint 2 | `feature/us-29-alert-contact` | [`efc6d20`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/efc6d20) | Eduardo |
| US-30 | Registro de una nota de seguimiento | Sprint 4 | `feature/us-30-followup-note` | [`efc6d20`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/efc6d20) | Eduardo |
| US-31 | Actualización del seguimiento de una alerta | Sprint 3 | `feature/us-31-alert-followup` | [`efc6d20`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/efc6d20) | Eduardo |
| US-32 | Consulta del historial de adherencia | Sprint 3 | `feature/us-32-adherence-history` | [`341810e`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/341810e) | u20241a195-cmd |
| US-33 | Identificación de tomas tardías y omitidas | Sprint 3 | `feature/us-33-late-omitted-classification` | [`341810e`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/341810e) | u20241a195-cmd |
| US-34 | Recomendaciones a partir de patrones | Sprint 3 | `feature/us-34-adherence-recommendations` | [`341810e`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/341810e) | u20241a195-cmd |
| US-35 | Ajuste del tamaño de texto | Sprint 2 | `feature/us-35-text-size` | [`c9533e4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) | Eduardo |
| US-36 | Activación de mayor contraste | Sprint 2 | `feature/us-36-high-contrast` | [`c9533e4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) | Eduardo |
| US-37 | Reducción de movimiento | Sprint 3 | `feature/us-37-reduced-motion` | [`c9533e4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) | Eduardo |
| US-38 | Activación de ayuda de lectura | Sprint 3 | `feature/us-38-reading-assistance` | [`c9533e4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) | Eduardo |
| US-39 | Configuración de horario de silencio y canales | Sprint 3 | `feature/us-39-quiet-hours-channels` | [`c9533e4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) | Eduardo |
| US-40 | Registro de inventario inicial | Sprint 4 | `feature/us-40-initial-inventory` | [`270a898`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/270a898) | u202415820 |
| US-41 | Consulta de stock restante | Sprint 4 | `feature/us-41-stock-status` | [`270a898`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/270a898) | u202415820 |
| US-42 | Aviso de stock bajo | Sprint 4 | `feature/us-42-low-stock-alert` | [`e2c5d15`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/e2c5d15) | u202415820 |
| US-43 | Registro de reposición de medicamento | Sprint 4 | `feature/us-43-restock` | [`270a898`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/270a898) | u202415820 |
| US-44 | Consulta del plan actual | Sprint 4 | `feature/us-44-current-plan` | [`564466a`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/564466a) | u202415820 |
| US-45 | Activación o cambio de suscripción | Sprint 4 | `feature/us-45-change-subscription` | [`564466a`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/564466a) | u202415820 |

Catálogo Android: https://github.com/vitaHealth-UPC/mobile-android/blob/main/docs/architecture/user-stories.md

Catálogo Flutter: https://github.com/vitaHealth-UPC/mobile-cross-platform/blob/main/docs/architecture/user-stories.md

#### 4.2.2.4. Development Evidence for Sprint Review

Implementamos los recorridos de Tata en Flutter con Dart, BLoC, adaptadores REST y persistencia local con Drift. Integramos confirmación por voz, agenda, tratamientos, seguimiento familiar, adherencia y preferencias de accesibilidad. Los servicios REST incorporan las operaciones de soporte para estos flujos.

Al cierre del Sprint atendimos el primer reporte del tester (diez observaciones) y validamos los recorridos en un emulador contra el backend. Las correcciones agregan tratamientos con varios medicamentos y frecuencia «Cada N horas», dosis personalizada, stock inicial al registrar un medicamento, corrección del último ingreso de inventario con historial de movimientos, búsqueda y orden del catálogo, tamaño de texto con control deslizante y movimiento reducido en las transiciones. En el vínculo de cuidado, el familiar puede dejar de cuidar a una persona, ver si el adulto mayor tiene la sesión iniciada y generarle un código de acceso de un solo uso. Además, otro cuidador puede unirse con una invitación que el adulto mayor acepta o rechaza, y el adulto mayor puede eliminar su cuenta.

La siguiente tabla reúne los commits de Flutter y de los servicios REST del Sprint 2.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| `vitaHealth-UPC/web-services` | `main` | [`4bc1c69`](https://github.com/vitaHealth-UPC/web-services/commit/4bc1c69690374e3f8ff0971f995d646e1a4048a9) | `fix(ts-05): ignore delayed unconfirmed events after intake confirmation` | - | 10/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`8c128e8`](https://github.com/vitaHealth-UPC/web-services/commit/8c128e89150b5504a1d5fd009dd4c137c4d52d4a) | `fix(ts-05): lock scheduler candidates before reporting unresolved intakes` | - | 11/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`95d5638`](https://github.com/vitaHealth-UPC/web-services/commit/95d56383ed7f817b965580c6890016012469ed17) | `feat(ts-06): persist the call notification channel preference` | - | 11/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`8a4b0b7`](https://github.com/vitaHealth-UPC/web-services/commit/8a4b0b769417ad3cefcafad15f3501d855335835) | `feat(ts-06): persist notification policy and emergency contacts` | - | 11/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`2de88ed`](https://github.com/vitaHealth-UPC/web-services/commit/2de88edbbeb9bc9cfeef6cfcf1dd820029c6ba8c) | `fix(ts-06): serialize notification effects and escalation decisions` | - | 11/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`e3fab7e`](https://github.com/vitaHealth-UPC/web-services/commit/e3fab7e1635a207df1b591dc8b56a10501c439f8) | `release: consolidate verified APMO backend contracts and security` | - | 26/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`a3a8a7c`](https://github.com/vitaHealth-UPC/web-services/commit/a3a8a7c7401203419d77c72028a5cde37bd4113b) | `fix: minor changes` | - | 23/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`934fab2`](https://github.com/vitaHealth-UPC/web-services/commit/934fab26a1dc95c929436266ef06c2967814161d) | `merge: minor changes` | - | 23/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`f10227d`](https://github.com/vitaHealth-UPC/web-services/commit/f10227d391d3fac71685e59e2f6a83d2f8f2e9fa) | `feat(treatment): delete medications while retaining clinical history` | - | 24/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`52b19f2`](https://github.com/vitaHealth-UPC/web-services/commit/52b19f2556aa9af9d8bdfb053afb9ce05deac14d) | `fix(treatment): allow editing retired medications` | - | 24/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`cd00773`](https://github.com/vitaHealth-UPC/web-services/commit/cd007736dd2c6e2db7e661b336352570cf16afb0) | `feat(inventory): correct the newest receipt once and expose consumption history` | - | 25/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`ab19049`](https://github.com/vitaHealth-UPC/web-services/commit/ab19049ccb501555bf78ae326a6b0da6c06fa567) | `feat(treatment): support multi-medication plans and whole-hour intervals` | - | 25/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`5825e27`](https://github.com/vitaHealth-UPC/web-services/commit/5825e27cc5ff20ea85c30984e78de1d6c0386820) | `feat(care-link): end links, adult access codes, co-caregivers and account removal` | - | 25/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`786f8df`](https://github.com/vitaHealth-UPC/web-services/commit/786f8df5f82e23e7b17b672a58f25340a6a3bf74) | `merge: integrate tester report corrections` | - | 25/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`ce70f0d`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/ce70f0df518320cc1eec50431a3102471cb0bc1d) | `feat: share Flutter identity and care-link checkpoint` | - | 02/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`bfe62b9`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/bfe62b9ab3ad757fd68768da7c66ec7484d4e511) | `feat: add adult PIN access and next-dose home` | - | 03/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`4ff897a`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/4ff897a112169c3b43cd2cfcb960c1479fa5be37) | `feat: add weekly intake agenda and touch confirmation` | - | 03/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`7356703`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/7356703d578a864f4bf8e56f98fe6bbd5adf4f64) | `feat(intake-execution): confirm intakes by voice` | - | 13/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`8cce4df`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/8cce4dfe954cc4f739a3e5cd8e860f1d372f042f) | `feat(treatment-management): add medication and treatment flows` | - | 12/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`c9533e4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e416caddaa59c9167c5757571e4efb8b2c6) | `feat(accessibility-preferences): add accessibility and notification preferences` | - | 12/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`47d115f`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/47d115f3d21c06585334c1bceeb89af89b0ff0b8) | `feat(family-monitoring): add the family summary, alerts and notes screens` | - | 13/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`0d1e593`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/0d1e593006ff6ff20277d4b74175a01bf5746b15) | `feat(omission-escalation): migrate the Omission & Escalation bounded context` | - | 13/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`911a8a2`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/911a8a2ec557e042a19937e9bfd1f8484500c882) | `feat(adherence-analytics): load the weekly adherence for a host screen` | - | 11/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`4caf3b6`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/4caf3b6e78bdd2458380c4c4cefe44f7f28ef70e) | `feat(intake-execution): schedule dose reminders that arrive with the app closed` | - | 17/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`62c1acd`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/62c1acd2119ebd00852aa44828fc991933a7aa6a) | `feat(intake-execution): keep medication and treatment references in the offline cache` | - | 17/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`1aeea68`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/1aeea68393df3d848a3144ffe0076e691f88b939) | `feat(intake-execution): align weekly calendar and connect adult notes` | - | 18/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`001d82a`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/001d82ae3538a542991a0fa716059259d29966be) | `feat(treatment): align medication registration and carry regimen details` | - | 18/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`65c95b4`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/65c95b4b0524b147334e0365ea3d06f536ee5b61) | `feat(identity): connect social providers with guarded Tata sessions` | - | 23/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`7f00a2f`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/7f00a2f5d79279d7c3ff8e16e373f9ed7e1f675a) | `feat(omission): receive Android background messages with session checks` | - | 23/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`7e88fc6`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/7e88fc60ca6a9b021819d874d46b995e7832bf4b) | `fix(identity): improve access navigation and password visibility` | - | 24/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`d4c0408`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/d4c0408137f587247b11af4fbb358233a3d77096) | `fix(network): prepare backend before requests after inactivity` | - | 24/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`0c2cb6b`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/0c2cb6b955755d0dcf08505e557c61cf0522a520) | `merge: update Flutter release 1.0.0` | - | 24/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`d0cfe40`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/d0cfe407f28b24445ecbe4b548d2a69d03278cd2) | `fix(treatment): simplify medication flows and validate prescribed schedules` | - | 24/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`925c60c`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/925c60cf6c3d1f4ce7fb0952885391b0407b45ea) | `fix(treatment): align visual design and inline feedback` | - | 24/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`e43f302`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/e43f30284ab3abcff8bf0fdc97200a5d69db1b87) | `feat(treatment): add permanent medication catalog removal` | - | 24/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`03d7234`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/03d7234e6a436c26287e3e29552b220ab5139e7d) | `fix: address the first tester report` | - | 25/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`d060805`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/d060805521b6bdf5d66816913b135ec1d411ef94) | `fix: second caregiver, account removal and walkthrough usability fixes` | - | 25/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`39c7226`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/39c722655bf2ae4fece280a7f912e1602cc7efc2) | `merge: update Flutter release 1.0.0` | - | 25/11/2026 |


<p align="center"><img src="assets/sprint2/flutter-commits.png" alt="Historial de commits de mobile-cross-platform en main" width="900"></p>

*Figura. Historial de commits de mobile-cross-platform en main.*

- web-services: https://github.com/vitaHealth-UPC/web-services/commits/main/
- mobile-cross-platform: https://github.com/vitaHealth-UPC/mobile-cross-platform/commits/main/

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

En Flutter usamos `flutter_test` para probar casos de uso, BLoC, repositorios y pantallas. Las respuestas HTTP se simulan con `MockClient` y la sesión con un almacén en memoria. Los servicios REST se prueban con JUnit 5, Spring Boot, MockMvc y H2.

El 25/11/2026 Flutter ejecutó 906 pruebas automatizadas sin fallos sobre el código integrado en `39c7226`. El análisis estático no reportó incidencias y GitHub Actions completó las comprobaciones de Flutter y Web Services. Una prueba de extremo a extremo opcional (`tester_flows_probe_test`) recorrió los flujos del reporte del tester contra el backend real.

**Unit Tests**

| Prueba | Historias | Comportamiento |
| --- | --- | --- |
| ReportUnconfirmedIntakeCommandHandlerTest | TS-05 | Usa el plazo exacto del tratamiento, no sobrescribe una confirmación registrada y no publica dos veces la misma toma |
| NotificationPolicyTest | TS-06, US-39 | Tiempos crecientes desde la toma programada, precisión al minuto y destinatarios normalizados |
| SendReinforcedReminderCommandHandlerTest | TS-06 | Encola el recordatorio reforzado una sola vez, no lo envía para tomas resueltas y no simula la entrega si falla el almacenamiento |
| access_bloc_test, session_repository_test y secure_session_store_test (Flutter) | US-10, US-11 | Sesión cifrada, restauración y descarte de respuestas que llegan después de un cambio de sesión |
| registration_flow_test, registration_repository_test y recovery_test (Flutter) | US-10, US-11 | Registro del familiar, verificación del correo y recuperación de la contraseña |
| care_link_repository_test, consent_flow_test y withdrawal_flow_test (Flutter) | US-02, US-12, US-13 | Registro del adulto mayor, invitación, consentimiento y su retiro |
| pin_access_repository_test y pin_flow_test (Flutter) | US-01 | Creación del PIN, ingreso, PIN incorrecto y bloqueo temporal |
| adult_home_test e intake_reader_test (Flutter) | US-20, US-24 | Próxima toma, progreso del día y agenda semanal |
| intake_confirmation_test y dose_flow_test (Flutter) | US-06, US-21 | Detalle de la toma, confirmación por toque, confirmación repetida y tomas que ya no se pueden confirmar |

**Integration & Acceptance Tests**

| Prueba | Historias | Comportamiento |
| --- | --- | --- |
| AutomaticUnconfirmedIntakeIntegrationTest | TS-05 | La toma no confirmada se reporta una sola vez y queda omitida de forma definitiva |
| UnconfirmedIntakeRollbackIntegrationTest | TS-05 | Un fallo en el procesamiento no bloquea a las demás tomas y se puede reintentar sin duplicar casos |
| OmissionAndMonitoringFlowTest | TS-05 | Recorrido completo de la omisión: caso pendiente, alerta al familiar, escalamiento y cierre; un evento tardío no abre un caso para una toma confirmada |
| NotificationConcurrencyIntegrationTest | TS-06 | Recordatorios y alertas concurrentes se encolan una sola vez y el escalamiento no se salta niveles |
| CaregiverLinkManagementApiIntegrationTest | US-02, US-13 | El familiar termina un vínculo y genera un código de acceso de un solo uso; el adulto mayor con PIN se identifica sin recibir sesión y uno sin PIN recibe una sesión para crearlo |
| CoCaregiverApiIntegrationTest | US-02, US-13 | Un segundo cuidador se une con una invitación, queda en espera hasta que el adulto mayor la acepta o rechaza, y la eliminación de la cuenta revoca vínculos y sesiones |
| AccessibilityApiIntegrationTest | TS-06, US-39 | La política y los contactos de emergencia se conservan al recargar; una política inválida no sobrescribe la guardada |
| caregiver_setup_flow_test, consent_flow_test y dose_flow_test (Flutter) | US-02, US-06, US-13 | Flujos completos en pantalla, desde el registro del adulto mayor y su consentimiento hasta la confirmación de una toma |

Enlace a pruebas del backend:

https://github.com/vitaHealth-UPC/web-services/tree/main/src/test

Enlace a pruebas Flutter:

https://github.com/vitaHealth-UPC/mobile-cross-platform/tree/main/test

**Prueba de confirmación repetida en Flutter**

```dart
test('an idempotent replay is reported as already confirmed', () async {
  final repo = RemoteIntakeConfirmation(
    api: api((_) async => _json(evidence(alreadyConfirmed: true), 200)),
    store: MemorySessionStore(session()),
  );
  final result = await ConfirmIntake(repo)('intake-1');
  expect(
    (result as AppSuccess<ConfirmationReceipt>).value.alreadyConfirmed,
    isTrue,
  );
});
```

Enlace a intake_confirmation_test:

https://github.com/vitaHealth-UPC/mobile-cross-platform/blob/main/test/intake_execution/intake_confirmation_test.dart

Enlace a ReportUnconfirmedIntakeCommandHandlerTest:

https://github.com/vitaHealth-UPC/web-services/blob/main/src/test/java/com/vitahealth/tata/intakeexecution/application/internal/commandservices/ReportUnconfirmedIntakeCommandHandlerTest.java

**Pruebas de regresión recientes**

| Prueba | Alcance | Comportamiento |
| --- | --- | --- |
| adult_access_code_test | Vínculo de cuidado | Códigos de acceso sin caracteres ambiguos, ingreso del adulto mayor con y sin PIN, fin del vínculo, segundo cuidador y eliminación de la cuenta. |
| InventoryTest y RegimenFrequencyTest | Inventario y tratamientos | Corrección única del último ingreso antes de la primera toma y horarios derivados de la frecuencia «Cada N horas». |
| login_screen_test y widget_test | Acceso | Mostrar y ocultar contraseña; retorno a bienvenida; conservación del formulario. |
| backend_readiness_test | Transversal | Sondeos de salud concurrentes, presupuesto temporal, inactividad y no repetición de escrituras. |
| AutomaticUnconfirmedIntakeIntegrationTest | TS-05 | Base de pruebas aislada; una toma reportada y omisión definitiva sin duplicados. |

**Testing Commits**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| `vitaHealth-UPC/web-services` | `main` | [`4bc1c69`](https://github.com/vitaHealth-UPC/web-services/commit/4bc1c69690374e3f8ff0971f995d646e1a4048a9) | `fix(ts-05): ignore delayed unconfirmed events after intake confirmation` | - | 10/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`8c128e8`](https://github.com/vitaHealth-UPC/web-services/commit/8c128e89150b5504a1d5fd009dd4c137c4d52d4a) | `fix(ts-05): lock scheduler candidates before reporting unresolved intakes` | - | 11/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`e3fab7e`](https://github.com/vitaHealth-UPC/web-services/commit/e3fab7e1635a207df1b591dc8b56a10501c439f8) | `release: consolidate verified APMO backend contracts and security` | - | 26/10/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`a3a8a7c`](https://github.com/vitaHealth-UPC/web-services/commit/a3a8a7c7401203419d77c72028a5cde37bd4113b) | `fix: minor changes` | - | 23/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`4ff897a`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/4ff897a112169c3b43cd2cfcb960c1479fa5be37) | `feat: add weekly intake agenda and touch confirmation` | - | 03/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`6ddcfe7`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/6ddcfe70a0b54ac2f75dc3a4d71330aba09f7e85) | `test(treatment): verify registration through activation routes` | - | 18/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`a5ba449`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/a5ba4491ff93f77734a148e92936a17b58acfa03) | `test(analytics): validate no-data fidelity and period selection` | - | 22/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`7e88fc6`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/7e88fc60ca6a9b021819d874d46b995e7832bf4b) | `fix(identity): improve access navigation and password visibility` | - | 24/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`d4c0408`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/d4c0408137f587247b11af4fbb358233a3d77096) | `fix(network): prepare backend before requests after inactivity` | - | 24/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`5825e27`](https://github.com/vitaHealth-UPC/web-services/commit/5825e27cc5ff20ea85c30984e78de1d6c0386820) | `feat(care-link): end links, adult access codes, co-caregivers and account removal` | - | 25/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`03d7234`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/03d7234e6a436c26287e3e29552b220ab5139e7d) | `fix: address the first tester report` | - | 25/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`d060805`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/d060805521b6bdf5d66816913b135ec1d411ef94) | `fix: second caregiver, account removal and walkthrough usability fixes` | - | 25/11/2026 |


**Integración continua**

| Producto | Commit | Evidencia |
| --- | --- | --- |
| Web Services | `934fab2` | [Backend CI: ejecución exitosa](https://github.com/vitaHealth-UPC/web-services/actions/runs/45325629923) |
| Flutter | `8a6c78f` | [Flutter CI: ejecución exitosa](https://github.com/vitaHealth-UPC/mobile-cross-platform/actions/runs/45332012183) |
| Flutter | `0c2cb6b` | [Flutter CI: ejecución exitosa](https://github.com/vitaHealth-UPC/mobile-cross-platform/actions/runs/45333137790); validación local: 885 pruebas aprobadas. |
| Web Services | `786f8df` | [Backend CI: ejecución exitosa](https://github.com/vitaHealth-UPC/web-services/actions/runs/45650478726) |
| Flutter | `39c7226` | [Flutter CI: ejecución exitosa](https://github.com/vitaHealth-UPC/mobile-cross-platform/actions/runs/45656161236); validación local: 906 pruebas aprobadas. |

<p align="center"><img src="assets/sprint2/backend-ci.png" alt="Resultado de Backend CI sobre 934fab2" width="900"></p>

*Figura. Resultado de Backend CI sobre 934fab2.*

<p align="center"><img src="assets/sprint2/flutter-ci.png" alt="Resultado de Flutter CI sobre 0c2cb6b, Android e iOS" width="900"></p>

*Figura. Resultado de Flutter CI sobre 0c2cb6b, Android e iOS.*

<p align="center"><img src="assets/sprint2/backend-ci-786f8df.png" alt="Resultado de Backend CI sobre 786f8df" width="900"></p>

*Figura. Resultado de Backend CI sobre 786f8df.*

<p align="center"><img src="assets/sprint2/flutter-ci-39c7226.png" alt="Resultado de Flutter CI sobre 39c7226, Android e iOS" width="900"></p>

*Figura. Resultado de Flutter CI sobre 39c7226, Android e iOS.*

#### 4.2.2.6. Execution Evidence for Sprint Review

**Mobile Application: Flutter**

Las siguientes capturas muestran los recorridos de acceso, registro, agenda, seguimiento familiar, tratamientos y accesibilidad de Flutter, ejecutados mediante pruebas de widgets con datos de prueba.

<p align="center">
  <img src="assets/sprint2/flutter-access.png" alt="Inicio de sesión con contraseña oculta y visible, y registro del familiar en Flutter" width="960">
</p>

*Figura. Inicio de sesión con contraseña oculta y visible, y registro del familiar en Flutter.*

<p align="center">
  <img src="assets/sprint2/flutter-followup.png" alt="Agenda semanal de tomas, resumen familiar y detalle de una alerta en Flutter" width="960">
</p>

*Figura. Agenda semanal de tomas, resumen familiar y detalle de una alerta en Flutter.*

<p align="center">
  <img src="assets/sprint2/flutter-treatment.png" alt="Registro de medicamento, preferencias de accesibilidad e historial de adherencia en Flutter" width="960">
</p>

*Figura. Registro de medicamento, preferencias de accesibilidad e historial de adherencia en Flutter.*

**Video de ejecución en Android nativa**

El video presenta el recorrido por la aplicación Android nativa (Kotlin) conectada a los Web Services en Render. Muestra el seguimiento de familiares, el registro de medicamentos y tratamientos con horarios y recordatorios, el acceso del adulto mayor con código y PIN, la confirmación por voz, la agenda semanal, las alertas y el resumen familiar. La grabación de Flutter se presenta en la sección 4.2.3.6.

<p align="center">
  <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQC--Tje4r_1TZOlDkHgd0rlAWqwijhKHMg_A8mfEWLyf8s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=LRx9mR">
    <img src="assets/sprint2/video-ejecucion-android.png" alt="Video de ejecución del Sprint 2 en la aplicación Android nativa" width="320">
  </a>
</p>

*Figura. Demostración de Tata en Android nativa, Sprint 2.*

Enlace a video en OneDrive: [Demostración de Android nativa](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQC--Tje4r_1TZOlDkHgd0rlAWqwijhKHMg_A8mfEWLyf8s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=LRx9mR)

Duración: `4:15`.

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

El Sprint 2 amplía la documentación OpenAPI de 64 a 81 operaciones (17 adicionales). La consulta del documento público del 24/11/2026 confirma las 81 operaciones. Las 17 operaciones añadidas complementan los contratos de la sección 4.2.1.7. Las nuevas pertenecen a los Bounded Contexts Identity & Subscription (inicio de sesión social, recuperación de contraseña y dispositivos push), Care Link (edición del adulto mayor, contacto de emergencia y retiro del consentimiento), Treatment Management (reactivación de medicamentos y medicamentos del adulto mayor), Family Monitoring (línea de tiempo de alertas y notas de rutina), Adherence Analytics (resumen por tratamiento) y Accessibility & Preferences (tema oscuro y política de notificación). Las operaciones protegidas requieren `Authorization: Bearer <token>`; las operaciones públicas se indican en la tabla. Los ejemplos de respuesta proceden de la ejecución local documentada por el equipo con datos de demostración. Tres ejemplos ilustran únicamente la estructura de respuesta: el inicio de sesión social (necesita un token válido de Firebase), el restablecimiento de contraseña (necesita el código que llega por correo) y la línea de tiempo de una alerta (la cuenta demo no tiene alertas). El resumen de adherencia por tratamiento devuelve `204` porque la cuenta demo aún no tiene tomas pasadas.

Entre el 24/11/2026 y el 25/11/2026 se publicaron diez operaciones más, con lo que el documento público reúne 91 operaciones. Se detallan en la tabla **Operaciones añadidas al cierre del Sprint**.

Repositorio de Web Services: https://github.com/vitaHealth-UPC/web-services

Documentación desplegada: https://web-services-yzxl.onrender.com/swagger-ui/index.html

**Identity & Subscription**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/social-sessions` | Iniciar sesión con una cuenta social (Google), verificando el token de Firebase | POST | `POST /api/v1/social-sessions` | Body: `firebaseIdToken` (token de identidad que entrega Firebase Authentication). | `200` `{"accountId":"d3a10000-0000-4000-8000-000000000001","accessToken":"<jwt>","expiresAt":"2026-11-11T18:06:22Z"}` | Endpoint público. Verifica la firma del token con Firebase y devuelve una sesión de cuidador igual a la del inicio de sesión con contraseña. `400` si falta el token; `503 SOCIAL_PROVIDER_UNAVAILABLE` si el proveedor no está configurado o no responde (respuesta real al probar con un token de prueba). El ejemplo `200` lo armamos con la estructura real, porque requiere un token válido de Firebase. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Identity & Subscription |
| `/api/v1/me/social-identities` | Vincular una cuenta social a la cuenta del cuidador autenticado | PUT | `PUT /api/v1/me/social-identities` | Body: `firebaseIdToken`. | `204` Sin cuerpo | Asocia la identidad de Firebase a la cuenta de la sesión; después el cuidador puede entrar con `POST /api/v1/social-sessions`. Solo acepta sesiones de cuidador. `503 SOCIAL_PROVIDER_UNAVAILABLE` si el proveedor no está disponible (respuesta real al probar con un token de prueba). El `204` es la respuesta de éxito definida en el controlador. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Identity & Subscription |
| `/api/v1/password-recovery-requests` | Solicitar la recuperación de la contraseña | POST | `POST /api/v1/password-recovery-requests` | Body: `email`. | `202` Sin cuerpo | Endpoint público. Responde `202` exista o no la cuenta, para no revelar qué correos están registrados; si existe, genera un código de recuperación de un solo uso. `400` si el correo no tiene formato válido. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Identity & Subscription |
| `/api/v1/password-recoveries` | Restablecer la contraseña con el código de recuperación | POST | `POST /api/v1/password-recoveries` | Body: `email`, `code`, `newPassword` (hasta 72 caracteres). | `204` Sin cuerpo | Endpoint público. Cambia la contraseña y consume el código. `400 INVALID_RECOVERY_CODE` si el código es incorrecto, venció o ya se usó (respuesta real: `{"detail":"The recovery code is invalid or is no longer available.","instance":"/api/v1/password-recoveries","status":400,"title":"INVALID_RECOVERY_CODE"}`). El ejemplo `204` lo armamos con la respuesta de éxito del controlador, porque el código real llega por correo. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Identity & Subscription |
| `/api/v1/push-devices/{installationId}` | Registrar o rotar el token FCM del dispositivo | PUT | `PUT /api/v1/push-devices/{installationId}` | Path: `installationId` (UUID que crea la instalación).<br>Body: `token` (token FCM actual). | `200` `{"installationId":"6d3f1c52-9a7e-4b1d-8f20-3c5e7a91b4d6","updatedAt":"2026-11-11T06:06:23.060719Z"}` | La propiedad se deriva de la sesión; el token del dispositivo no se devuelve. Repetir el mismo token conserva `updatedAt`. `409` si el token ya pertenece a otra instalación; `401` sin sesión válida. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Identity & Subscription |
| `/api/v1/push-devices/{installationId}` | Eliminar el registro del dispositivo | DELETE | `DELETE /api/v1/push-devices/{installationId}` | Path: `installationId`. | `204` Sin cuerpo | Quita el dispositivo de la sesión que lo registró; repetir la llamada también responde `204`. `403` si lo intenta otra sesión. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Identity & Subscription |

**Care Link**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/older-adults/{olderAdultId}` | Editar el nombre y la fecha de nacimiento del adulto mayor | PUT | `PUT /api/v1/older-adults/{olderAdultId}` | Path: `olderAdultId`.<br>Body: `fullName`, `birthDate` (`AAAA-MM-DD`). | `200` `{"id":"d3a10000-0000-4000-8000-000000000002","registeredByCaregiverId":"d3a10000-0000-4000-8000-000000000001","fullName":"Rosa Vargas Quispe","birthDate":"1948-05-12","emergencyContactName":"Diego Vargas","emergencyContactRelationship":"Son","emergencyContactPhone":"999888777","createdAt":"2026-11-11T06:06:16.200916Z"}` | Devuelve el perfil actualizado. `400` si falta el nombre o la fecha. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · older-adults-controller |
| `/api/v1/older-adults/{olderAdultId}/emergency-contact` | Actualizar el contacto de emergencia del adulto mayor | PUT | `PUT /api/v1/older-adults/{olderAdultId}/emergency-contact` | Path: `olderAdultId`.<br>Body: `fullName`, `relationship`, `phone`. | `200` `{"id":"d3a10000-0000-4000-8000-000000000002","registeredByCaregiverId":"d3a10000-0000-4000-8000-000000000001","fullName":"Rosa Vargas Quispe","birthDate":"1948-05-12","emergencyContactName":"Diego Vargas","emergencyContactRelationship":"Hijo","emergencyContactPhone":"999888777","createdAt":"2026-11-11T06:06:16.200916Z"}` | Devuelve el perfil con el contacto nuevo. Guardar un contacto no concede acceso de cuidado. `400` si falta algún dato. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · older-adults-controller |
| `/api/v1/care-links/{careLinkId}/consent` | Retirar el consentimiento de un vínculo de cuidado | DELETE | `DELETE /api/v1/care-links/{careLinkId}/consent` | Path: `careLinkId`. | `204` Sin cuerpo | Lo ejecuta el adulto mayor con su propia sesión: el actor sale de la credencial, no del cuerpo. El vínculo deja de estar activo y se revocan las credenciales ligadas a él. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links-controller |

**Treatment Management**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/medications/{medicationId}/reactivation` | Reactivar un medicamento (US-04) | POST | `POST /api/v1/medications/{medicationId}/reactivation?caregiverId={caregiverId}` | Path: `medicationId`.<br>Query: `caregiverId`. | `200` `{"id":"8f6e4da9-ea94-4690-a8c4-36818c596079","olderAdultId":"d3a10000-0000-4000-8000-000000000002","name":"Losartán","presentation":"50 mg, tableta","active":true}` | El medicamento vuelve a `active: true`. No reanuda los tratamientos que se pausaron al desactivarlo: hay que reanudarlos con `POST /api/v1/treatments/{treatmentId}/resume`. 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Medications |
| `/api/v1/me/medications` | Consultar mis medicamentos con sus tratamientos (adulto mayor) | GET | `GET /api/v1/me/medications` | Sin parámetros: el adulto mayor sale de la sesión con PIN. | `200` `[{"medication":{"id":"8f6e4da9-ea94-4690-a8c4-36818c596079","olderAdultId":"d3a10000-0000-4000-8000-000000000002","name":"Losartán","presentation":"50 mg, tableta","active":true},"treatments":[]}]` | Devuelve cada medicamento con la lista de sus tratamientos (`treatments` vacía si todavía no tiene). Ningún parámetro permite elegir a otro adulto mayor. `401` sin sesión. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Medications |

**Family Monitoring**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/older-adults/{olderAdultId}/alerts/{alertId}/timeline` | Consultar la línea de tiempo registrada de una alerta (US-27) | GET | `GET /api/v1/older-adults/{olderAdultId}/alerts/{alertId}/timeline?caregiverId={caregiverId}` | Path: `olderAdultId`, `alertId` (numérico).<br>Query: `caregiverId`. | `200` `[{"type":"INTAKE_SCHEDULED","occurredAt":"2026-11-11T13:00:00Z"},{"type":"ALERT_GENERATED","occurredAt":"2026-11-11T13:20:00Z"}]` | Devuelve solo los instantes que quedaron guardados: `INTAKE_SCHEDULED`, `ALERT_GENERATED` y, si se cerró, `ALERT_CLOSED`; no estima si la notificación llegó. El ejemplo `200` lo armamos con la estructura real, porque la cuenta demo no tiene alertas. Con un `alertId` que no existe responde `404 NOT_FOUND` (respuesta real) y sin sesión `401 AUTHENTICATION_REQUIRED`; 403 si el cuidador no tiene un vínculo de cuidado activo con el adulto mayor. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Alerts |
| `/api/v1/me/notes` | Agregar una nota de rutina privada (adulto mayor) | POST | `POST /api/v1/me/notes` | Body: `title` (hasta 100), `text` (hasta 1000), `category` (`MEDICATION` o `ROUTINE`). | `201` `{"id":1,"title":"Control de presión","text":"Medir la presión antes del desayuno","category":"ROUTINE","recordedAt":"2026-11-11T06:06:23.293304Z"}` | Guarda la nota a nombre del adulto mayor de la sesión. Son notas distintas de las de seguimiento del cuidador. `400` si falta un dato o la categoría no es válida. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Personal Notes |
| `/api/v1/me/notes` | Listar mis notas de rutina | GET | `GET /api/v1/me/notes` | Sin parámetros. | `200` `[{"id":1,"title":"Control de presión","text":"Medir la presión antes del desayuno","category":"ROUTINE","recordedAt":"2026-11-11T06:06:23.293304Z"}]` | Devuelve las notas del adulto mayor autenticado; lista vacía si no tiene. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Personal Notes |

**Adherence Analytics**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/older-adults/{olderAdultId}/adherence/treatments/{treatmentId}/summary` | Consultar el resumen de adherencia de un tratamiento | GET | `GET /api/v1/older-adults/{olderAdultId}/adherence/treatments/{treatmentId}/summary?days={days}&zone={zone}` | Path: `olderAdultId`, `treatmentId`.<br>Query: `days` (opcional, 7 por defecto), `zone` (opcional, `America/Lima` por defecto). | `204` Sin cuerpo | Devuelve el mismo resumen de `/adherence/summary` (porcentajes, tendencia, tomas recientes y patrón), pero solo con las tomas de ese tratamiento. `204` si todavía no hay tomas definitivas, como en la cuenta demo; `400` si el período o la zona son inválidos. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Adherence Analytics |

**Accessibility & Preferences**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/users/{userId}/preferences/dark-theme` | Activar o desactivar el tema oscuro | PUT | `PUT /api/v1/users/{userId}/preferences/dark-theme` | Path: `userId`.<br>Body: `enabled` (booleano). | `200` `{"userId":"d3a10000-0000-4000-8000-000000000002","textSize":"MEDIUM","highContrast":false,"reducedMotion":false,"readingAssistance":false,"voiceConfirmationEnabled":true,"quietHours":null,"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false},{"type":"CALL","enabled":false}],"notificationPolicy":{"reminderMinutes":10,"pendingAlertMinutes":20,"omittedAlertMinutes":120,"escalationMinutes":180,"dailySummaryTime":"20:00:00"},"emergencyContacts":[],"darkTheme":true}` | Devuelve las preferencias completas, ahora con `darkTheme`, la política de notificación y los contactos de emergencia. El cambio se conserva para las próximas sesiones. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Accessibility |
| `/api/v1/users/{userId}/notification-preferences/policy` | Reemplazar los tiempos de aviso y los contactos de emergencia (US-39) | PUT | `PUT /api/v1/users/{userId}/notification-preferences/policy` | Path: `userId`.<br>Body: `policy` (`reminderMinutes`, `pendingAlertMinutes`, `omittedAlertMinutes`, `escalationMinutes`, enteros desde 1; `dailySummaryTime` opcional, `HH:mm`) y `contacts` (lista de `name` y `phone`). | `200` `{"userId":"d3a10000-0000-4000-8000-000000000002","textSize":"MEDIUM","highContrast":false,"reducedMotion":false,"readingAssistance":false,"voiceConfirmationEnabled":true,"quietHours":null,"notificationChannels":[{"type":"PUSH","enabled":true},{"type":"SMS","enabled":false},{"type":"EMAIL","enabled":false},{"type":"CALL","enabled":false}],"notificationPolicy":{"reminderMinutes":10,"pendingAlertMinutes":20,"omittedAlertMinutes":120,"escalationMinutes":180,"dailySummaryTime":"20:00:00"},"emergencyContacts":[{"name":"Diego Vargas","phone":"999888777"}],"darkTheme":true}` | Guarda la política sin tocar las horas de silencio, los canales ni la dosis. Los retrasos deben crecer del recordatorio a la escalación y se miden desde la toma programada; un `dailySummaryTime` nulo desactiva el resumen. `400` si los tiempos o los contactos no son válidos. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Notification Preferences |

**Operaciones añadidas al cierre del Sprint**

| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Ejemplo de response | Explicación del response | Documentación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `/api/v1/medications/{medicationId}` | Eliminar un medicamento del catálogo | DELETE | `DELETE /api/v1/medications/{medicationId}?caregiverId={caregiverId}` | Path: `medicationId`.<br>Query: `caregiverId`. | `204` Sin cuerpo | Retira el medicamento del catálogo del familiar y conserva el historial clínico de sus tomas. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Medications |
| `/api/v1/inventories/{medicationId}/batches/{batchId}` | Corregir el último ingreso de inventario | PUT | `PUT /api/v1/inventories/{medicationId}/batches/{batchId}` | Path: `medicationId`, `batchId`.<br>Body: `quantity` (positivo), `lot` (opcional), `replenishmentThreshold` (solo para el stock inicial). | `200` Inventario con `latestReceiptCorrectable:false` y `recentConsumptions` | Se permite una sola corrección y antes de que se registre una toma; si no, `409 RECEIPT_NOT_CORRECTABLE`. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · Inventory |
| `/api/v1/care-links/{careLinkId}` | Terminar un vínculo de cuidado (el familiar deja de cuidar) | DELETE | `DELETE /api/v1/care-links/{careLinkId}?caregiverId={caregiverId}` | Path: `careLinkId`.<br>Query: `caregiverId`. | `204` Sin cuerpo | Termina solo el vínculo de ese familiar; los demás cuidadores conservan el suyo. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links |
| `/api/v1/care-links/{careLinkId}/access-codes` | Generar un código de acceso para el adulto mayor | POST | `POST /api/v1/care-links/{careLinkId}/access-codes` | Path: `careLinkId`.<br>Body: `caregiverId`. | `201` `{"careLinkId":"c1a20000-0000-4000-8000-000000000010","code":"K7PM-Q2XD","expiresAt":"2026-11-26T15:00:00Z"}` | Código de un solo uso, válido 24 horas y sin caracteres que se confundan, para volver a entrar tras cambiar de celular o cerrar sesión. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links |
| `/api/v1/care-links/access-code-redemptions` | Ingresar con el código de acceso | POST | `POST /api/v1/care-links/access-code-redemptions` | Body: `code`. | `200` `{"careLinkId":"c1a20000-0000-4000-8000-000000000010","olderAdultId":"d3a10000-0000-4000-8000-000000000002","olderAdultName":"Rosa Vargas","pinRegistered":true,"accessToken":null,"expiresAt":null}` | Endpoint público. Si el adulto mayor ya tiene PIN, solo se identifica y luego ingresa con su PIN; si no, recibe una sesión para crearlo. `410` si el código venció o ya se usó. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links |
| `/api/v1/care-links/{careLinkId}/caregiver-invitations` | Invitar a otro cuidador | POST | `POST /api/v1/care-links/{careLinkId}/caregiver-invitations` | Path: `careLinkId`.<br>Body: `caregiverId`. | `201` `{"careLinkId":"c1a20000-0000-4000-8000-000000000010","code":"M4TR-8KZP","expiresAt":"2026-11-26T15:05:00Z"}` | Código de un solo uso que el familiar comparte con el otro cuidador. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links |
| `/api/v1/care-links/caregiver-joins` | Unirse como cuidador con una invitación | POST | `POST /api/v1/care-links/caregiver-joins` | Body: `caregiverId`, `code`. | `201` Vínculo en estado `AWAITING_CONSENT` | El nuevo vínculo queda en espera hasta que el adulto mayor lo acepte. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links |
| `/api/v1/care-links/caregiver-requests` | Consultar solicitudes de otros cuidadores | GET | `GET /api/v1/care-links/caregiver-requests` | Sin parámetros: el adulto mayor sale de la sesión. | `200` `[{"careLinkId":"c1a20000-0000-4000-8000-000000000011","caregiverId":"d3a10000-0000-4000-8000-000000000003","caregiverName":"Diego Vargas","requestedAt":"2026-11-25T15:10:00Z"}]` | Lista vacía si no hay solicitudes pendientes. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links |
| `/api/v1/care-links/caregiver-requests/{requestId}/decision` | Aceptar o rechazar a otro cuidador | POST | `POST /api/v1/care-links/caregiver-requests/{requestId}/decision` | Path: `requestId`.<br>Body: `accepted` (booleano). | `200` Vínculo confirmado o rechazado | Solo el adulto mayor del vínculo puede decidir. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links |
| `/api/v1/care-links/adult-account` | Eliminar la cuenta del adulto mayor | DELETE | `DELETE /api/v1/care-links/adult-account` | Sin parámetros: el adulto mayor sale de la sesión. | `204` Sin cuerpo | Termina todos sus vínculos, revoca sus sesiones y borra su PIN; el historial se conserva solo para auditoría. | https://web-services-yzxl.onrender.com/swagger-ui/index.html · care-links |

**Capturas de la documentación**

<p align="center"><img src="assets/sprint2/swagger-closing-ops.png" alt="Swagger UI desplegado en Render: operaciones añadidas al cierre del Sprint" width="960"></p>

*Figura. Swagger UI desplegado en Render: operaciones añadidas al cierre del Sprint.*

![Swagger UI: operaciones nuevas de Identity & Subscription.](assets/services-documentation/s2-swagger-identity-subscription.png)

*Figura 25. Swagger UI: operaciones nuevas de Identity & Subscription (sesión social, recuperación de contraseña y dispositivos push).*

![Swagger UI: operaciones nuevas de Care Link.](assets/services-documentation/s2-swagger-care-link.png)

*Figura 26. Swagger UI: operaciones nuevas de Care Link.*

![Swagger UI: operaciones nuevas de Treatment Management.](assets/services-documentation/s2-swagger-medications.png)

*Figura 27. Swagger UI: operaciones nuevas de Medications (reactivación y `/me/medications`).*

![Swagger UI: operaciones nuevas de Family Monitoring.](assets/services-documentation/s2-swagger-family-monitoring.png)

*Figura 28. Swagger UI: operaciones nuevas de Family Monitoring (línea de tiempo y notas de rutina).*

![Swagger UI: operaciones nuevas de Adherence Analytics y Accessibility.](assets/services-documentation/s2-swagger-analytics-accessibility.png)

*Figura 29. Swagger UI: resumen de adherencia por tratamiento, tema oscuro y política de notificación.*

**Commits de documentación del Sprint**

Estos son los commits de `develop` que agregan o cambian las operaciones documentadas con OpenAPI en este Sprint.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| `vitaHealth-UPC/web-services` | `feature/ts-06-push-notification-integration` | [`8a4b0b7`](https://github.com/vitaHealth-UPC/web-services/commit/8a4b0b7) | `feat(ts-06): persist notification policy and emergency contacts` | - | 11/10/2026 |
| `vitaHealth-UPC/web-services` | `fix/backend-architecture` | [`e3fab7e`](https://github.com/vitaHealth-UPC/web-services/commit/e3fab7e) | `release: consolidate verified APMO backend contracts and security` | Includes dark theme persistence, alert timeline, medication reactivation, treatment consistency, adherence context, API contract integration and regression coverage. | 22/10/2026 |
| `vitaHealth-UPC/web-services` | `fix/backend-architecture` | [`0e24649`](https://github.com/vitaHealth-UPC/web-services/commit/0e24649) | `fix: minor changes` | Agrega los controladores de dispositivos push y de notas personales. | 22/10/2026 |
| `vitaHealth-UPC/web-services` | `fix/backend-architecture` | [`56e9b76`](https://github.com/vitaHealth-UPC/web-services/commit/56e9b76) | `fix: minor changes` | Agrega los controladores de sesión social y de recuperación de contraseña. | 27/10/2026 |
| `vitaHealth-UPC/web-services` | `fix/backend-architecture` | [`f10227d`](https://github.com/vitaHealth-UPC/web-services/commit/f10227d391d3fac71685e59e2f6a83d2f8f2e9fa) | `feat(treatment): delete medications while retaining clinical history` | Agrega la eliminación de medicamentos del catálogo. | 24/11/2026 |
| `vitaHealth-UPC/web-services` | `fix/backend-architecture` | [`cd00773`](https://github.com/vitaHealth-UPC/web-services/commit/cd007736dd2c6e2db7e661b336352570cf16afb0) | `feat(inventory): correct the newest receipt once and expose consumption history` | Agrega la corrección del último ingreso de inventario. | 25/11/2026 |
| `vitaHealth-UPC/web-services` | `fix/backend-architecture` | [`5825e27`](https://github.com/vitaHealth-UPC/web-services/commit/5825e27cc5ff20ea85c30984e78de1d6c0386820) | `feat(care-link): end links, adult access codes, co-caregivers and account removal` | Agrega el fin del vínculo, los códigos de acceso, el segundo cuidador y la eliminación de la cuenta. | 25/11/2026 |




[Documento OpenAPI público](https://web-services-yzxl.onrender.com/v3/api-docs). El 25/11/2026 el documento publicado reunía 91 operaciones.

**Consulta pública de muestra**

La solicitud GET /api/v1/plans del 24/11/2026 devolvió HTTP 200 y el catálogo de planes ESSENTIAL y FAMILY, con precio mensual, moneda PEN y capacidades asociadas. La siguiente captura corresponde a la respuesta JSON del servidor público.

<p align="center"><img src="assets/sprint2/api-plans.png" alt="Respuesta del endpoint público GET /api/v1/plans" width="900"></p>

*Figura. Respuesta del endpoint público GET /api/v1/plans.*

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

En este Sprint no cambió la infraestructura: seguimos con GitHub Pages para el Landing Page, Render para los Web Services y Neon para la base de datos PostgreSQL, que configuramos en la sección 4.1.4 y desplegamos en el Sprint 1. Lo nuevo es que pasamos el backend a la rama `main` (release `v2.0.0`) y lo redesplegamos en Render con las 17 operaciones nuevas (sección 4.2.2.7) y las variables de entorno que esa versión exige. La aplicación multiplataforma se integra en main con la versión 1.0.0.

| Producto | Plataforma | Configuración / evidencia | URL |
| --- | --- | --- | --- |
| Landing Page | GitHub Pages (GitHub Actions) | Publicado desde el Sprint 1. | https://vitahealth-upc.github.io/landing-page/ |
| Web Services | Render (Web Service con Docker, plan Free; rama `main`) | Despliegue automático de `786f8df` (tag `v1.1.0`) el 25/11/2026, en estado *Live*. El contrato público incluye 91 operaciones. | https://web-services-yzxl.onrender.com |
| Base de datos | Neon (PostgreSQL, proyecto TATA, branch `production`, base `tata`) | Sin cambios de infraestructura. Las tablas y columnas nuevas se crean al arrancar con `spring.jpa.hibernate.ddl-auto=update`. | (conexión privada) |
| Aplicación Flutter | GitHub Actions (`flutter-ci.yml`) | Tag `v1.0.0` sobre `39c7226`; 906 pruebas locales aprobadas. | https://github.com/vitaHealth-UPC/mobile-cross-platform |

**Landing Page**

<p align="center">
  <img src="assets/sprint2/landing-live.png" alt="Landing Page desplegada en GitHub Pages, consultada el 24/11/2026" width="960">
</p>

*Figura. Landing Page desplegada en GitHub Pages, consultada el 24/11/2026.*

**Web Services: redespliegue en Render**

El backend desplegado en el Sprint 1 tenía 64 operaciones. Para publicar las 81 de este Sprint, integramos el trabajo a `main` (commit `9f6fd73`, etiqueta `v2.0.0`, 11 de noviembre de 2026) y el servicio de Render pasó a desplegar esa rama. Render construye la imagen Docker del repositorio `vitaHealth-UPC/web-services`: el `Dockerfile` compila con Maven y Temurin 26 y ejecuta el JAR con el perfil `prod`. Además de las variables del Sprint 1 (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` y `TATA_DEMO_SEED`), esta versión exige estas, que se cargan solo como variables de entorno de Render y no quedan en el repositorio:

| Variable | Para qué sirve |
| --- | --- |
| `TATA_JWT_SECRET_BASE64` | Clave de 32 bytes en Base64 con la que se firman las sesiones. Sin ella el backend no arranca; si cambia, las sesiones anteriores dejan de valer. |
| `TATA_EMAIL_ENCRYPTION_ACTIVE_KEY_ID` y `TATA_EMAIL_ENCRYPTION_KEYS_<ID>` | Identificador de la clave activa y clave AES de 32 bytes en Base64 con la que se cifra la solicitud de verificación del correo. El arranque rechaza una clave ausente o inválida. |
| `TATA_FIREBASE_PROJECT_ID` | Proyecto de Firebase (`tata-vitahealth`) contra el que se verifica el token del inicio de sesión social. Sin él, `POST /api/v1/social-sessions` responde `503 SOCIAL_PROVIDER_UNAVAILABLE`. |
| `TATA_GOOGLE_SPEECH_ENABLED` | Activa el reconocimiento de voz de Google Cloud en la confirmación por voz (valor por defecto `false`). |
| `TATA_RESEND_API_KEY` y `TATA_RESEND_SENDER` | Credenciales del proveedor de correo Resend para enviar los códigos de verificación y de recuperación. |

Al guardar las variables nuevas, Render lanzó el despliegue (*Trigger: Environment updated by you*) sobre el commit `9f6fd73`. Terminó con *Deploy succeeded* en 23 segundos, el 12 de noviembre de 2026 a las 12:35 a. m. (GMT-5), y el servicio quedó en estado *Live* en https://web-services-yzxl.onrender.com. Hibernate utiliza actualización de esquema para incorporar las tablas y columnas nuevas (dispositivos push, notas de rutina, tema oscuro y política de notificación). Como el plan Free suspende la instancia cuando no recibe tráfico, la primera petición después de un rato puede tardar en responder.

![Render: despliegue exitoso del commit 9f6fd73 y servicio en estado Live.](assets/redeploy.jpeg)

*Figura 13. Render: despliegue exitoso del commit `9f6fd73` (release `v2.0.0`) y servicio en estado Live.*

El 25/11/2026, Render inició el despliegue automático del commit `786f8df` a las 11:01:39 a. m. (GMT-5). El proceso duró 5 minutos y 6 segundos y el panel registró el servicio en estado *Deploy succeeded | Live*.

<p align="center"><img src="assets/sprint2/render-live-786f8df.png" alt="Panel de Render con Auto-Deploy del commit 786f8df, duración de 5 minutos y 6 segundos y estado Live" width="960"></p>

*Figura. Despliegue automático del backend Tata en Render, commit `786f8df`.*

**Commits de despliegue del Sprint**

Estos son los commits que cambian lo que se construye y se despliega en este Sprint: el release del backend que se publica en Render y el flujo de integración continua de la aplicación Flutter.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| `vitaHealth-UPC/web-services` | `main` | [`9f6fd73`](https://github.com/vitaHealth-UPC/web-services/commit/9f6fd73) | `merge: minor changes` | Integra el backend del Sprint 2 a `main` (etiqueta `v2.0.0`), la rama que despliega Render. | 11/11/2026 |
| `vitaHealth-UPC/web-services` | `main` | [`786f8df`](https://github.com/vitaHealth-UPC/web-services/commit/786f8df5f82e23e7b17b672a58f25340a6a3bf74) | `merge: integrate tester report corrections` | Integra las correcciones del reporte del tester a `main` (etiqueta `v1.1.0`), que Render redespliega. | 25/11/2026 |
| `vitaHealth-UPC/mobile-cross-platform` | `main` | [`ed44709`](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/ed44709) | `chore: initialize Flutter scaffold` | Incluye el flujo `flutter-ci.yml`. | 27/10/2026 |




**Versiones integradas al 25/11/2026**

| Producto | Revisión publicada | Evidencia |
| --- | --- | --- |
| Web Services | `786f8df` | [Backend CI](https://github.com/vitaHealth-UPC/web-services/actions/runs/45650478726), [Tag v1.1.0](https://github.com/vitaHealth-UPC/web-services/tree/v1.1.0) |
| Flutter | `39c7226` | [Flutter CI](https://github.com/vitaHealth-UPC/mobile-cross-platform/actions/runs/45656161236), [Tag v1.0.0](https://github.com/vitaHealth-UPC/mobile-cross-platform/tree/v1.0.0) |

El 25/11/2026 el servicio público respondió con 91 operaciones documentadas. Flutter prepara el backend mediante una comprobación de salud al inicio y tras diez minutos sin contacto, con un presupuesto de 120 segundos; las operaciones mantienen 30 segundos de timeout y las escrituras no se repiten automáticamente.

#### 4.2.2.9. Team Collaboration Insights during Sprint

<p align="center">
  <img src="assets/sprint2/flutter-collaboration.png" alt="Contribuciones semanales en main de mobile-cross-platform, según GitHub Insights (últimos tres meses)" width="960">
</p>

*Figura. Contribuciones semanales en main de mobile-cross-platform, según GitHub Insights (últimos tres meses).*

La actividad de Flutter se concentra entre finales de octubre y noviembre. Leonardo trabajó en la confirmación de tomas, recordatorios y persistencia; Sofía en adherencia y navegación accesible; Eduardo en tratamientos, accesibilidad y seguimiento familiar. David integró la arquitectura, los contratos REST y las correcciones transversales.

| Integrante (autor Git) | Commits en main |
| --- | --- |
| David Joel Morales Venegas | 55 |
| u202415820 | 36 |
| u20241a195-cmd | 16 |
| Eduardo | 10 |
| **Total** | **117** |

*Fuente: historial Git de mobile-cross-platform, 10/10/2026–25/11/2026, sin commits de merge.*

Enlace a colaboración de mobile-cross-platform:

https://github.com/vitaHealth-UPC/mobile-cross-platform/graphs/contributors

Enlace al historial de commits:

https://github.com/vitaHealth-UPC/mobile-cross-platform/commits/main/

### 4.2.3. Sprint 3

#### 4.2.3.1. Sprint Planning 3

El Sprint 3 se centra en adherencia, seguimiento de alertas, accesibilidad y preparación de la versión de entrega.

| Campo | Detalle |
| --- | --- |
| Fecha | 26/11/2026 |
| Hora y modalidad | 19:00, hora de Perú, vía reunión virtual |
| Integrantes convocados | Eder Quispe, Sofía Diaz, David Morales, Leonardo Cabrera, Joaquín Alfaro y Eduardo Velasquez |
| Insumos | Product Backlog, revisión del Sprint 2 y observaciones del tester |
| Capacidad planificada | 41 Story Points, equivalentes a 82 horas estimadas con el criterio de planificación del Sprint 2 |
| Velocidad efectiva | 41 Story Points (11 historias aceptadas) |

#### 4.2.3.2. Aspect Leaders and Collaborators

| Aspecto | Responsable propuesto | Colaboración propuesta |
| --- | --- | --- |
| Adherencia y visualización | Sofía Diaz | David Morales |
| Alertas, accesibilidad y preferencias | Eduardo Velasquez | Sofía Diaz y David Morales |
| Ejecución móvil y sincronización | Leonardo Cabrera | David Morales |
| Integración, API y distribución | David Morales | Eduardo Velasquez y Eder Quispe |
| Informe y evidencias de validación | Joaquín Alfaro | Eder Quispe y el equipo |

#### 4.2.3.3. Sprint Backlog 3

| Historia | Tarea del Sprint | Responsable previsto | SP | Evidencia de implementación |
| --- | --- | --- | ---: | --- |
| US-08 | Mostrar el resumen semanal en el perfil familiar | Sofía Diaz | 3 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/911a8a2) |
| US-09 | Mostrar el patrón recurrente y su recomendación | Sofía Diaz | 5 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/643caf1) |
| US-32 | Consultar y mostrar el historial por periodo | Sofía Diaz | 3 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/9f4fd4e) |
| US-33 | Distinguir tomas tardías y omitidas en el historial | Sofía Diaz | 3 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/341810e) |
| US-34 | Presentar recomendaciones asociadas a patrones | Sofía Diaz | 5 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/643caf1) |
| US-31 | Actualizar el seguimiento desde el detalle de alertas | Eduardo Velasquez | 3 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/efc6d20) |
| US-28 | Consultar y guardar preferencias de notificación | Eduardo Velasquez | 3 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) |
| US-38 | Activar la ayuda de lectura desde accesibilidad | Eduardo Velasquez | 3 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) |
| US-39 | Configurar horas de silencio y canales | Eduardo Velasquez | 3 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) |
| US-37 | Aplicar la preferencia de reducción de movimiento | Eduardo Velasquez | 2 | [Código en Flutter](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/c9533e4) |
| TS-10 | Calcular y exponer los resúmenes y patrones de adherencia | David Morales | 8 | [Código del servicio](https://github.com/vitaHealth-UPC/web-services/commit/f362d4c) |
| **Total** | | | **41** | **11 historias con referencia técnica** |

David Morales confirmó el 01/12/2026 los datos de la reunión y la aceptación de las 11 historias del Sprint 3. Las 11 tarjetas quedaron marcadas como completadas en la columna Sprint 3 de Trello.

Enlace al tablero: https://trello.com/b/wuHmMypU/apps-moviles

<p align="center"><img src="assets/sprint3/trello-sprint3-1.jpg" alt="Primer tramo de las tarjetas completadas del Sprint 3 en Trello" width="400"> <img src="assets/sprint3/trello-sprint3-2.jpg" alt="Último tramo de las tarjetas completadas del Sprint 3 en Trello" width="400"></p>

*Figura. Las 11 tarjetas del Sprint 3 marcadas como completadas en Trello.*

La matriz de la sección 4.2.2.3 reúne las referencias de las 45 historias móviles (US-01 a US-45). Las cinco historias restantes (US-46 a US-50) corresponden a la landing y abarcan la propuesta de valor, las funcionalidades, los planes, el acceso a registro o contacto y el diseño adaptable. Las tareas técnicas y los spikes se registran en el Product Backlog.

#### 4.2.3.4. Development Evidence for Sprint Review

El corte disponible de Flutter incorpora horarios editables según la receta, la entrada para vincular un familiar existente, el acceso abreviado del adulto mayor y ajustes en el historial de inventario. Se conserva la integración de ambos clientes con los servicios REST de Tata.

| Repositorio | Corte de referencia |
| --- | --- |
| Flutter | [v1.0.0, 507e930](https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/507e930d9b90afe6cad8cdfb77f9187a3a82a9aa) |
| Android | [main, d9c3946](https://github.com/vitaHealth-UPC/mobile-android/commit/d9c39460409724468b4233bfb0c739ed2cc46d79) |
| Web Services | [v1.1.0, 786f8df](https://github.com/vitaHealth-UPC/web-services/commit/786f8df5f82e23e7b17b672a58f25340a6a3bf74) |

<p align="center"><img src="assets/sprint3/flutter-integration.png" alt="Commit 507e930 en main con 46029f5 como uno de sus padres y dos comprobaciones aprobadas" width="960"></p>

*Figura. Integración de Flutter en main. GitHub muestra el commit 46029f5 como uno de los padres del merge y dos comprobaciones aprobadas.*

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

GitHub Actions completó las comprobaciones de Flutter, Android nativo y Web Services para los cortes de esta revisión.

Enlace a Flutter CI: https://github.com/vitaHealth-UPC/mobile-cross-platform/actions/runs/46071372032

Enlace a Backend CI: https://github.com/vitaHealth-UPC/web-services/actions/runs/45650478726

Enlace a Android CI: https://github.com/vitaHealth-UPC/mobile-android/actions/runs/45280457921

#### 4.2.3.6. Execution Evidence for Sprint Review

La revisión de ejecución comprende la instalación de la aplicación, la navegación de entrada y los recorridos observados durante las sesiones de validación. La tabla resume los resultados por entorno. La sección 4.3 reúne las fichas, grabaciones y observaciones de los participantes.

<p align="center"><img src="assets/sprint3/flutter-v1.0.0-507e930.png" alt="Pantalla de bienvenida de Tata Flutter v1.0.0 ejecutada en Android 15" width="320"></p>

*Figura. Bienvenida de Tata Flutter v1.0.0 en el emulador Android.*

| Entorno | Recorrido | Resultado observado |
| --- | --- | --- |
| Emulador con Android 15, APK `507e930` | Instalar e iniciar Tata | Se mostró la pantalla de bienvenida. |
| Emulador con Android 15, APK `507e930` | Abrir «Soy adulto mayor» | Se mostró el formulario para ingresar un código o pegar una invitación. |
| Emulador con Android 15, APK `507e930` | Abrir «Comenzar» | Se mostró la presentación de Tata y sus funcionalidades. |
| Teléfono físico, sesión de validación 1 | Confirmar una toma por voz | La aplicación registró la toma. El participante completó la acción con indicaciones del moderador en 17 segundos. |

**Video de ejecución en Flutter**

El video presenta el recorrido por la aplicación multiplataforma (Flutter) conectada a los Web Services en Render. Muestra la elección de plan, el inicio de sesión del cuidador, el registro y la invitación del adulto mayor con su consentimiento y PIN, el registro de medicamentos y tratamientos con aviso si no se toma, la confirmación por voz, el resumen familiar y el inventario con reposición. La grabación de Android nativa se presenta en la sección 4.2.2.6.

<p align="center">
  <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQB9BpzSry40Sr7otAG2MzNYAUtkBM64A0uPu8C9J7dYeXk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GWRHJe">
    <img src="assets/sprint3/video-ejecucion-flutter.png" alt="Video de ejecución del Sprint 3 en la aplicación Flutter" width="320">
  </a>
</p>

*Figura. Demostración de Tata en Flutter, Sprint 3.*

Enlace a video en OneDrive: [Demostración de Flutter](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQB9BpzSry40Sr7otAG2MzNYAUtkBM64A0uPu8C9J7dYeXk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GWRHJe)

Duración: `5:30`.


#### 4.2.3.7. Services Documentation Evidence for Sprint Review

El contrato OpenAPI consultado el 01/12/2026 publica 91 operaciones de acceso, vínculos, tratamientos, agenda, inventario, alertas, adherencia y preferencias.

Enlace a OpenAPI: https://web-services-yzxl.onrender.com/v3/api-docs

Enlace a Swagger: https://web-services-yzxl.onrender.com/swagger-ui/index.html

<p align="center"><img src="assets/sprint3/swagger-sprint3.png" alt="Swagger UI de Tata en Render, con operaciones de medicamentos y seguimiento familiar" width="960"></p>

*Figura. Swagger UI de Tata en Render con operaciones de medicamentos y seguimiento familiar.*

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

El 01/12/2026 la landing respondió con HTTP 200 y el endpoint `/health` del backend devolvió el estado `UP`. La [captura del panel de Render](assets/sprint2/render-live-786f8df.png) en la sección 4.2.2.8 documenta el despliegue automático de Web Services v1.1.0 (`786f8df`) que sirve de referencia para esta revisión. La versión móvil de referencia es Flutter v1.0.0.

Enlace a la landing: https://vitahealth-upc.github.io/landing-page/

<p align="center"><img src="assets/sprint3/landing-sprint3.png" alt="Página de inicio de Tata desplegada en GitHub Pages" width="960"></p>

*Figura. Landing de Tata publicada en GitHub Pages.*

Enlace a estado del backend: https://web-services-yzxl.onrender.com/health

El APK Android de Flutter v1.0.0 se distribuye mediante GitHub Releases. El paquete se generó a partir del commit `507e930`, utiliza la firma de depuración del proyecto y se instaló el 01/12/2026 en un emulador con Android 15.

Enlace a la descarga del APK: https://github.com/vitaHealth-UPC/mobile-cross-platform/releases/download/v1.0.0/tata-flutter-v1.0.0-507e930.apk

<p align="center"><img src="assets/sprint3/flutter-release.png" alt="Release de Flutter v1.0.0 en GitHub con el APK del commit 507e930" width="960"></p>

*Figura. Distribución del APK de Tata en GitHub Releases.*

SHA-256: `e8f1f922214a712efb86b5bf5b6a82dea6bb6821bc819fd6dce56afdea328d01`

Enlace a la versión Flutter: https://github.com/vitaHealth-UPC/mobile-cross-platform/tree/v1.0.0

Enlace a la versión del backend: https://github.com/vitaHealth-UPC/web-services/tree/v1.1.0

#### 4.2.3.9. Team Collaboration Insights during Sprint

En Flutter se integraron los ajustes de tratamiento, vinculación e inventario en develop y se publicaron en main mediante la rama de release.

Enlace a integración en develop: https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/46029f5

Enlace a integración en main: https://github.com/vitaHealth-UPC/mobile-cross-platform/commit/507e930

Enlace a contribuciones en GitHub Insights: https://github.com/vitaHealth-UPC/mobile-cross-platform/graphs/contributors

<p align="center"><img src="assets/sprint3/flutter-collaboration.png" alt="GitHub Insights con contribuciones semanales y actividad de los colaboradores de Flutter" width="960"></p>

*Figura. Contribuciones semanales por integrante en main de Flutter durante los últimos tres meses, según GitHub Insights. El gráfico excluye los commits de merge.*

## 4.3. Validation Interviews

Las entrevistas de validación comprenden la interacción de los segmentos objetivo con la landing y la aplicación móvil para contrastar las Hypothesis Statements con el comportamiento de los usuarios.

### 4.3.1. Diseño de Entrevistas

Las sesiones de validación de este Sprint buscan conocer cómo cada segmento percibe y usa las funcionalidades core de Tata, y recoger sus dudas y sugerencias. Según lo definido en el Lean UX Problem Statement, Tata tiene éxito cuando los adultos mayores confirman sus medicamentos con poca o ninguna asistencia, y cuando los familiares aumentan su confianza en el seguimiento del tratamiento.

**Objetivos de validación**

| Hypothesis Statement relacionada | Qué observaremos en la sesión | Segmento |
| --- | --- | --- |
| Los adultos mayores de 68 a 85 años con baja alfabetización digital logran confirmar sus tomas sin fricción ni ayuda de terceros, con una interfaz de confirmación por voz o un solo toque. | Si el participante encuentra su próxima toma, la confirma con un toque y entiende el resultado sin intervención del moderador. | Adultos mayores |
| Los adultos mayores logran registrar sus confirmaciones sin interactuar con pantallas complejas. | Si el acceso con PIN, el inicio y la agenda se comprenden a la primera lectura, y cuántas veces el participante duda o pide ayuda. | Adultos mayores |
| Los familiares de 35 a 55 años obtienen tranquilidad al recibir información inmediata sobre la toma de medicación. | Si el participante configura el cuidado de su familiar y encuentra el estado de las tomas, las alertas y su detalle. | Familiares o cuidadores |
| El Landing Page comunica la propuesta de valor y conduce al registro. | Si el participante explica con sus palabras qué hace Tata, distingue los planes y llega al registro o al contacto. | Ambos segmentos |

**Participantes**

| Segmento | Cantidad | Criterios de selección |
| --- | --- | --- |
| Adultos mayores | De 3 a 5 entrevistas | Personas de 68 a 85 años que residen en Lima Metropolitana, toman al menos un medicamento de forma regular y usan un smartphone, aunque sea de forma básica. |
| Familiares o cuidadores | De 3 a 5 entrevistas | Personas de 35 a 55 años que residen en Lima Metropolitana, acompañan o supervisan a distancia el tratamiento de un adulto mayor y usan aplicaciones móviles a diario. |

Siempre que sea posible, entrevistamos a participantes que no formaron parte del needfinding, para que el conocimiento previo del producto no influya en los resultados.

**Elementos incluidos en la sesión**

| Elemento | Versión utilizada | Adultos mayores | Familiares o cuidadores |
| --- | --- | --- | --- |
| Landing Page | Desplegado en https://vitahealth-upc.github.io/landing-page/ | Propuesta de valor y funcionalidades | Propuesta de valor, funcionalidades, planes, registro y contacto |
| Aplicación Android nativa | Distribuida con Firebase App Distribution | Flujos del adulto mayor | Flujos del familiar o cuidador |
| Aplicación multiplataforma (Flutter) | Build instalado en un teléfono físico del equipo | Flujos del adulto mayor | Flujos del familiar o cuidador |
| Web Services | Desplegados en https://web-services-yzxl.onrender.com/ con cuentas y tratamientos de prueba creados para cada sesión | Datos de la próxima toma, agenda y confirmación | Datos de vínculo, tratamientos, resumen y alertas |

Usamos cuentas de prueba para que ningún participante registre sus datos de salud reales. Para los flujos que existen en ambas aplicaciones, alternamos la aplicación entre participantes, de modo que las dos versiones se validen sin duplicar tareas en una misma sesión.

**Estructura de la sesión**

| Bloque | Duración aproximada | Actividad |
| --- | --- | --- |
| 1. Bienvenida y consentimiento | 2 minutos | Explicamos el objetivo, aclaramos que evaluamos el producto y no a la persona, y pedimos permiso para grabar. |
| 2. Contexto | 3 minutos | Confirmamos los datos del participante: nombres, edad y distrito, y su relación con la medicación. |
| 3. Landing Page | 3 a 5 minutos | El participante explora la página y responde preguntas de comprensión. |
| 4. Recorrido por las aplicaciones | 10 a 15 minutos | El moderador recorre con el participante los flujos de la aplicación y le pide comentar en voz alta lo que entiende y lo que le cuesta (think aloud). |
| 5. Cierre | 3 a 5 minutos | Preguntas de cierre y sugerencias del participante. |

En cada sesión participan un moderador, que guía el recorrido, y un observador, que anota los comentarios, dudas y sugerencias que alimentan la evaluación según heurísticas de la sección 4.3.3.

**Sugerencias para conducir las entrevistas con adultos mayores**

Las siguientes tareas son sugerencias para guiar la conversación. Cada entrevista recorre las que permiten el tiempo disponible y el contexto del participante, sin que sea necesario completarlas todas.

| Tarea | Instrucción sugerida | User flow | User Stories | Aplicación | Qué observar |
| --- | --- | --- | --- | --- | --- |
| L1 | "Revise esta página y cuénteme para qué cree que sirve Tata." | WF16 | US-46, US-47 | Landing Page | Describe con sus palabras que Tata ayuda a recordar y confirmar medicamentos. |
| A1 | "Ingrese a la aplicación con su PIN y dígame cuál es su próxima toma." | WF01 | US-01, US-20 | Android nativa / Flutter | Ingresa y menciona el medicamento y la hora sin ayuda. |
| A2 | "Ya tomó su medicamento. Regístrelo en la aplicación." | WF02 | US-06 | Android nativa / Flutter | Confirma la toma con un toque e identifica el mensaje de confirmación. |
| A3 | "Revise qué medicamentos le tocan en la semana y cuáles ya tomó." | WF03-WF04 | US-21, US-24 | Android nativa / Flutter | Cambia de día en la agenda y distingue una toma confirmada de una pendiente. |
| A4 | "Haga que las letras de la aplicación se vean más grandes." | WF05 | US-35, US-36 | Android nativa / Flutter | Encuentra la opción de accesibilidad y aplica el cambio. |
| A5 | "Confirme su siguiente toma hablándole al celular." | WF02 (voz) | US-06 | Android nativa | Completa la confirmación por voz o reintenta tras un aviso de voz no reconocida. |

**Sugerencias para conducir las entrevistas con familiares o cuidadores**

| Tarea | Instrucción sugerida | User flow | User Stories | Aplicación | Qué observar |
| --- | --- | --- | --- | --- | --- |
| L1 | "Revise esta página, compare los planes y continúe hacia el registro." | WF16 | US-46, US-47, US-48, US-49 | Landing Page | Explica la propuesta de valor, distingue los planes y llega al registro o al contacto. |
| C1 | "Cree su cuenta y verifique su correo." | WF06 | US-10, US-11 | Android nativa / Flutter | Completa el registro y la verificación, y corrige los datos inválidos si aparecen. |
| C2 | "Registre a su familiar y compártale la invitación para vincularse." | WF06 | US-12, US-02, US-13 | Android nativa / Flutter | Registra el perfil y genera la invitación. El vínculo queda activo cuando el adulto da su consentimiento. |
| C3 | "Registre el medicamento de su familiar y configure el tratamiento." | WF07 | US-03, US-14, US-15, US-16, US-17 | Android nativa / Flutter | Define el medicamento, la dosis, la frecuencia, el horario y el recordatorio, y activa el tratamiento. |
| C4 | "Revise cómo va su familiar hoy y atienda la alerta pendiente." | WF08-WF10 | US-25, US-27, US-07 | Android nativa / Flutter | Encuentra el resumen, abre la alerta y entiende qué toma no se confirmó. |
| C5 | "Revise el historial reciente de tomas de su familiar." | WF08 | US-26 | Android nativa / Flutter | Identifica las tomas confirmadas, tardías y omitidas. |

**Fuera del alcance de esta validación**

La evaluación comprende las historias del Sprint 2 y las de Sprint 1 que sostienen sus flujos. Las funcionalidades planificadas para los Sprints 3 y 4, como patrones de olvido, inventario y suscripción, no forman parte de las tareas aunque estén disponibles en las aplicaciones. La tarea A5 requiere un dispositivo con acceso al servicio de reconocimiento de voz.

**Preguntas de cierre**

*Adultos mayores*<br>
**1.** ¿Qué fue lo más fácil y lo más difícil de lo que hizo hoy? <br>
**2.** ¿Hubo algún texto, botón o ícono que no entendió o que le costó leer? <br>
**3.** ¿Preferiría confirmar sus tomas tocando la pantalla o hablándole al celular? ¿Por qué? <br>
**4.** ¿Cree que podría usar la aplicación todos los días sin ayuda de un familiar? <br>
**5.** ¿Qué le cambiaría a la aplicación para que le resulte más cómoda? <br>

*Familiares o cuidadores*<br>
**1.** ¿Qué tan seguro se sentiría de que su familiar tomó su medicamento con la información que vio hoy? <br>
**2.** ¿Qué información le faltó en el resumen o en las alertas para decidir qué hacer? <br>
**3.** ¿Le resultó claro cómo vincular a su familiar y por qué se le pide su consentimiento? <br>
**4.** ¿Con qué frecuencia revisaría la aplicación y por qué medio le gustaría recibir los avisos? <br>
**5.** Después de ver el Landing Page y la aplicación, ¿pagaría un plan como el que se ofrece? ¿Qué lo convencería? <br>

**Registro de observaciones**

Para cada entrevista registramos los datos del participante, el contexto de la sesión y un resumen de sus comentarios, dudas y sugerencias. Estas observaciones se presentan en la sección 4.3.2 y sirven de evidencia para la evaluación según heurísticas de usabilidad, arquitectura de información e inclusive design de la sección 4.3.3.

### 4.3.2. Registro de Entrevistas

Las sesiones documentadas corresponden a dos adultos mayores y un cuidador. Incluyen recorridos guiados en Flutter sobre tratamientos, vinculación y confirmación de tomas por voz. Los resultados describen lo observado en estas sesiones.

Las entrevistas se consolidan en un video con un tramo editado de 3 a 5 minutos por participante.

#### Segmento 1: Adultos mayores

Las sesiones con adultos mayores evalúan el acceso con PIN, la confirmación de tomas, la agenda y las preferencias de accesibilidad. Para cada participante se registran sus datos, una captura de la sesión, el minuto de inicio en el video consolidado y la duración, junto con un resumen de observaciones.

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 1</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center"><img src="assets/validacion-segmento-1-entrevista-1.png" alt="Entrevista de validación del segmento 1, participante 1" width="900"></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de la sesión</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Jorge Cabrera</td>
      <td><strong>Aplicación utilizada</strong></td>
      <td>Aplicación multiplataforma (Flutter)</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>69 años</td>
      <td><strong>Medicación habitual</strong></td>
      <td>Losartán 50 mg, una vez al día a las 10:00</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>San Martín de Porres</td>
      <td><strong>Uso del smartphone</strong></td>
      <td>Honor X7b; lo usa para llamadas, WhatsApp y, a veces, YouTube</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Inicio en el video:</strong> 00:00</td>
      <td colspan="2"><strong>Duración:</strong> 06:27</td>
    </tr>
    <tr>
      <td colspan="4"><strong>URL de grabación:</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQDvu55hGjeFS7Z2g1CZKE1sARRz0O8EoXNTqXrgfsKSg9k?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&amp;e=3O4Shf">Entrevista de validación del segmento 1, participante 1</a></td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de observaciones</strong>
        <p>Jorge es hipertenso y toma Losartán de 50 mg una vez al día, por lo general a las 10:00 después del desayuno. Reconoce que a veces olvida u omite una toma, aunque continúa con el tratamiento. En la sesión, el moderador registró con él su medicamento y su stock inicial de 5 unidades, y configuró el tratamiento diario desde la vista del cuidador. Luego, Jorge confirmó su toma por voz al decir la frase sugerida («Confirmo que tomé Losartán») y la aplicación la registró.</p>
        <p>Jorge considera que Tata le ayudaría a no olvidar ni omitir sus tomas porque le avisa a tiempo. Valoró que el recordatorio se repita hasta dos veces, ya que el primer aviso puede no escucharse. Sugirió simplificar el código de ingreso para que un adulto mayor lo use con más facilidad y añadir un aviso unos 10 minutos antes de la hora de la toma, además del recordatorio a la hora y del refuerzo.</p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 2</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center"><img src="assets/validacion-segmento-1-entrevista-2.png" alt="Entrevista de validación del segmento 1, participante 2" width="900"></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de la sesión</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Rosario Santolalla</td>
      <td><strong>Aplicación utilizada</strong></td>
      <td>Aplicación multiplataforma (Flutter)</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>72 años</td>
      <td><strong>Medicación habitual</strong></td>
      <td>Nervonet (para la migraña) y paracetamol, indicados por el médico</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td>Lima Metropolitana </td>
      <td><strong>Uso del smartphone</strong></td>
      <td>ZTE Blade 75</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Inicio en el video:</strong> 00:00 </td>
      <td colspan="2"><strong>Duración:</strong> 10:54</td>
    </tr>
    <tr>
      <td colspan="4"><strong>URL de grabación:</strong> <a href="https://sl1nk.com/m30fjd1">https://sl1nk.com/m30fjd1</a></td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de observaciones</strong>
        <p>Rosario tiene 72 años y toma Nervonet para la migraña y paracetamol, ambos indicados por su médico. En la demostración, el moderador agregó el paracetamol al tratamiento con dos tabletas por toma, cada 12 horas, después del desayuno y con inicio a las 8:00. Después activó el tratamiento y la participante ingresó con su PIN. La agenda semanal, del 30 de noviembre al 6 de diciembre, muestra dos tomas diarias de dos tabletas, a las 8:00 a. m. y a las 8:00 p. m. Ambas tienen la indicación «Después del desayuno», también la de la noche, lo que puede confundir. Para confirmar la toma, dijo la frase «Confirmo que tomé el paracetamol». Hicieron falta varios intentos hasta que la app la registró y actualizó el progreso. Luego se mostraron las notas y un vínculo con el cuidador.</p>
        <p>Rosario dijo que podría usar la aplicación todos los días sin ayuda de un familiar, siempre que la toma quede confirmada. Prefiere confirmar sus tomas hablándole al celular. Tuvo dificultad con el campo de los gramos. Sobre lo más fácil, mencionó saber qué medicamento debe tomar. Calificó la aplicación con 7 de 7 y dijo que cambiaría sobre todo el horario, sin precisar qué parte. Al final no tuvo dudas.</p>
        <p><strong>Notas metodológicas:</strong> la sesión fue una demostración guiada por el moderador, que agregó y configuró el tratamiento, por lo que la participante no realizó tareas de forma independiente. </p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 3</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">[IMAGEN 3]</td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de la sesión</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td></td>
      <td><strong>Aplicación utilizada</strong></td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td></td>
      <td><strong>Medicación habitual</strong></td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td></td>
      <td><strong>Uso del smartphone</strong></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="2"><strong>Inicio en el video:</strong> </td>
      <td colspan="2"><strong>Duración:</strong> </td>
    </tr>
    <tr>
      <td colspan="4"><strong>URL de grabación:</strong> </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de observaciones</strong>
        <p></p>
      </td>
    </tr>
  </tbody>
</table>

#### Segmento 2: Familiares o cuidadores

Las sesiones con familiares o cuidadores evalúan el registro, la vinculación con consentimiento, la configuración del tratamiento y el seguimiento mediante el resumen, las alertas y el historial. El registro sigue la misma estructura que el segmento anterior.

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 1</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center"><img src="assets/validacion-segmento-2-entrevista-1.png" alt="Entrevista de validación del segmento 2, participante 1" width="900"></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de la sesión</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td>Leonardo Torres</td>
      <td><strong>Aplicación utilizada</strong></td>
      <td>Aplicación multiplataforma (Flutter)</td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td>23 años</td>
      <td><strong>Familiar a cargo</strong></td>
      <td>Bisabuela. En la app se creó un perfil de prueba como «abuela», nacida en 1940.</td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td> Lima Metropolitana</td>
      <td><strong>Forma actual de seguimiento</strong></td>
      <td>Revisa la medicación unas 3 veces al día (mañana, tarde y noche).</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Inicio en el video:</strong> 00:00 </td>
      <td colspan="2"><strong>Duración:</strong> 22:44 </td>
    </tr>
    <tr>
      <td colspan="4"><strong>URL de grabación:</strong> <a href="https://sl1nk.com/6njqt0g">https://sl1nk.com/6njqt0g</a></td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de observaciones</strong>
        <p>Leonardo cuida a su bisabuela y revisa su medicación unas tres veces al día. Con una cuenta de prueba entregada por el moderador, registró un familiar de prueba, generó la invitación con consentimiento y la copió. Luego ingresó como adulto mayor con esa invitación, creó un PIN y revisó el panel del adulto, que todavía no mostraba medicamentos.</p>
        <p>Después agregó paracetamol con stock de una unidad, lo que mostró un aviso de stock bajo, y creó un tratamiento de tres pasos: dosis, frecuencia cada 8 horas desde las 7:30 y recordatorios. Confirmó la toma por voz con la frase «Confirmo que tomé paracetamol»: el primer intento mostró un error y el segundo funcionó. En la agenda, el progreso se mostró como «1 de 3», y encontró la sección de notas.</p>
        <p>Sobre la experiencia, dijo que se sentiría seguro si el adulto confirma sus tomas, aunque depende de su honestidad. Consideró clara la vinculación con un enlace y el consentimiento. Preferiría recibir los avisos como notificaciones en el teléfono, y el correo como alternativa. Calificó el plan Esencial (S/ 9.90) como barato y útil, y le dio 6 de 7 a la aplicación, con observaciones sobre el rendimiento del teléfono.</p>
        <p><strong>Notas metodológicas:</strong> el participante tiene 23 años, por debajo del rango de 35 a 55 años del diseño. Durante la sesión, el moderador guió varios pasos en lugar de solo observar, y la tarea C1 (crear cuenta y verificar correo) no se realizó porque se usó la cuenta de prueba.</p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 2</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">[IMAGEN 5]</td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de la sesión</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td></td>
      <td><strong>Aplicación utilizada</strong></td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td></td>
      <td><strong>Familiar a cargo</strong></td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td></td>
      <td><strong>Forma actual de seguimiento</strong></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="2"><strong>Inicio en el video:</strong> </td>
      <td colspan="2"><strong>Duración:</strong> </td>
    </tr>
    <tr>
      <td colspan="4"><strong>URL de grabación:</strong> </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de observaciones</strong>
        <p></p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td colspan="4" align="center"><strong>Entrevista N.° 3</strong></td>
    </tr>
    <tr>
      <td colspan="4" align="center">[IMAGEN 6]</td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Información del entrevistado</strong></td>
      <td colspan="2" align="center"><strong>Contexto de la sesión</strong></td>
    </tr>
    <tr>
      <td><strong>Nombre completo</strong></td>
      <td></td>
      <td><strong>Aplicación utilizada</strong></td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Edad</strong></td>
      <td></td>
      <td><strong>Familiar a cargo</strong></td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Distrito</strong></td>
      <td></td>
      <td><strong>Forma actual de seguimiento</strong></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="2"><strong>Inicio en el video:</strong> </td>
      <td colspan="2"><strong>Duración:</strong> </td>
    </tr>
    <tr>
      <td colspan="4"><strong>URL de grabación:</strong> </td>
    </tr>
    <tr>
      <td colspan="4">
        <strong>Resumen de observaciones</strong>
        <p></p>
      </td>
    </tr>
  </tbody>
</table>



### 4.3.3. Evaluaciones según heurísticas

**UX Heuristics & Principles Evaluation**

| Campo | Información |
| --- | --- |
| Carrera | Ingeniería de Software |
| Curso | 1ACC0238 Aplicaciones para dispositivos móviles |
| Auditor | Equipo VitaHealth |
| Site o app | Tata (Flutter) |
| Participantes de la revisión técnica | Tester del equipo |

**Tareas a evaluar:** acceso, registro, retroceso, introducción de contraseña y recuperación de disponibilidad del servicio. La evaluación con los segmentos objetivo parte de los flujos sugeridos en 4.3.1.

**Escala de severidad:** 1 (superficial), 2 (menor), 3 (mayor), 4 (muy grave), de acuerdo con el Anexo E del enunciado.

**Evaluación técnica de usabilidad**

La revisión técnica del 23/11/2026 identificó tres incidencias de usabilidad en Flutter.

| # | Problema | Severidad estimada | Heurística / principio |
| --- | --- | --- | --- |
| 1 | El retroceso desde login cerraba la aplicación. | 3 | Usabilidad: libertad y control del usuario |
| 2 | El campo de contraseña no tenía control de visibilidad. | 2 | Usabilidad: prevención de errores |
| 3 | El registro mostró falta de conexión cuando el backend no respondió a tiempo. | 3 | Usabilidad: visibilidad del estado del sistema |


**Descripción de problemas**

**Problema 1. Retroceso desde el acceso**

Severidad estimada: 3. La ausencia de un destino anterior en el acceso interrumpía el flujo al utilizar el gesto de retroceso. Se incorporó el retorno a la bienvenida, con prueba de regresión de navegación en Flutter.

**Problema 2. Visibilidad de la contraseña**

Severidad estimada: 2. El control permite comprobar el texto introducido sin modificarlo; el campo conserva el ocultamiento inicial. Se implementó en acceso, registro y recuperación.


<p align="center"><img src="assets/sprint2/login.png" alt="Control de visibilidad en la pantalla de acceso" width="260"></p>

*Figura. Control de visibilidad en la pantalla de acceso.*

<p align="center"><img src="assets/sprint2/login-visible.png" alt="Contraseña visible utilizando datos de prueba" width="260"></p>

*Figura. Contraseña visible utilizando datos de prueba.*


**Problema 3. Disponibilidad del servicio**

Severidad estimada: 3. Una solicitud de registro mostró un mensaje de conexión mientras el servidor público demoraba su respuesta. La comprobación de salud previa y el aviso de preparación permiten esperar el arranque de Render antes de enviar la solicitud de negocio. La prueba de regresión verifica el límite temporal y la ausencia de reenvío automático de escrituras.

**Evaluación derivada de entrevistas**

Los problemas se consolidan a partir de las observaciones registradas en la sección 4.3.2 y se clasifican con la escala de severidad del Anexo E.

| # | Problema | Escala de severidad | Heurística / principio violado | Segmento y tarea |
| --- | --- | --- | --- | --- |
| 1 | La frase sugerida para confirmar por voz requirió explicación del moderador | 2 (estimada) | Reconocimiento antes que recuerdo | Adulto mayor, A5 |
| 2 | La toma nocturna mostró la indicación «Después del desayuno» | 2 (estimada) | Correspondencia entre el sistema y el mundo real | Adulto mayor, A3 |
| 3 |  |  |  |  |

**Descripción de problemas**

**Problema 1.**

| Campo | Detalle |
| --- | --- |
| Severidad | 2 (estimada) |
| Heurística / principio violado | Reconocimiento antes que recuerdo |
| Problema | El participante confirmó la toma por voz en 17 segundos después de recibir indicaciones sobre la frase sugerida y el botón Reintentar. |
| Recomendación | Mostrar la frase de ejemplo junto al control de grabación y mantener visible la acción de reintento. |

[IMAGEN 7]

**Problema 2.**

| Campo | Detalle |
| --- | --- |
| Severidad | 2 (estimada) |
| Heurística / principio violado | Correspondencia entre el sistema y el mundo real |
| Problema | En el tratamiento demostrado, la toma de las 8:00 p. m. mostraba la misma indicación de desayuno que la toma de la mañana. |
| Recomendación | Permitir indicaciones por toma o mostrar una advertencia en la vista previa de la pauta cuando se repite una indicación horaria. |

La [captura de la segunda entrevista del segmento de adultos mayores](assets/validacion-segmento-1-entrevista-2.png), incluida en la sección 4.3.2, muestra las dos tomas con la misma indicación.

**Problema 3.**

| Campo | Detalle |
| --- | --- |
| Severidad |  |
| Heurística / principio violado |  |
| Problema |  |
| Recomendación |  |

[IMAGEN 9]

# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones del proyecto

Tata integra la gestión del tratamiento, los recordatorios y la confirmación de tomas con el seguimiento familiar. La aplicación adapta la experiencia a cada rol y permite que el adulto mayor autorice el acceso de sus cuidadores.

Los clientes Android y Flutter comparten un servicio que centraliza las reglas del tratamiento y los permisos de acceso. Las pruebas técnicas permiten comprobar el funcionamiento de los recorridos y orientar la evaluación de la experiencia de uso.

### Recomendaciones

- Evaluar periódicamente la claridad de los recorridos principales con adultos mayores y cuidadores.
- Verificar el funcionamiento en dispositivos con distintas condiciones de conectividad y configuraciones de accesibilidad.
- Mantener controles de acceso, consentimiento y protección de datos personales en todo el ciclo de uso.
- Acompañar los cambios en las aplicaciones y los servicios con pruebas de integración, revisión de código y documentación.

---

# Video About-the-Product

El video presenta la propuesta de valor de Tata y los recorridos de acceso, tratamiento, confirmación y seguimiento familiar. Incluye la experiencia del adulto mayor y del familiar, la landing y el testimonio de validación de un usuario.

[VIDEO 2]

# Video App Validation

La evaluación se realiza con las aplicaciones distribuidas a los participantes y las tareas de la sección 4.3. El registro de las sesiones y sus resultados se integra con el formato de evaluación heurística.

[VIDEO 3]

# Video About-the-Team

El video presenta el proceso de desarrollo, los aportes de los integrantes y sus experiencias de aprendizaje relacionadas con el Student Outcome 7. Incluye testimonios de los miembros del equipo y escenas de trabajo.

[VIDEO 4]

# Glosario

| Término | Definición |
| --- | --- |
| Bounded Context | Límite en el que un modelo de dominio tiene significado consistente. |
| CQRS | Separación de operaciones de lectura y escritura. |
| BLoC | Patrón de presentación que separa eventos, lógica y estados de interfaz. |
| API REST | Contrato de comunicación HTTP basado en recursos. |
| Drift | Biblioteca de persistencia local de Flutter basada en SQLite. |
| Idempotencia | Propiedad por la que repetir una operación mantiene su resultado lógico. |
| Cold start | Arranque del servicio después de un periodo de suspensión. |
| CI | Integración continua mediante compilación y pruebas automatizadas. |
| Story Point | Unidad relativa de estimación de esfuerzo y complejidad. |

---

# Bibliografía
  
Amato, L., Napoleoni, I., Giannetta, N., Di Simone, E., Panattoni, N., Improta, A., Renzi, E., Massimi, A., Di Muzio, M., & Taborri, S. (2026). Impact of mHealth on medication adherence in older adults with chronic diseases facing treatment burden: A systematic review. *Geriatrics, 11*(4), Artículo 78. https://doi.org/10.3390/geriatrics11040078

Gellad, W. F., Grenard, J. L., & Marcum, Z. A. (2011). A systematic review of barriers to medication adherence in the elderly: Looking beyond cost and regimen complexity. *American Journal of Geriatric Pharmacotherapy, 9*(1), 11–23. https://doi.org/10.1016/j.amjopharm.2011.02.004

Instituto Nacional de Estadística e Informática. (2024). *Situación de la población adulta mayor: Trimestre enero-febrero-marzo 2024* (Informe Técnico N.° 02). https://cdn.www.gob.pe/uploads/document/file/6548711/5706764-situacion-de-la-poblacion-adulta-mayor-enero-febrero-marzo-2024.pdf

Lanke, V., Trimm, K., Habib, B., & Tamblyn, R. (2025). Evaluating the effectiveness of mobile apps on medication adherence for chronic conditions: Systematic review and meta-analysis. *Journal of Medical Internet Research, 27*(8), Artículo e60822. https://doi.org/10.2196/60822

Organización Mundial de la Salud. (2004). *Adherencia a los tratamientos a largo plazo: Pruebas para la acción*. https://www3.paho.org/hq/dmdocuments/2012/WHO-Adherence-Long-Term-Therapies-Spa-2003.pdf

## Métodos, técnicas y enfoques de ingeniería de software

Al-Qora'n, L. F., & Al-Said Ahmad, A. (2025). Modular monolith architecture in cloud environments: A systematic literature review. *Future Internet, 17*(11), Artículo 496. https://doi.org/10.3390/fi17110496

Amouzadeh, E., Dianat, I., Faradmal, J., & Babamiri, M. (2025). Optimizing mobile app design for older adults: Systematic review of age-friendly design. *Aging Clinical and Experimental Research, 37*(1), Artículo 248. https://doi.org/10.1007/s40520-025-03157-7

Brandolini, A. (2021). *Introducing EventStorming: An act of deliberate collective learning*. Leanpub. https://leanpub.com/introducing_eventstorming

Brown, S. (2023). *The C4 model for visualising software architecture*. https://c4model.com

Conventional Commits. (s. f.). *Conventional Commits 1.0.0*. https://www.conventionalcommits.org/en/v1.0.0/

Cucumber. (s. f.). *Gherkin reference*. https://cucumber.io/docs/gherkin/reference/

Driessen, V. (2010). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.

Gothelf, J., & Seiden, J. (2021). *Lean UX: Creating great products with agile teams* (3.ª ed.). O'Reilly Media.

Nielsen, J. (1994). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

Preston-Werner, T. (s. f.). *Semantic Versioning 2.0.0*. https://semver.org/

Rosenfeld, L., Morville, P., & Arango, J. (2015). *Information architecture: For the web and beyond* (4.ª ed.). O'Reilly Media.

Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide*. https://scrumguides.org/scrum-guide.html

World Wide Web Consortium. (2018). *Web Content Accessibility Guidelines (WCAG) 2.1*. https://www.w3.org/TR/WCAG21/

## Lenguajes, frameworks y herramientas

Dart Team. (s. f.). *Effective Dart*. https://dart.dev/effective-dart

Flutter. (s. f.). *Flutter documentation*. https://docs.flutter.dev/

Bloc Library. (s. f.). *Bloc documentation*. https://bloclibrary.dev/

Drift. (s. f.). *Drift documentation*. https://drift.simonbinder.eu/

Docker Inc. (s. f.). *Docker Docs*. https://docs.docker.com/

Figma. (s. f.). *Figma Learn: Help Center*. https://help.figma.com/

GitHub. (s. f.-a). *GitHub Actions documentation*. https://docs.github.com/en/actions

GitHub. (s. f.-b). *GitHub Pages documentation*. https://docs.github.com/en/pages

Google. (s. f.-a). *Firebase App Distribution*. https://firebase.google.com/docs/app-distribution

Google. (s. f.-b). *Google Java style guide*. https://google.github.io/styleguide/javaguide.html

Google. (s. f.-c). *Jetpack Compose*. Android Developers. https://developer.android.com/compose

JetBrains. (s. f.). *Kotlin coding conventions*. https://kotlinlang.org/docs/coding-conventions.html

Neon. (s. f.). *Neon documentation*. https://neon.com/docs

Render. (s. f.). *Render documentation*. https://render.com/docs

SmartBear Software. (s. f.). *OpenAPI Specification*. Swagger. https://swagger.io/specification/

---

# Anexos

## Capítulo I

- Organización de GitHub del equipo: https://github.com/orgs/vitaHealth-UPC/repositories
- Repositorio del informe: https://github.com/vitaHealth-UPC/project-report

## Capítulo II

- Tablero de Miro (EventStorming, Candidate Context Discovery, Domain Message Flows y Bounded Context Canvases): https://miro.com/app/board/uXjVHq5Jc9w=/
- Product Backlog en Trello: https://trello.com/b/wuHmMypU/apps-moviles
- Video consolidado de las entrevistas: *enlace pendiente*

## Capítulo III

- Archivo de diseño en Figma (wireframes, mock-ups, prototipo y variantes `EN`): https://www.figma.com/design/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=563-2
- Prototipo interactivo: https://www.figma.com/proto/jCppvxtSpLpHOrC3ZWUIVC/VitaHealth?node-id=563-5
- Video de navegación del prototipo: *enlace pendiente*

## Capítulo IV

- Landing Page: repositorio https://github.com/vitaHealth-UPC/landing-page y sitio https://vitahealth-upc.github.io/landing-page/
- Web Services: repositorio https://github.com/vitaHealth-UPC/web-services y documentación Swagger UI https://web-services-yzxl.onrender.com/swagger-ui/index.html
- Aplicación Android: repositorio https://github.com/vitaHealth-UPC/mobile-android y código de versión https://github.com/vitaHealth-UPC/mobile-android/tree/v1.1.0
- Aplicación Flutter: repositorio https://github.com/vitaHealth-UPC/mobile-cross-platform y código de versión https://github.com/vitaHealth-UPC/mobile-cross-platform/tree/v1.0.0
- Analíticos de colaboración: https://github.com/vitaHealth-UPC/landing-page/graphs/contributors , https://github.com/vitaHealth-UPC/web-services/graphs/contributors , https://github.com/vitaHealth-UPC/mobile-android/graphs/contributors y https://github.com/vitaHealth-UPC/project-report/graphs/contributors 
- Video de ejecución del Sprint 1: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202415820_upc_edu_pe/IQCB84CBuGz_T5NngWc1a80SAdKHBcArMUcdP7DEkmu17-M?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=N23NX3
