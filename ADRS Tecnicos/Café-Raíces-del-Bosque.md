# 📘 ARQUITECTURE DECISION RECORDS (ADRs)
## Proyecto: Café Raíces del Bosque  
**Fecha de creación:** 25/10/2025  
**Autor:** Equipo de Arquitectura – Café Raíces del Bosque  
**Versión:** 1.0  

---

## ADR-SW-001: Arquitectura general del sistema
**Estado:** Propuesto  
**Fecha:** 2025-10-25  
**Título:** Definir arquitectura cliente-servidor para catálogo digital  

### Contexto
Se necesita una plataforma digital para mostrar el catálogo “Café Raíces del Bosque”, registrar reservas/inversores y gestionar contenidos. Debe ser escalable, mantenible y accesible desde web y móvil.

### Alternativas consideradas
- Monolito único (frontend + backend juntos)  
- Arquitectura cliente-servidor (frontend separado)  
- Microservicios desde inicio  

### Decisión
Adoptar arquitectura cliente-servidor: un frontend web SPA que consume APIs REST del backend.

### Consecuencias
- ✅ Separación de responsabilidades y fácil mantenimiento.  
- ✅ Backend reutilizable para futuros canales (app móvil).  
- ⚠️ Aumenta complejidad inicial y gestión de CORS.

---

## ADR-SW-002: Elección del framework frontend
**Estado:** Propuesto  
**Fecha:** 2025-10-25  
**Título:** Seleccionar framework de frontend para catálogo web  

### Contexto
Se requiere una interfaz interactiva, animada y responsive, fiel al diseño visual natural del proyecto.

### Alternativas consideradas
- React  
- Vue.js  
- Angular  

### Decisión
Usar **Vue.js** como framework frontend.

### Consecuencias
- ✅ Curva de aprendizaje moderada, integración con APIs REST.  
- ✅ Excelente para componentes visuales y animaciones.  
- ⚠️ Ecosistema algo menor que React.

---

## ADR-SW-003: Backend y API
**Estado:** Propuesto  
**Fecha:** 2025-10-25  
**Título:** Selección de plataforma backend y diseño de API REST  

### Contexto
El backend debe manejar contenido dinámico del catálogo, usuarios e imágenes.

### Alternativas consideradas
- Node.js + Express  
- Django  
- Spring Boot  

### Decisión
Adoptar **Node.js con Express** y exponer API REST documentada con Swagger/OpenAPI.

### Consecuencias
- ✅ Integración fluida con Vue.js (todo JavaScript).  
- ✅ Rápido desarrollo y escalabilidad modular.  
- ⚠️ Requiere disciplina en estructura y seguridad (helmet, cors).

---

## ADR-SW-004: Base de datos
**Estado:** Propuesto  
**Fecha:** 2025-10-25  
**Título:** Elección del sistema de gestión de base de datos relacional  

### Contexto
El sistema necesita almacenar información de catálogo, reservas e inversores con integridad referencial.

### Alternativas consideradas
- PostgreSQL  
- MySQL  
- MongoDB  

### Decisión
Seleccionar **PostgreSQL** como base de datos relacional.

### Consecuencias
- ✅ Soporte a transacciones y consultas complejas.  
- ✅ Buen rendimiento y compatibilidad con Node.js.  
- ⚠️ Requiere normalización y mantenimiento de índices.

---

## ADR-SW-005: Almacenamiento de archivos estáticos y medios
**Estado:** Propuesto  
**Fecha:** 2025-10-25  

### Contexto
El catálogo incluye muchas imágenes y videos de alta resolución del bosque y productos.

### Alternativas consideradas
- Guardar en base de datos  
- Guardar en servidor local  
- Usar almacenamiento en la nube (S3, GCP Storage)

### Decisión
Usar **almacenamiento en la nube (S3 o similar)** con CDN.

### Consecuencias
- ✅ Mejor rendimiento global y escalabilidad.  
- ✅ Descarga más rápida para usuarios móviles.  
- ⚠️ Costos variables y necesidad de permisos correctos.

---

## ADR-SW-006: Autenticación y autorización
**Estado:** Propuesto  
**Fecha:** 2025-10-25  

### Contexto
El sistema debe permitir acceso restringido a administradores e inversores.

### Alternativas consideradas
- Autenticación local (JWT)  
- OAuth2 externo  
- SSO corporativo  

### Decisión
Implementar **autenticación local con JWT** y roles: visitante, inversor y administrador.

### Consecuencias
- ✅ Implementación rápida y control interno.  
- ⚠️ Requiere gestión segura de tokens y contraseñas (bcrypt, expiración).

---

## ADR-SW-007: Responsividad y soporte móvil
**Estado:** Propuesto  
**Fecha:** 2025-10-25  

### Contexto
Gran parte del público usará dispositivos móviles para consultar el catálogo.

### Alternativas consideradas
- Web responsiva  
- PWA  
- App nativa  

### Decisión
Diseñar **PWA (Progressive Web App)** para cubrir móviles sin desarrollo adicional.

### Consecuencias
- ✅ Accesible offline y desde pantallas táctiles.  
- ⚠️ Limitaciones frente a una app nativa.

---

## ADR-SW-008: Despliegue e infraestructura
**Estado:** Propuesto  
**Fecha:** 2025-10-25  

### Contexto
El sistema debe estar disponible, escalable y seguro.

### Alternativas consideradas
- Servidor local  
- Nube (AWS, GCP)  
- Híbrido  

### Decisión
Usar **infraestructura cloud (AWS/GCP)**: EC2, RDS, S3, CloudFront.

### Consecuencias
- ✅ Alta disponibilidad y backups automáticos.  
- ⚠️ Requiere manejo DevOps (CI/CD, variables seguras, logs).

---

## ADR-SW-009: Versionamiento de API
**Estado:** Propuesto  
**Fecha:** 2025-10-25  

### Contexto
El API debe evolucionar sin romper compatibilidad con clientes antiguos.

### Alternativas consideradas
- Sin versionar  
- Versionamiento por encabezado  
- Versionamiento por URL  

### Decisión
Versionar **por URL** (`/api/v1/`, `/api/v2/`) y documentar con Swagger.

### Consecuencias
- ✅ Compatibilidad hacia atrás y claridad.  
- ⚠️ Mayor mantenimiento de versiones previas.

---

## ADR-SW-010: Monitorización y logging
**Estado:** Propuesto  
**Fecha:** 2025-10-25  

### Contexto
Se requiere supervisar funcionamiento, detectar errores y analizar tráfico.

### Alternativas consideradas
- Logging local simple  
- Suite propia (Prometheus + Grafana)  
- Servicio externo (Datadog)  

### Decisión
Usar **Prometheus + Grafana** para métricas y logs centralizados.

### Consecuencias
- ✅ Mejor observabilidad y alertas tempranas.  
- ⚠️ Requiere configuración inicial y políticas de retención de datos.
