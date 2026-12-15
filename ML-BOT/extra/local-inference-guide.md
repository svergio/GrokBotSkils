# Локальный запуск LLM: практический гайд

Здесь разобрано, как запускать модели с открытыми весами (файлы GGUF) на своём железе обычными, широко используемыми инструментами. **Свой самописный чат-интерфейс для этого не нужен.** Стандартный раннер (llama.cpp, llama-swap, Ollama, LM Studio) плюс стандартный фронтенд (встроенный чат llama-server, Open WebUI, SillyTavern, чат LM Studio) загрузят и запустят любой GGUF как есть, включая community-файнтюны и аблитированные/uncensored-модели. Фронтенд просто отправляет твои сообщения модели и показывает ответ; что модель ответит, зависит от самой модели.

Во всех командах стоят плейсхолдеры: `/models/model.gguf`, `YOUR_API_KEY`, `ORG/REPO`. Подставь свои значения.

---

## 1. Выбор раннера

*Раннер* загружает модель и отдаёт её наружу, обычно через OpenAI-совместимый HTTP API (`/v1/chat/completions`).

| Раннер | Что это | Когда брать |
|---|---|---|
| **llama.cpp** (`llama-server`) | Движок инференса на C/C++ для GGUF, с OpenAI-совместимым сервером и встроенным чатом («Llama Chat»). | Максимальный контроль над памятью, офлоадом, KV-кэшем и шаблонами. Основа большинства других инструментов. |
| **llama-swap** | Небольшой прокси перед `llama-server` (или любым OpenAI-совместимым сервером). По полю `model` в запросе сам запускает нужную модель и подменяет её, настраивается одним `config.yaml`. | Несколько моделей на одной машине с автоматическим переключением. |
| **Ollama** | Простой установщик и каталог моделей; OpenAI-совместимый API на порту 11434 (`http://localhost:11434/v1`). | Быстрый старт с минимумом настроек. |
| **LM Studio** | Десктопное GUI-приложение: браузер моделей, чат и локальный OpenAI-совместимый сервер (порт по умолчанию 1234). После скачивания моделей работает офлайн. | Тем, кто предпочитает GUI. |
| **vLLM** | Сервер с высокой пропускной способностью, в основном для GPU с большим объёмом VRAM и многих параллельных пользователей. | Серверы и многопользовательские деплои, а не обычный десктоп с одной видеокартой. |

