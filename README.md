# 🏭 AI-Driven Predictive Maintenance Architecture (Hybrid Edge-Cloud + RAG)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)]()

> **Инновационная эталонная архитектура** для предиктивного обслуживания промышленного оборудования.
> Объединяет **Edge AI**, **RAG (Retrieval-Augmented Generation)** и **Цифрового двойника** для диагностики без физических датчиков.

---

## 🚀 О Проекте

Этот репозиторий содержит полную реализацию системы Predictive Maintenance (PdM), которая решает главные проблемы индустрии: высокую стоимость внедрения, отсутствие размеченных данных о поломках и сложность интерпретации решений ИИ.

### 💡 В чем инновация?
В отличие от классических решений, эта архитектура предлагает три ключевых улучшения:

1.  **🧪 Simulation-First Approach (Digital Twin):**
    *   Вам **не нужны физические датчики** для старта. Встроенный физический движок генерирует реалистичные сигналы вибрации и температуры, эмулируя как нормальную работу, так и редкие сценарии поломок (дисбаланс, износ подшипников).
2.  **🧠 RAG-Powered Diagnostics:**
    *   Система не просто говорит "Аномалия!". Используя **RAG (Retrieval-Augmented Generation)**, она анализирует технические мануалы и историю ремонтов, выдавая оператору понятный диагноз на естественном языке: *"Обнаружен дефект частоты 120Гц. Вероятная причина: износ внешнего кольца подшипника. Рекомендация: Замена узла Б."*
3.  **⚡ Intelligent Edge Filtering:**
    *   Оптимизированный поток данных. На периферии (Edge) работают легкие модели, отправляющие в облако только агрегированные признаки или сырые данные **только в момент аварии**. Экономия трафика до 95%.

---

## 🏗 Архитектура Системы

Система построена по принципу гибридного облака (Hybrid Cloud) с четким разделением ответственности.

```mermaid
graph TD
    subgraph Simulation ["🏭 Layer 1: Digital Twin (No Sensors)"]
        S[Physics Engine & Fault Injector] -->|MQTT Stream| E
    end
    subgraph Edge ["📡 Layer 2: Edge Gateway"]
        E[Feature Extraction (FFT/RMS)] --> M[Lightweight Anomaly Detector]
        M -->|Smart Filter: Features vs Raw| K
    end
    subgraph Cloud ["☁️ Layer 4: Cloud Core"]
        K[Kafka Bus] --> DB[(TimescaleDB)]
        K --> S3[(MinIO: Raw Waveforms)]
        DB --> A[AI Agent & RAG]
    end
    subgraph Intelligence ["🧠 Layer 5: RAG & LLM"]
        A --> V[(Vector DB: Manuals)]
        A --> L[LLM Diagnosis Generator]
    end
    subgraph Visual ["📊 Layer 6: Dashboard"]
        L --> G[Grafana / Reports]
    end
    style S fill:#fff3cd,stroke:#ffecb5
    style M fill:#d1e7dd,stroke:#badbcc
    style A fill:#e2e3e5,stroke:#d3d6d8
