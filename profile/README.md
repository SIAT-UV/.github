<div align="center">

  <h1>🚦 SIAT: Sistema de Información de Accidentes de Tránsito</h1>
  <h3>Visualización de Datos y Puntos de Calor para la Seguridad Vial en Tuluá</h3>

  <p>
    Una plataforma tecnológica diseñada para transformar datos de accidentalidad en decisiones estratégicas.
    Permite a las entidades de control identificar <b>zonas de alto riesgo (Heatmaps)</b> y optimizar la prevención de accidentes.
  </p>

  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=google-maps&logoColor=white" alt="Google Maps" />
  <img src="https://img.shields.io/badge/Data_Science-Clustering-orange?style=for-the-badge" alt="Clustering" />

</div>

---

## 🎯 El Problema y Nuestra Solución

La accidentalidad en ciudades intermedias como Tuluá requiere análisis precisos, no suposiciones. **SIAT** soluciona la falta de visualización de datos críticos:

* **🔴 Puntos de Calor (Heatmaps):** Graficamos la densidad de accidentes en tiempo real sobre el mapa de la ciudad.
* **📊 Toma de Decisiones:** Las entidades gubernamentales pueden ver *exactamente* dónde intervenir (poner semáforos, señalización o agentes) basándose en datos reales.
* **🤖 Agrupamiento Inteligente:** Utilizamos algoritmos de Clustering para detectar intersecciones peligrosas automáticamente.

---

## 🚀 Explora el Código (Arquitectura Microservicios)

El sistema está desacoplado para asegurar escalabilidad y mantenimiento. Accede a los repositorios aquí:

| 🎨 **FRONTEND (Interfaz)** | ⚙️ **BACKEND (Lógica & API)** |
| :--- | :--- |
| Interfaz interactiva, Mapas y UX responsiva. | API REST, Gestión de Datos y Algoritmos. |
| <a href="https://github.com/SIAT-UV/SIAT-FRONTEND">**Ver Repositorio Frontend ➡️**</a> | <a href="https://github.com/SIAT-UV/SIAT-BACKEND">**Ver Repositorio Backend ➡️**</a> |

---

## 🛠️ Stack Tecnológico Completo

Este sistema utiliza una arquitectura moderna Full Stack:

```mermaid
graph LR
    User((Usuario/Entidad)) -->|Visualiza| Front[React + Google Maps API]
    Front -->|Solicita Datos JSON| API[Django REST Framework]
    API -->|Consulta| DB[(Base de Datos)]
    API -->|Procesa| Cluster[Algoritmo de Clustering]
    Cluster -->|Retorna Zonas| Front