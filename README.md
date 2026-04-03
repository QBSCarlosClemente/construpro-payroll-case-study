# 🏗️ ConstruPro — Sistema de Nómina Constructora

> **Case Study** · Documentación de arquitectura y decisiones técnicas. No contiene código fuente por razones de confidencialidad.

![Status](https://img.shields.io/badge/Status-En_Producción-brightgreen)
![Industry](https://img.shields.io/badge/Industry-Construcción_·_Nómina-blue)
![Stack](https://img.shields.io/badge/Stack-.NET_Core_·_SQL_Server-orange)

---

## El Problema

Empresas constructoras con múltiples obras simultáneas gestionando nómina de forma manual:

- Costeo de mano de obra disperso sin visibilidad por proyecto
- Control de asistencias manual sin diferenciación por obra
- Fondos de prestaciones IMSS calculados de forma aproximada
- Proyección financiera inexistente para planear flujo de caja

## La Solución

Sistema integral que costea mano de obra por proyecto, genera fondos automáticos IMSS/SAR/INFONAVIT y proyecta nómina a 3 meses.

### Alcance
- **15+ módulos** · **7 semanas** de desarrollo · Sistema Web Cloud Ready

### Stack Tecnológico
`.NET Core` · `SQL Server` · `Entity Framework` · `Windows Server` · `IIS`

---

## Decisiones Arquitectónicas Clave

### Costeo Real por Obra
Lista de raya por proyecto con prestaciones sociales, laborales e IVA de subcontratistas incluido. Cada empleado puede estar asignado a múltiples obras con distribución de horas.

### Generación Automática de Fondos
Provisiones calculadas para IMSS, SAR, INFONAVIT, aguinaldo, vacaciones y prima. Pasivo laboral real visible para el administrador.

### Proyección Financiera a 3 Meses
Algoritmo predictivo basado en plantilla actual, obras activas e histórico de asistencias para anticipar egresos de nómina.

### Gestión IMSS Integrada
Altas, bajas y modificaciones de sueldo con generación de archivos SUA — cumplimiento automatizado.

---

*Case study completo en desarrollo — documentación de arquitectura detallada próximamente.*

## Autor

**Carlos Clemente Olivares** · Senior Software Engineer
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Clemente-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/carlosclemente-qbs/)
