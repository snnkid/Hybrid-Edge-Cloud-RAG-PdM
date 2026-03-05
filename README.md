# 🏭 Next-Gen Predictive Maintenance: Hybrid Edge-Cloud Architecture with RAG

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Architecture](https://img.shields.io/badge/architecture-Hybrid_Edge_Cloud-orange.svg)]()
[![AI](https://img.shields.io/badge/AI-RAG__enabled-purple.svg)]()

> **Архитектурное решение нового поколения** для предиктивного обслуживания (PdM).
> Устраняет ключевые недостатки современных систем: отсутствие объяснимости, перегрузку каналов данными и статичность моделей.
> Включает встроенный симулятор для валидации архитектуры без физического оборудования.

---

## 🚀 Проблема и Решение

Традиционные системы Predictive Maintenance сталкиваются с тремя критическими ограничениями, которые снижают их эффективность в реальном производстве:

| ❌ Недостаток текущих решений | ✅ Наше архитектурное решение |
| :--- | :--- |
| **1. Эффект «Черного ящика»**<br>Модель предсказывает отказ, но не объясняет причину. Оператор не доверяет ИИ и игнорирует алерты. | **🧠 RAG-Powered Explainability**<br>Интеграция Retrieval-Augmented Generation. Система сопоставляет аномалии с технической документацией и историей ремонтов, выдавая диагноз на естественном языке: *«Дисбаланс ротора (частота 1x). Проверьте крепление узла А»*. |
| **2. Data Swamping (Перегрузка)**<br>Попытка передать все сырые данные (вибрация 20кГц) в облако ведет к огромным затратам на bandwidth и задержкам. | **⚡ Intelligent Edge Filtering**<br>Гибридная обработка. На Edge вычисляются признаки (FFT, RMS) и работает легкая модель. В облако летят только агрегированные метрики. Сырой сигнал передается **только** при детектировании аномалии. Экономия трафика до 95%. |
| **3. Concept Drift (Деградация)**<br>Оборудование изнашивается, и распределение данных меняется. Статичные модели теряют точность через несколько месяцев. | **🔄 Self-Healing MLOps Loop**<br>Автоматический мониторинг статистического дрейфа. При изменении распределения данных система автоматически триггерит дообучение модели на новых данных и обновляет веса на Edge-устройствах без простоя. |

---

## 💡 Ключевые особенности

*   **🔍 Полная объяснимость (Explainable AI):** Диагностика подкрепляется цитатами из мануалов и похожими кейсами из базы знаний.
*   **📉 Оптимизированный поток данных:** Архитектура «Edge-First» минимизирует нагрузку на сеть и облачное хранилище.
*   **🛡️ Устойчивость к дрейфу данных:** Система адаптируется к старению оборудования автоматически.
*   **🧪 Simulation-Ready:** Встроенный модуль цифрового двойника позволяет тестировать сценарии поломок и валидировать архитектуру **без наличия физических датчиков**.

---

## 🏗 Архитектура Системы

Система реализует паттерн **Hybrid Edge-Cloud** с конвейером RAG для интеллектуального анализа.

```mermaid
graph TD
    subgraph Simulation ["Layer 1: Digital Twin Simulator"]
        S[Physics Engine & Fault Injector] -->|MQTT Stream| E
    end
    subgraph Edge ["Layer 2: Intelligent Edge"]
        E[Feature Extraction & Buffer] --> M[Local Anomaly Detector]
        M -->|Smart Router| K
    end
    subgraph Cloud ["Layer 3: Cloud Core"]
        K[Kafka Event Bus] --> DB[(Time-Series DB)]
        K --> S3[(Object Storage: Raw Waves)]
        DB --> D[Drift Detector]
        DB --> A[Diagnosis Agent]
    end
    subgraph Intelligence ["Layer 4: RAG & LLM"]
        A --> V[(Vector DB: Manuals/Logs)]
        A --> L[LLM Reasoning Engine]
        D -->|Retrain Trigger| T[Model Trainer]
        T -->|Update Weights| M
    end
    subgraph Visual ["Layer 5: Operations"]
        L --> G[Grafana Dashboard]
        L --> R[Actionable Reports]
    end
    
    style S fill:#fff3cd,stroke:#ffecb5
    style M fill:#d1e7dd,stroke:#badbcc
    style A fill:#e2e3e5,stroke:#d3d6d8
    style L fill:#f8d7da,stroke:#f5c2c7
