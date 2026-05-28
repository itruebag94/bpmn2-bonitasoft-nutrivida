# Automatización de Procesos de Negocio (BPMN 2.0) con Bonita Soft — NutriVida

Este repositorio contiene el modelado, diseño y lógica de ejecución para la automatización del proceso de negocio de **NutriVida Digital**. Utilizando la suite **Bonita Soft**, se migró la operación desde un modelo transaccional estático (AS-IS) hacia un ecosistema digital optimizado y escalable (TO-BE) bajo el estándar internacional **BPMN 2.0**.

## 📊 Problema Operativo y Enfoque Estratégico
El diagnóstico inicial de NutriVida reveló la necesidad imperante de evolucionar hacia planes nutricionales personalizados y predictivos. Para soportar este crecimiento de forma consistente y predecible sin disparar los costos operativos, se diseñó una arquitectura donde el proceso de negocio es el orquestador central.

Este flujo automatizado en Bonita Soft resuelve:
1. **Consistencia Operativa:** Garantiza que cada nuevo usuario pase por las mismas reglas de validación clínica y nutricional.
2. **Reducción de Fricciones:** Conecta las tareas del usuario con las compuertas lógicas automatizadas del sistema.
3. **Escalabilidad:** Permite un crecimiento exponencial de usuarios asegurando que la gestión de pedidos y asignación de planes sea gestionada de forma eficiente por los distintos actores (Lanes).

## 🛠️ Arquitectura del Proceso (BPMN 2.0)

El diagrama implementado define una coreografía de procesos estructurada visualmente mediante carriles de responsabilidad (*Lanes*) para asegurar una separación clara de funciones:

![Modelo de Proceso TO-BE en Bonita Soft](Proceso_en_Bonita%20BPMN.png)

### Componentes Técnicos Implementados en Bonita:
* **Business Data Model (BDM):** Definición de variables de negocio persistentes para modelar de forma relacional los datos del cliente, sus restricciones médicas (diabetes, hipertensión, etc.) y el estado de sus solicitudes.
* **Contratos y Formularios de UI:** Diseño de contratos de entrada estrictos vinculados a formularios interactivos en el *UI Designer* de Bonita para capturar y validar la información en las tareas humanas.
* **Compuertas Lógicas (Gateways):** Implementación de compuertas exclusivas e inclusivas para enrutar dinámicamente el flujo según el perfil clínico del cliente y sus decisiones de compra.
* **Orquestación de Actores:** Mapeo de perfiles organizacionales (Clientes, Administradores, Especialistas en Nutrición) para la asignación dinámica de tareas en la bandeja de entrada del portal de Bonita.

## 🚀 Instrucciones de Importación y Despliegue

Para auditar, modificar o ejecutar este proceso en tu entorno de desarrollo:

1. **Requisitos Previos:**
   - Tener instalado **Bonita Studio** (versión compatible con el desarrollo 2026).

2. **Importar el Proyecto:**
   - Abre Bonita Studio.
   - Ve a `File > Import > BOS archive...`
   - Selecciona el archivo `nutrivida_bpmn_bonita_20260503.bos` de este repositorio.

3. **Configuración del Entorno:**
   - Revisa la pestaña de **Organization** para validar la estructura de actores preconfigurada.
   - Despliega el modelo de datos desde el menú `Development > Business Data Model`.

4. **Ejecución Local:**
   - Haz clic en el botón **Run** (icono de play) para compilar el proceso, desplegar el BDM localmente e iniciar la simulación en el Bonita Portal.

---
*Este proyecto forma parte de la Estrategia Integral de Transformación Digital de Procesos dentro del programa de Máster. Diseñado colaborativamente para demostrar la viabilidad de arquitecturas BPMS en entornos empresariales de salud y bienestar.*