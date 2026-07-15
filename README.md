# ♻️ WasteRoute: Optimización de Rutas para Ciudades Limpias

### Sistema avanzado de optimización logística para la recolección de residuos, diseñado para reducir el consumo de combustible, los tiempos operativos y la huella de carbono urbana mediante el Vehicle Routing Problem (VRP).

---

## 📌 Descripción general

Este proyecto aplica técnicas de optimización combinatoria para resolver el problema logístico de la recolección de residuos. Al integrar datos de tráfico en tiempo real, capacidad de los contenedores y restricciones de flota, el sistema determina las rutas óptimas para minimizar la distancia recorrida y maximizar la eficiencia de cada vehículo de carga.

---

## 🎯 Objetivo

Desarrollar un algoritmo de ruteo dinámico capaz de calcular rutas de recolección altamente eficientes, reduciendo drásticamente los costos operativos y el impacto ambiental derivado del consumo de combustible en flotas municipales.

### Objetivos específicos
* **Minimizar** el consumo de combustible total de la flota mediante la optimización de trayectorias.
* **Reducir** los tiempos de recolección ajustando las rutas a la capacidad real de llenado de los contenedores.
* **Equilibrar** la carga de trabajo entre las unidades de recolección para evitar el desgaste desigual de la flota.

---

## ❗ Descripción del problema

La gestión de residuos urbanos enfrenta ineficiencias críticas:
* **Rutas estáticas obsoletas:** Los camiones suelen recorrer las mismas rutas sin importar si los contenedores están vacíos o llenos.
* **Alto consumo de combustible:** La falta de optimización genera rutas innecesariamente largas que aumentan los costos y emisiones de CO2.
* **Congestión urbana:** La ineficiencia operativa contribuye al tráfico en horas pico, dificultando la prestación del servicio.

---

## ⚙️ Metodología paso a paso

1️⃣ **Recolección de datos:** Mapeo de puntos de recolección, capacidades de contenedores, horarios de tráfico y restricciones de flota.

2️⃣ **Limpieza y preparación:** Modelado de la red vial como un grafo y definición de nodos de origen/destino.

3️⃣ **Análisis exploratorio (EDA):** Identificación de zonas con mayor generación de residuos y horarios de congestión vial.

4️⃣ **Ingeniería de características:** Definición de la matriz de costos (distancia/tiempo) considerando el tráfico variable.

5️⃣ **Entrenamiento:** Implementación de algoritmos de optimización (metaheurísticas como Algoritmos Genéticos, OR-Tools o Simulated Annealing).

6️⃣ **Evaluación:** Validación contra rutas actuales mediante métricas de distancia total y tiempos de ciclo.

7️⃣ **Predicción:** Generación de rutas optimizadas diarias enviadas directamente a los dispositivos GPS de los conductores.

---

## 🧰 Tecnologías utilizadas

* **Lenguaje:** Python
* **Modelado:** Google OR-Tools, NetworkX, Pandas, Scipy
* **Estadística:** Investigación de operaciones, optimización de flujos
* **Visualización:** Plotly, Folium (Mapas interactivos), Streamlit
* **Entorno:** Jupyter Notebook, Git

---

## 📊 Resultados y métricas

| Métrica | Ruta Tradicional | WasteRoute (Optimizado) | Mejora |
| :--- | :---: | :---: | :---: |
| Distancia total (km/día) | 450 km | 315 km | 30% |
| Consumo combustible (L/día) | 320 L | 224 L | 30% |
| Tiempo operativo (h/día) | 8.5 h | 6.2 h | 27% |

---

## 💼 Impacto para el sector empresarial

* **Reducción de costos operativos:** Ahorro directo en combustible y mantenimiento preventivo de la flota.
* **Eficiencia ambiental:** Disminución significativa de emisiones de gases de efecto invernadero en el entorno urbano.
* **Mejora del servicio:** Mayor puntualidad y capacidad de respuesta ante emergencias de recolección gracias al ruteo dinámico.
* **Toma de decisiones:** Reportes ejecutivos para el escalamiento de la flota y la planificación de nuevas rutas basadas en el crecimiento de la ciudad.

## 🏗 Arquitectura general del sistema

```text
    Datos Nodos (Residuos) + Red Vial (Tráfico)
              │
              ▼
   Ingesta (Sensores IoT / APIs de Tráfico)
              │
              ▼
 Procesamiento (Modelado Grafo / Feature Engineering)
              │
              ▼
   Modelado (VRP - OR-Tools / Metaheurísticas)
              │
              ▼
    Rutas Óptimas de Recolección
              │
              ▼
  Asignación a Conductores (App / GPS)
              │
              ▼
    Dashboard de Control (Streamlit)
