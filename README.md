# SerenityLab

Portal digital académico para la gestión integral de citas y bienestar emocional estudiantil.

## Introducción / Contexto

- **Descripción del problema:** Actualmente, los estudiantes del CESDE enfrentan barreras de agilidad al solicitar apoyo psicológico a través de canales tradicionales como llamadas, correos o visitas presenciales. Esta falta de inmediatez puede retrasar la atención necesaria en momentos de estrés o crisis personales.

- **Justificación:** La implementación de SerenityLab centraliza los recursos de bienestar en una plataforma digital, garantizando un acceso más equitativo, eficiente y rápido. Al optimizar el proceso de agendamiento, se fomenta un entorno académico saludable centrado en el desarrollo integral del estudiante.

- **Dominio:** Gestión de servicios de salud mental y bienestar en el sector educativo técnico y tecnológico.

## Objetivos

**Objetivo General** Desarrollar una plataforma accesible que permita a los estudiantes del CESDE gestionar de manera eficiente y rápida sus servicios de bienestar psicológico y emocional, simplificando el acceso a los recursos de apoyo institucional.

**Objetivos Específicos** - Implementar un sistema de autenticación seguro que diferencie los roles de **Estudiante** y **Psicólogo**.
- Desarrollar un módulo de agendamiento autónomo que permita consultar la disponibilidad de los profesionales en tiempo real.
- Optimizar la comunicación mediante recordatorios automáticos de citas para asegurar el cumplimiento del acompañamiento regular.
- Centralizar la información del equipo profesional (especialidades y enfoques) para facilitar la elección del psicólogo adecuado por parte del estudiante.

## Alcance del Proyecto (Scope)

**Qué se va a desarrollar:** - **Módulo de Perfiles Profesionales:** Visualización de la especialidad, enfoque y descripción de cada psicólogo del equipo.
- **Gestión de Citas:** Interfaz para seleccionar profesional, fecha y hora, permitiendo agendar sesiones de manera autónoma.
- **Panel del Psicólogo:** Herramienta para que el profesional registre su disponibilidad horaria y gestione sus citas programadas.
- **Dashboard del Estudiante:** Espacio personal para visualizar, guardar o cancelar citas y mantener el seguimiento de su bienestar.
- **Notificaciones de Confirmación:** Sistema de validación de agendamiento exitoso y alertas de compromiso.

**Qué NO se va a desarrollar en esta versión (fuera de alcance):** - Canales de comunicación anónima o buzones de mensajes.
- Realización de videollamadas integradas (se gestionarán por herramientas externas).
- Integración con el historial académico o bases de datos externas de salud (EPS).

## Tecnologías y Herramientas (Tech Stack)

- **Frontend**: Streamlit  
- **Backend**: Python  
- **Base de datos**: PostgreSQL  
- **Otras herramientas**: Git, GitHub, Docker, Postman, Swagger

## Integrantes del Equipo

| Nombre                  | Rol principal              | Usuario GitHub     |
|-------------------------|----------------------------|--------------------|
| Jefferson Suaza         | Desarrollador              | @Jesuazav          |
| Luisa Yepez             | Desarrollador              | @Luisayepez567     |
| Sebastian Pino          | Líder                      | @Sebaspino         |

## Diagrama de Clases del Dominio (v1)

![Diagrama de Dominio v1](docs/diagrama-dominio-v1.png)  
*Diagrama inicial del modelo de dominio – versión 1. Centrado en la relación Estudiante-Cita-Psicólogo.*