Документация: [llama.cpp](https://github.com/ggml-org/llama.cpp), [README llama-server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md), [llama-swap](https://github.com/mostlygeek/llama-swap), [Ollama: OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility), [сервер LM Studio](https://lmstudio.ai/docs/developer/core/server), [LM Studio офлайн](https://lmstudio.ai/docs/app/offline), [vLLM OpenAI-совместимый сервер](https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/).

### Основы llama.cpp

```bash
llama-server -m /models/model.gguf --port 8080 -ngl 99 -c 8192
```

- `-m` — файл модели, `-ngl` — сколько слоёв выгрузить на GPU (`99`/`all` — всё, что влезет), `-c` — размер контекста.
- Учти: в текущем README llama-server порт по умолчанию указан как **9931**, хост по умолчанию — `127.0.0.1`. Задавай `--port` явно, чтобы точно знать, где он слушает.
- В новых версиях llama.cpp есть и объединённая команда `llama serve`.

### Основы llama-swap

llama-swap читает `config.yaml`, при запросе с именем модели запускает нужный бэкенд и выгружает/загружает модели. Полезные опции (см. [config.example.yaml](https://github.com/mostlygeek/llama-swap/blob/main/docs/config.example.yaml)):

- `ttl` — выгрузить модель после N секунд простоя (`0` — не выгружать никогда).
- `groups` — какие модели могут быть загружены одновременно. `swap: true` — внутри группы одновременно работает только одна модель; `exclusive: true` — загрузка этой группы выгружает другие группы; `persistent: true` — другие группы не могут выгрузить эту.
- `apiKeys` — требовать API-ключ (см. раздел 7). По умолчанию llama-swap авторизацию **не** проверяет.
- Макросы `${env.VAR}` позволяют держать секреты и пути вне конфига.
- Веб-интерфейс на `/ui/`.

**Правило:** одна модель, простое использование — llama.cpp, Ollama или LM Studio. Несколько моделей на одной видеокарте — llama-swap перед llama-server. Много пользователей на большой GPU — vLLM.

---

## 2. Фронтенды без своих фильтров

Любой из них подключается к OpenAI-совместимому эндпоинту и показывает то, что вернула модель:

- **Встроенный чат llama-server («Llama Chat»)**: включён по умолчанию (`--ui` / `--no-ui`). Открой в браузере `http://127.0.0.1:8080/`. Больше ничего ставить не надо.
- **Интерфейс llama-swap** на `/ui/`, в нём есть Playground.
- **Open WebUI**: self-hosted веб-интерфейс, подключается к любому OpenAI-совместимому серверу. Зайди в *Settings → Connections* (раздел админа), добавь OpenAI-совместимое подключение, укажи URL `http://127.0.0.1:8080/v1` (или `http://host.docker.internal:8080/v1`, если Open WebUI в Docker) и API-ключ, если он задан. См. [Open WebUI: Llama.cpp](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-llama-cpp/). В Open WebUI есть опциональные [Filter-функции](https://docs.openwebui.com/features/functions/), которые ставит админ; в чистой установке они не нужны.
- **SillyTavern**: чат-фронтенд, популярный для ролевых чатов; поддерживает локальные бэкенды (llama.cpp, KoboldCpp, Ollama). В его документации локальные API описаны как бесплатные и «без контент-фильтра». См. [SillyTavern: API connections](https://docs.sillytavern.app/usage/api-connections/).
- **Чат LM Studio**: встроен в приложение, работает локально и офлайн.

### Подключение любого OpenAI-совместимого клиента

Укажи клиенту base URL сервера с `/v1` на конце и передай ключ:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="YOUR_API_KEY")
resp = client.chat.completions.create(
    model="my-model",
    messages=[{"role": "user", "content": "Привет!"}],
)
print(resp.choices[0].message.content)
```

Если ключ на сервере не задан, клиенты обычно всё равно требуют *какую-нибудь* строку; подойдёт любой плейсхолдер. Имя модели должно совпадать с ID, который отдаёт сервер (`GET /v1/models`); у llama-swap это ключ из `models:` в `config.yaml`.

---

## 3. Выбор кванта и как влезть в VRAM/RAM

### Типы квантов GGUF

Квантование хранит веса меньшим числом бит: файл становится меньше, качество немного падает. Из [README по квантованию llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md), для Llama-3.1-8B:

| Квант | бит/вес | размер (ГиБ) |
|---|---:|---:|
| IQ4_XS | ~4.46 | 4.17 |
| Q4_K_M | ~4.89 | 4.58 |
| Q6_K | ~6.56 | 6.14 |
| Q8_0 | ~8.50 | 7.95 |
| F16 | 16 | 14.96 |

- **Q4_K_M**: обычный дефолт, баланс размера и качества.
- **IQ4_XS**: квант с «importance matrix», чуть меньше Q4_K_M; выручает, когда до VRAM не хватает совсем немного.
- **Q8_0**: качество почти как у полной точности, размер примерно вдвое больше 4-битного.
- Размер растёт примерно пропорционально числу параметров, но точный размер файла указан на странице модели; проверь его.

### Как влезть в память

Общая память ≈ веса модели + KV-кэш (растёт с контекстом) + накладные расходы (compute-буферы и т.п.).

- `-ngl 99` кладёт на GPU столько слоёв, сколько возможно. Слои, которые не влезли, остаются на CPU и работают медленнее.
- **MoE-модели** (Mixture of Experts) на каждый токен активируют лишь несколько экспертов, поэтому веса экспертов можно держать в RAM, а attention и общие части — на GPU:
  - `--cpu-moe` (`-cmoe`): все веса экспертов в оперативке CPU.
  - `--n-cpu-moe N` (`-ncmoe N`): веса экспертов первых N слоёв в оперативке CPU; увеличивай N, пока не влезет.
  - `-ot, --override-tensor <pattern>=<buffer>`: точечное размещение конкретных тензоров.
  - MoE с офлоадом на CPU обычно медленнее, чем модель целиком на GPU, зато так большие MoE-модели работают на небольших видеокартах. Скорость сильно зависит от пропускной способности RAM и от CPU.

### Размер контекста и квантование KV-кэша

- `-c N` задаёт размер контекста. Больше контекст — больше KV-кэш.
- `--cache-type-k` / `--cache-type-v` (`-ctk` / `-ctv`) задают тип KV-кэша: `f16` (по умолчанию), `q8_0`, `q4_0` и другие.
- Квантованному KV-кэшу нужен Flash Attention; у llama.cpp `-fa` по умолчанию `auto`.
- Компромисс (по [FAQ Ollama](https://docs.ollama.com/faq), там те же типы кэша): `q8_0` занимает примерно половину памяти от `f16` при очень малой потере точности; `q4_0` — примерно четверть, с потерей от малой до средней, которая может быть заметнее на длинном контексте. Влияние зависит от модели и задачи.

```bash
llama-server -m /models/model.gguf --port 8080 -ngl 99 -c 32768 \
  -fa on -ctk q8_0 -ctv q8_0
```

### Измеряй, а не угадывай

**Любая оценка по расчёту памяти — только оценка.** Бэкенды, драйверы, compute-буферы и архитектура модели меняют реальные цифры. После загрузки проверь:

- занятую VRAM: `nvidia-smi` (NVIDIA) или инструмент твоей платформы;
- скорость: llama-server пишет в лог скорость обработки промпта и генерации, а в ответах API есть объект `timings` с `predicted_per_second` (токенов/с генерации);
- влезает ли нужный контекст: отправь длинный промпт и смотри на память.

Меняй по одной настройке за раз и записывай токены/с и VRAM.

---

## 4. Аблитированные / uncensored-модели

- **Аблитерация (abliteration)** — правка весов: исследователи обнаружили, что за отказы в основном отвечает одно «направление отказа» в активациях модели; если убрать это направление из весов, отказов становится меньше, без переобучения. См. [Labonne, «Uncensor any LLM with abliteration»](https://huggingface.co/blog/mlabonne/abliteration).
- **Файнтюн** меняет поведение обучением на данных. Uncensored-файнтюны обучают на датасетах без отказов.
- В обоих случаях на выходе обычный файл модели в том же формате. llama.cpp и другие раннеры грузят его точно так же, как оригинал; особый интерфейс не нужен.
- Аблитированные модели **всё равно могут отказывать** на некоторые запросы: правка снижает отказы, но не гарантирует их исчезновения, и качество может измениться.
- **Важен chat template.** В GGUF шаблон чата хранится в метаданных, и llama-server по умолчанию использует его через Jinja-движок (в текущих сборках `--jinja` включён по умолчанию). Если у сконвертированной или смерженной модели шаблон неправильный или его нет, ответы могут быть кривыми или странно оформленными. Переопредели шаблон через `--chat-template-file your-template.jinja`, взяв его из репозитория исходной модели.

---

## 5. Сэмплинг и thinking

### Основы сэмплинга

- **temperature**: случайность. Ниже (например, 0.2–0.6) — ответы собраннее и детерминированнее, выше — разнообразнее. По умолчанию в llama.cpp 0.8.
- **top_p**: оставить наименьший набор токенов, чьи вероятности в сумме дают p. По умолчанию 0.95.
- **top_k**: оставить только k самых вероятных токенов. По умолчанию 40.
- **min_p**: отбросить токены, чья вероятность меньше min_p × вероятность самого вероятного токена. По умолчанию 0.05.
- **presence_penalty**: штраф токенам, которые уже встречались. По умолчанию 0.

Рекомендованные значения всегда смотри в **карточке модели**: они отличаются от модели к модели и от режима к режиму.

### Thinking-модели (зависит от модели: семейство Qwen)

Модели в стиле Qwen3 по умолчанию «думают». Карточка Qwen рекомендует для thinking-режима temperature 0.6, top_p 0.95, top_k 20 и **не** использовать greedy decoding; для режима без thinking — temperature 0.7, top_p 0.8, top_k 20. См. [карточку Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B). У новых поколений Qwen может быть иначе; сверяйся с их карточками.

Чтобы выключить thinking на один запрос в llama-server, используй `chat_template_kwargs`:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "my-model",
    "messages": [{"role": "user", "content": "Скажи привет"}],
    "chat_template_kwargs": {"enable_thinking": false}
  }'
```

На стороне сервера thinking для всех запросов выключает `-rea off` / `--reasoning off`.

**Известная проблема (зависит от модели и сборки):** в некоторых сборках llama.cpp запрос с `reasoning_effort: "off"` к модели Qwen4 возвращает HTTP 500 («Conflicting thinking settings: enable_thinking=true with reasoning_effort=off»), потому что сервер всегда передаёт `enable_thinking=true`, если не сказано иное. Если передать `enable_thinking: false` (отдельно или вместе с `reasoning_effort: "off"`), всё работает. См. [issue #33743 в llama.cpp](https://github.com/ggml-org/llama.cpp/issues/33743) (на момент написания открыт). В документации llama-server сказано, что `reasoning_effort: "none"` выключает reasoning; какие значения принимает шаблон, зависит от шаблона.

**Код и агенты:** держи `presence_penalty` равным 0, если карточка модели не говорит иного. Qwen отмечает, что повышенный presence_penalty может уменьшить бесконечные повторы, но иногда приводит к смешению языков и небольшому падению качества; в коде и вызовах инструментов штрафы к тому же могут искажать точные повторяющиеся токены (отступы, идентификаторы).

---

## 6. Вызов инструментов локально

- llama-server поддерживает вызов функций в стиле OpenAI через Jinja chat template модели. В текущих сборках `--jinja` включён по умолчанию; старым его нужно указывать явно.
- У llama.cpp есть нативные парсеры для нескольких форматов tool calls (например, стиль Hermes/Qwen 2.5, Llama 3.x, Mistral) и общий запасной вариант для нераспознанных шаблонов (строка в логе `Chat format: Generic`). См. [function-calling.md](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md).
- Если вызовы инструментов приходят обычным текстом, скорее всего, шаблон неправильный или модель не обучена инструментам. Попробуй шаблон исходной модели через `--chat-template-file`.

Быстрая проверка:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "my-model",
    "messages": [{"role": "user", "content": "Какая погода в Париже?"}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Узнать текущую погоду в городе",
        "parameters": {
          "type": "object",
          "properties": {"city": {"type": "string"}},
          "required": ["city"]
        }
      }
    }]
  }'
```

Успех: в ответе у сообщения ассистента есть `tool_calls` (часто с `finish_reason`, указывающим на вызов инструмента) и вызов `get_weather` с `"city": "Paris"`.

Про безопасность: у llama-server есть экспериментальные встроенные инструменты (`--tools`, `--agent`), которые могут читать и писать файлы и выполнять shell-команды. Не включай их в недоверенной среде.

---

## 7. Безопасный доступ к серверу

1. **По умолчанию держи сервер локальным.** llama-server по умолчанию слушает `127.0.0.1`. Привязывай его к другим интерфейсам (`--host 0.0.0.0`), только если реально нужен доступ с других машин.
2. **Всегда ставь API-ключ**, если сервер доступен откуда-то кроме localhost:
   - llama-server: `--api-key YOUR_API_KEY` или `--api-key-file /path/to/keys.txt` (по ключу на строку).
   - llama-swap: список `apiKeys:` в `config.yaml`, лучше через `${env.API_KEY_1}`.
   - vLLM: `--api-key`, но в документации vLLM предупреждают, что он защищает **не** все эндпоинты, так что полагаться только на него нельзя.
3. **Приватная overlay-сеть** (ZeroTier, Tailscale, WireGuard) лучше публичных туннелей (ngrok, quick tunnels Cloudflare). До сервера доберутся только твои устройства.
4. **Никогда не публикуй** адрес туннеля вместе с ключами: ни в репозиториях, ни в issue или чатах, ни в переменных CI, которые видят другие, ни в конфигах клиентов, закоммиченных в git.
5. **Если ключ или адрес утёк, сразу смени ключ** и выключи туннель. Утёкший публичный адрес вместе с ключом могут найти и использовать неизвестные клиенты; на практике такое уже случалось, когда чужие облачные клиенты гоняли локальную модель.
6. **Смотри логи**: незнакомые IP, неожиданные user agent, запросы в странное время. У llama-swap логи доступны на `/logs` и `/logs/stream`.
7. `--api-key` у llama-server защищает API; если наружу открыт ещё и веб-интерфейс, проверь, как твоя сборка обрабатывает его аутентификацию.

---

## 8. Минимальный быстрый старт

### Шаг 1: поставить llama.cpp

Скачай готовые бинарники со [страницы релизов](https://github.com/ggml-org/llama.cpp/releases) или собери из исходников ([гайд по сборке](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)).

### Шаг 2: скачать GGUF через CLI `hf`

```bash
pip install -U huggingface_hub      # ставит команду "hf"
hf download ORG/REPO model-Q4_K_M.gguf --local-dir /models
```

См. [гайд по CLI Hugging Face](https://huggingface.co/docs/huggingface_hub/en/guides/cli). Для моделей, разбитых на части, скачай все части (`--include "*Q4_K_M*"`) и укажи в `-m` первую часть.

### Шаг 3: запустить llama-server

```bash
llama-server -m /models/model-Q4_K_M.gguf --port 8080 \
  -ngl 99 -c 8192 --api-key YOUR_API_KEY
```

Открой `http://127.0.0.1:8080/`, чтобы пользоваться встроенным чатом.

### Шаг 4: подключить Open WebUI (по желанию)

```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data -e WEBUI_SECRET_KEY=YOUR_WEBUI_SECRET \
  --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

Открой `http://localhost:3000`, создай аккаунт админа, затем *Settings → Connections* → добавь OpenAI-совместимое подключение: URL `http://host.docker.internal:8080/v1`, API-ключ `YOUR_API_KEY`. (Если Open WebUI запущен не в Docker, используй `http://127.0.0.1:8080/v1`.) См. [быстрый старт Open WebUI](https://docs.openwebui.com/getting-started/quick-start/).

### Шаг 5: или llama-swap для нескольких моделей

`config.yaml`:

```yaml
apiKeys:
  - "${env.API_KEY_1}"

models:
  chat-model:
    cmd: llama-server --port ${PORT} -m /models/chat-model-Q4_K_M.gguf -ngl 99 -c 8192
    ttl: 900
  code-model:
    cmd: >
      llama-server --port ${PORT} -m /models/code-model-Q4_K_M.gguf
      -ngl 99 -c 32768 -fa on -ctk q8_0 -ctv q8_0
    ttl: 900
  big-moe-model:
    cmd: >
      llama-server --port ${PORT} -m /models/big-moe-model-Q4_K_M.gguf
      -ngl 99 --n-cpu-moe 24 -c 16384
    ttl: 600

groups:
  gpu:
    swap: true
    exclusive: true
    members:
      - chat-model
      - code-model
      - big-moe-model
```

```bash
export API_KEY_1=YOUR_API_KEY
llama-swap --config /path/to/config.yaml --listen 127.0.0.1:9292
```

Дальше используй `http://127.0.0.1:9292/v1` как base URL, а в качестве имени модели — `chat-model`, `code-model` или `big-moe-model`. Значение `--n-cpu-moe 24` — просто пример; подбирай его замерами на своём железе.

---

## Источники

- llama.cpp: https://github.com/ggml-org/llama.cpp
- README llama-server: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- Вызов функций в llama.cpp: https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md
- README по квантованию llama.cpp: https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md
- Issue #33743 в llama.cpp: https://github.com/ggml-org/llama.cpp/issues/33743
- llama-swap: https://github.com/mostlygeek/llama-swap
- Пример конфига llama-swap: https://github.com/mostlygeek/llama-swap/blob/main/docs/config.example.yaml
- Ollama: OpenAI compatibility: https://docs.ollama.com/api/openai-compatibility
- FAQ Ollama (квантование KV-кэша): https://docs.ollama.com/faq
- Сервер LM Studio: https://lmstudio.ai/docs/developer/core/server
- LM Studio офлайн: https://lmstudio.ai/docs/app/offline
- vLLM OpenAI-совместимый сервер: https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/
- Быстрый старт Open WebUI: https://docs.openwebui.com/getting-started/quick-start/
- Open WebUI + llama.cpp: https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-llama-cpp/
- SillyTavern: API connections: https://docs.sillytavern.app/usage/api-connections/
- CLI Hugging Face: https://huggingface.co/docs/huggingface_hub/en/guides/cli
- Аблитерация: https://huggingface.co/blog/mlabonne/abliteration
- Карточка Qwen3-8B: https://huggingface.co/Qwen/Qwen3-8B
