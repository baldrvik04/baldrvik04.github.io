<div align="center">

# Francisco Miguel Inostroza Donoso

### Ingeniería de Ciberseguridad · Seguridad Cloud AWS · Gestión de Identidades y Accesos

**Chile** · [LinkedIn](https://www.linkedin.com/in/franciscoinostroza-donoso-006454101/) · [Correo](mailto:fco.id@hotmail.com) · [CV web](https://baldrvik04.github.io/)

</div>

---

## 👋 Sobre mí

Soy un profesional de tecnología y ciberseguridad con **más de 18 años de experiencia** en infraestructura, operaciones TI, gestión de incidentes, continuidad operativa y seguridad cloud. He evolucionado desde funciones de soporte e infraestructura hacia posiciones de liderazgo técnico, con foco en **resiliencia, gobierno de identidades, gestión de riesgos y mejora continua**.

Mi experiencia combina visión de negocio con ejecución técnica en **AWS, IAM, Terraform, automatización y seguridad operacional**. Me interesa construir sistemas auditables, sostenibles y seguros desde el diseño.

## 🎯 Áreas de especialidad

| Área | Experiencia |
|:---|:---|
| **Liderazgo TI y seguridad** | Gestión de incidentes, priorización de riesgos, coordinación de equipos, proveedores y servicios críticos. |
| **AWS y gobierno de identidades** | Organizations, IAM Identity Center, Permission Sets, IAM, RBAC, SAML, STS y mínimo privilegio. |
| **Cloud e infraestructura** | EC2, RDS/Aurora, Route 53, WAF, App Runner, Elastic Beanstalk, Docker e IaC con Terraform. |
| **Detección y seguridad operacional** | Wazuh, Suricata, CloudTrail, CloudWatch, análisis de vulnerabilidades y hardening Linux. |
| **Continuidad y resiliencia** | Gestión de incidentes mayores, DRP, recuperación, SLA/SLI y disponibilidad de servicios. |
| **Ingeniería y automatización** | Python, JavaScript/TypeScript, APIs, PostgreSQL, Redis, Docker y flujos asistidos por IA. |

## Inteligencia artificial aplicada

**RAG local operativo en laboratorio personal.** Diseño y desarrollo en Python 3.12, Ollama, PostgreSQL 17/pgvector, Docker Compose y FastAPI. Ingesta incremental por hash, persistencia transaccional, embeddings nomic-embed-text de 768 dimensiones, recuperación híbrida semántica y léxica con RRF, reranking y respuestas con citas a repositorio, archivo y líneas. El MVP documentado utiliza Qwen 2.5 Coder 14B.

**Resultados documentados:** 376 archivos de dos repositorios, 579 fragmentos, cero duplicados lógicos y cero errores de ingesta; 40 pruebas finales reportadas como correctas. API autenticada, salud HTTP 200 y rechazo HTTP 401 sin credencial; API y PostgreSQL publicados solo en loopback, filtros de secretos y volúmenes de lectura.

**IA diaria y agentes:** uso de ChatGPT, Cursor y Antigravity para diagnóstico, desarrollo, revisión, documentación y pruebas. Experimentación multiagente con supervisión humana. Integración Continue–RAG por túneles SSH y endpoint autenticado con HTTP 200 documentado.

**Pendiente:** selección dinámica de repositorio y aislamiento de contexto en Continue; integración MCP y tool calling sujetos a validación; evaluación sistemática del RAG, automatización de ingesta y pruebas de restauración. El vSOC multiagente sigue en diseño de arquitectura.

## 💼 Trayectoria destacada

- **Cumplo** · Líder de Ciberseguridad y Continuidad Operativa · **2022–2026**
  - Lideré el gobierno de identidades y accesos en un entorno AWS multicuenta mediante AWS Organizations, IAM Identity Center y conjuntos de permisos.
  - Integré la federación SAML con Google Workspace y Microsoft Entra ID. Revisé permisos y remedié accesos excesivos para aplicar mínimo privilegio.
  - Automaticé controles y cambios de infraestructura con Terraform. Utilicé AWS CloudTrail y CloudWatch para auditoría y monitoreo.
  - Coordiné la respuesta a incidentes y la continuidad de servicios críticos con equipos técnicos y proveedores.
- **BS2 / Walmart Chile** · Gestor de Incidentes · **2021–2022**
  - Coordiné incidentes de alta severidad en comercio electrónico, desde el escalamiento y la comunicación con negocio hasta la recuperación del servicio.
  - Participé en el análisis posterior a incidentes para documentar hallazgos y dar seguimiento a acciones correctivas.
- **Ripley Chile** · Analista de Continuidad Operativa · **2021**
  - Monitoreé la disponibilidad de servicios críticos y coordiné su recuperación mediante seguimiento de incidentes y prácticas ITIL.
- **Falabella** · Analista GDI, Infraestructura y Seguridad TI · **2018–2021**
  - Monitoreé infraestructura y resolví incidentes de seguridad y operación en seis países de Latinoamérica.
  - Automaticé tareas operativas y documenté controles de infraestructura y seguridad.
- **Entel** · Operador de Monitoreo y Mesa de Servicios TI · **2012–2016**
  - Monitoreé entornos Unix y Windows de clientes empresariales, gestioné alertas críticas y escalé incidentes a los equipos responsables.

## 🧪 Proyectos personales y arquitectura de producto

> Los estados operativos y de diseño se distinguen por proyecto. Las implementaciones corresponden al laboratorio personal, sin atribuir despliegues comerciales.

**Perímetro y SOC local — componentes operativos.** Firewall/router Fedora con firewalld, DHCP, DNS, VPN y Suricata IDS. Servidor central Wazuh 4.14.6 en Docker con Manager, Indexer y Dashboard operativos; acceso por Tailscale y tres contenedores sin reinicios durante la prueba. Agentes Wazuh, ingesta Suricata–Wazuh, Zabbix y validación integral de recuperación pendientes.

**Plataforma ISO / GRC multi-tenant**  
Diseño de un SaaS para gestión de cumplimiento y políticas, con aislamiento por tenant, RBAC, flujos Creador → Revisor → Aprobador, controles ISO 27001/27701 y auditoría de acciones.

**vSOC multiagente**  
Arquitectura de SOC virtual multi-tenant con ingesta de logs, agentes de análisis por niveles, herramientas de detección, escalamiento humano y segregación estricta de datos entre clientes.

**Ethikal Hacks**  
Diseño de plataforma de pruebas de seguridad autorizadas con gobierno de objetivos, trazabilidad, controles multi-tenant y ejecución supervisada.

**AVAKO**  
Diseño de plataforma de cumplimiento tributario chileno para automatización de procesos RCV/F29 y visualización de información, con arquitectura TypeScript, Vue/Next.js y PostgreSQL.

## 📚 Formación

- **AIEP:** Ingeniería en Seguridad de la Información y Sistemas, programa RAP (**2025–2027**, en curso).
- **Desafío Latam:** Full-Stack JavaScript (**2023–2024**).
- **IP San Sebastián:** Técnico en Ciberseguridad (**2020–2022**).
- **UNIACC:** Ingeniería Informática (**2016–2019**).
- **Instituto Manpower:** Traducción en Inglés (**2001–2004**).

## 🌐 Idiomas

Español nativo · Inglés de uso profesional.

## 📬 Contacto

- **LinkedIn:** [franciscoinostroza-donoso-006454101](https://www.linkedin.com/in/franciscoinostroza-donoso-006454101/)
- **Email:** [fco.id@hotmail.com](mailto:fco.id@hotmail.com)
- **GitHub:** [@baldrvik04](https://github.com/baldrvik04)

---

<sub>Perfil profesional actualizado en octubre de 2026. Los proyectos personales distinguen componentes operativos, experimentación y diseños pendientes.</sub>
