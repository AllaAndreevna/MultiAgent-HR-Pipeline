# HR Helper Pipeline — Intelligent Multi-Agent System for Resume Analysis

## 📄🔍🤖 Автоматизированная система анализа резюме, принятия решений и генерации email-черновиков

**HR Helper Pipeline** — это интеллектуальный мультиагентный конвейер, построенный на Google ADK (Agent Development Kit).  
Он автоматизирует процесс обработки резюме:

- анализ PDF и текстовых файлов  
- принятие решений согласно критериям вакансии  
- запись данных в Google Sheets  
- создание email-черновиков в Gmail

---

# 📐 Архитектура системы

## 🧠 ResumeAnalyzerAgent
**Функция:** анализ PDF/текста, извлечение опыта, навыков, образования и проектов.  
Использует инструмент `parse_resume`.


---

## ⚖️ DecisionAgent
**Функция:** оценка соответствия кандидата требованиям вакансии и запись результата в Google Sheets.

**Критерии оценки (пример):**
- Python 1+ год  
- PyTorch / TensorFlow  
- Высшее техническое образование  
- Практический опыт AI/ML

Запись выполняется через инструмент `add_candidate_to_sheet_tool`.

**Пример получаемой таблицы Google Sheets с кандидатами:**
![photo_2025-11-23_12-37-46](https://github.com/user-attachments/assets/70188b36-3bec-4842-9b10-5ed4fb480004)


---

## 📧 EmailAgent
**Функция:** генерация email-черновиков для кандидатов на основе решения HR-агента.  
Работает через `create_gmail_draft_tool`.

**Пример создаваемых email-черновиков в соответствии с заявками:**
![photo_2025-11-23_12-41-27](https://github.com/user-attachments/assets/68336e8e-581b-49d6-8b11-422b93d27c07)
<img width="1689" height="901" alt="image" src="https://github.com/user-attachments/assets/db3c16b8-7ece-414b-bb84-16a7f7c77055" />


---

# 🔗 Архитектурная схема

![Диаграмма без названия drawio](https://github.com/user-attachments/assets/ea65c5f6-a3d9-47da-8d3c-32839f278595)# HR Helper Pipeline — Intelligent Multi-Agent System for Resume Analysis


---

# 🛠️ Используемые технологии

### Google ADK
- SequentialAgent pipeline  
- AgentTool / FunctionTool  
- LLM модели Gemini 2.5  

### Google Sheets API
- Добавление строк  
- Генерация ID  
- Ведение базы кандидатов  

### Gmail API
- Генерация писем  
- Создание черновиков  
- Base64-кодирование  

### PDF Parsing
- считывание PDF файла
- Работа с base64  
- Регулярные выражения для очистки и анализа текста  

---

# 🚀 Запуск

1. Добавить `GOOGLE_API_KEY` в Secrets Kaggle
2. Указать свои:
   - путь к service-account JSON  
   - spreadsheet ID  
   - токен Gmail  
4. Запустить ноутбук:

```python

runner = InMemoryRunner(agent=root_agent)
response = await runner.run_debug(
    "Проанализируй это резюме: Меня зовут Василий Игоревич, почта abcabc@gmail.com, опыт 5 лет, высшее образование ФКН ВШЭ, участвовала в проекте по компьютерному зрению и работала в Авито."
)
```
```python
with open("/kaggle/input/sample/Chernova_Alla_resume.pdf", "rb") as f:
    pdf_base64 = base64.b64encode(f.read()).decode()

prompt = f"""
Вот резюме в PDF формате (в base64).
Проанализируй его.

{pdf_base64}
"""

response = await runner.run_debug(prompt)
```


