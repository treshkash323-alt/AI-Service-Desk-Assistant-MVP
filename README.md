# AI Service Desk Assistant

## Multiagent AI System for Corporate IT Support

Демонстрационный MVP мультиагентной AI-системы для анализа обращений корпоративных пользователей, контроля качества технической поддержки и помощи системным администраторам.

---

# Основные возможности

- анализ IT-инцидентов;
- оценка критичности;
- анализ качества технической поддержки;
- рекомендации для системных администраторов;
- audit-report;
- контроль качества AI-pipeline;
- structured output;
- explainability и transparency подход.

---

# Архитектура агентов

Система построена по мультиагентному pipeline:

1. Request Analyst
2. Priority & Risk Evaluator
3. Support Quality Auditor
4. SysAdmin Advisor
5. Finalizer
6. Audit Controller

---

# Поддерживаемые сценарии

- VPN incidents
- Account & authorization problems
- Network incidents
- Outlook & communication issues
- Security/phishing incidents
- File access problems
- Remote access issues
- HVAC/BMS engineering incidents

---

# Структура проекта

```text
docs/
prompts/
scenarios/
reports/
tests/
notes/