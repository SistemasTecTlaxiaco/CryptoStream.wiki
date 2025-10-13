#  Manifiesto de Viabilidad
**Proyecto:** Plataforma Descentralizada para Creadores de Contenido  
**Fecha:** 07/10/2025  
**Equipo:** *(CryptoStream)*  

---

##  1. Objetivo SMART Refinado

**Objetivo actual:**  
Desarrollar una plataforma descentralizada que permita a los creadores de contenido registrar, proteger y monetizar sus obras digitales mediante contratos inteligentes en la red Soroban/Stellar.  

**Objetivo SMART refinado:**  
Diseñar e implementar, en un periodo de **8 semanas**, una plataforma descentralizada que permita a los creadores **registrar, administrar y comercializar su contenido digital** mediante contratos inteligentes en Soroban (Stellar), integrando funciones de **registro, autenticación, trazabilidad, compensación y control de derechos de autor**, a través de un frontend conectado al contrato desplegado en testnet, desarrollado por un equipo de **3 integrantes**.  

### Desglose SMART
- **S (Específico):** Crear una dApp que permita registrar, consultar, modificar y eliminar contenido digital en blockchain.  
- **M (Medible):** El sistema será exitoso si logra registrar y gestionar al menos 5 contenidos y 3 creadores con trazabilidad completa y validación en testnet.  
- **A (Alcanzable):** El equipo cuenta con conocimientos en Rust, Soroban, Stellar SDK y herramientas como GitHub y Visual Studio Code.  
- **R (Relevante):** Promueve la transparencia, propiedad intelectual y compensación justa en entornos digitales.  
- **T (Tiempo):** Entregable funcional en un periodo máximo de 8 semanas.  

---

##  2. Análisis de Viabilidad Técnica

| **Aspecto** | **Descripción** |
|--------------|----------------|
| **Lenguajes y herramientas** | Rust (contrato inteligente), Soroban SDK, Visual Studio Code, GitHub, Ubuntu 24.04.1 LTS, Stellar Testnet. |
| **Infraestructura** | Red de prueba de Stellar (testnet) para el despliegue de contratos inteligentes. |
| **Riesgos técnicos** | Curva de aprendizaje en Rust y Soroban, posibles errores en el almacenamiento persistente o en la conexión con el entorno de prueba. |
| **Soluciones** | Uso de documentación oficial de Soroban y Stellar SDK, pruebas locales con `cargo test`, y despliegue progresivo en testnet. |
| **Evidencia** | Ejecución exitosa del contrato `hello_world.wasm` en Soroban testnet y pruebas de invocación desde el laboratorio Stellar. |

**Conclusión técnica:**  
El proyecto es técnicamente viable ya que utiliza herramientas estables y de código abierto. Las pruebas en el entorno Soroban testnet validan la correcta interacción entre contratos inteligentes y funciones de registro de contenido.

---

##  3. Análisis de Viabilidad Operativa

| **Aspecto** | **Descripción** |
|--------------|----------------|
| **Roles** | Desarrollador backend (contrato inteligente), desarrollador frontend, documentador y diseñador de arquitectura. |
| **Plazos** | Desarrollo modular semanal: 1) Contrato inteligente → 2) Pruebas locales → 3) Despliegue en testnet → 4) Integración y documentación. |
| **Riesgos operativos** | Descoordinación entre las tareas del equipo o errores de integración entre frontend y contrato. |
| **Soluciones** | Uso de GitHub Projects, control de versiones, y reuniones semanales de avance. |
| **Recursos requeridos** | Computadoras personales, acceso a internet, entornos de desarrollo gratuitos y testnet pública de Stellar. |

**Conclusión operativa:**  
La organización modular y la asignación clara de responsabilidades permiten cumplir los objetivos dentro del plazo, garantizando un flujo de trabajo estable y colaborativo.

---

##  4. Análisis de Viabilidad Económica

| **Aspecto** | **Descripción** |
|--------------|----------------|
| **Costo directo** | $0 (todas las herramientas son gratuitas y de código abierto). |
| **Recursos** | Soroban SDK, Stellar Testnet, GitHub, Visual Studio Code, Node.js. |
| **Valor generado** | Contribuye a la formación profesional del equipo en blockchain, contratos inteligentes y Web3. |
| **Riesgos económicos** | Ninguno significativo (solo inversión de tiempo). |
| **Soluciones** | Mantener uso de herramientas libres y redes de prueba. |

**Conclusión económica:**  
El proyecto es económicamente viable, no requiere inversión monetaria y genera alto valor formativo y tecnológico.

---

## 5. Conclusión General

La **plataforma descentralizada para creadores de contenido** basada en **Soroban (Stellar)** es viable técnica, operativa y económicamente.  
El proyecto aprovecha el potencial de los contratos inteligentes para garantizar **transparencia, trazabilidad y compensación justa**, integrando la tecnología blockchain con fines creativos y académicos. Su implementación refuerza la autonomía de los creadores y demuestra la aplicabilidad de Stellar en la gestión de derechos digitales dentro de la economía Web 3.0.
