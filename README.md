# PDF Question-Answering Bot

Учебный проект Foundation: загрузить PDF, проиндексировать его содержимое и отвечать на вопросы с опорой на найденные фрагменты. UI — Streamlit, orchestration и retrieval — LangChain, векторное хранилище — Chroma, LLM — DeepSeek.

## Цель проекта

Понять полный цикл RAG на небольшом приложении:

1. Пользователь загружает PDF.
2. Приложение извлекает текст и метаданные страниц.
3. Текст делится на chunks.
4. Локальная Ollama embedding-модель превращает chunks в векторы.
5. Chroma сохраняет векторы и метаданные.
6. По вопросу пользователя retriever выбирает подходящие chunks.
7. LangChain передаёт вопрос и найденный контекст DeepSeek.
8. UI показывает ответ и источники, чтобы можно было проверить grounding.

## Текущий каркас

Каталоги в `app/` пока оставлены пустыми как ориентир по слоям. Реализуй файлы и методы самостоятельно, затем присылай на review.

```text
app/
├── core/
│   └── config.py                 # настройки и чтение .env
├── providers/
│   ├── llm_provider.py           # создание DeepSeek chat model
│   └── vector_store_provider.py  # создание Chroma vector store
├── retrieval/
│   ├── pdf_loader.py             # загрузка PDF и метаданные страниц
│   ├── text_splitter.py          # разбиение документов на chunks
│   ├── indexing.py               # embeddings и запись в Chroma
│   └── retriever.py              # поиск релевантных chunks
├── services/
│   ├── ingestion_service.py      # сценарий загрузки и индексации PDF
│   └── qa_service.py             # сценарий вопроса и ответа
└── ui/
    └── streamlit_app.py          # пользовательский интерфейс

data/
├── uploads/                      # локальные загруженные PDF (не коммитить)
└── chroma/                       # локальное постоянное хранилище (не коммитить)
```

Поток обработки:

```text
Streamlit UI
  ├── upload PDF → ingestion_service → loader → splitter → embeddings → Chroma
  └── ask question → qa_service → retriever → prompt + context → DeepSeek → answer + sources
```

На старте отдельный FastAPI слой не нужен: Streamlit и есть интерфейс проекта. Сначала добейся понятного вертикального сценария; разделение на API можно добавить отдельной задачей.

## Конфигурация

В `.env` оставлены пустые поля; добавь свой DeepSeek API key локально:

```dotenv
DEEPSEEK_API_KEY=твой_ключ
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-flash
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_EMBEDDING_MODEL=embeddinggemma
CHROMA_PERSIST_DIRECTORY=./data/chroma
UPLOAD_DIRECTORY=./data/uploads
```

`.env` игнорируется Git. `.env.example` — пустой шаблон без значений и секретов. Настройки путей можно оставить локальными значениями из README и перенести в кодовые defaults, если после реализации решишь убрать эти две переменные.

> Embeddings — отдельная часть RAG: DeepSeek здесь генерирует ответы, а векторы строит локальная Ollama-модель `embeddinggemma`. Перед первым использованием установи модель командой `ollama pull embeddinggemma`; Ollama требует версии 0.11.10 или новее для этой модели. Для поиска документов и вопросов используй ту же модель и ту же версию embeddings, иначе векторы окажутся в несовместимом пространстве.

## Зависимости

- `langchain` — общие интерфейсы, prompt и runnable-композиция.
- `langchain-openai` — `ChatOpenAI` для OpenAI-совместимого DeepSeek API.
- `langchain-ollama` — локальная `OllamaEmbeddings` интеграция.
- `langchain-text-splitters` — text splitting для документов.
- `langchain-chroma` и `chromadb` — LangChain интеграция и хранилище Chroma.
- `langchain-community` и `pypdf` — PDF document loader.
- `streamlit` — UI.
- `pydantic-settings` — конфигурация из environment и `.env`.

Установи зависимости в отдельное окружение проекта:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Этапы реализации

1. Заполни и безопасно загрузи настройки; проверь, что отсутствие ключа даёт понятную ошибку.
2. Реализуй загрузку одного PDF. Сохрани номер страницы и имя файла в metadata каждого документа.
3. Выбери embeddings и проверь размер/тип результата на одном коротком тексте.
4. Разбей страницы на chunks; поэкспериментируй с размером и overlap.
5. Добавь Chroma и проверь, что после индексации поиск возвращает текст и metadata источника.
6. Собери прямой retrieval QA: question + найденный context → DeepSeek.
7. Покажи ответ и источники в Streamlit.
8. Проверь пустой/сканированный PDF, нерелевантный вопрос, пустой результат retrieval, повторную загрузку и ошибку провайдера.

Не добавляй agent в первый проход: обычная цепочка retrieval → answer проще проверить и оценить. Агент можно изучать после того, как базовый RAG работает.

## Команды после реализации UI

```bash
streamlit run app/ui/streamlit_app.py
```
