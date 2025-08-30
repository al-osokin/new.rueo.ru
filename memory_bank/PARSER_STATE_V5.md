# Состояние парсера: Версия 5

Это полный, рабочий код парсера, который успешно обрабатывает файл `a.txt` без сбоев.

## Ключевые возможности
-   **Чтение из файла:** Принимает имя файла в качестве аргумента командной строки.
-   **Обработка кодировки:** Корректно читает исходные файлы в кодировке `windows-1251`.
-   **Умное разделение:** Разделяет текст на статьи, отфильтровывая служебные заголовки и пустые строки.
-   **Нормализация:** Выполняет `cxapeligo` (замена x-нотации) и другие базовые текстовые преобразования.
-   **Безопасный парсинг разметки:** Использует двухэтапную обработку XML-сущностей, чтобы не ломать парсинг ссылок `<...>`.
-   **Структурирование тела статьи:** Распознает нумерованные определения, примеры (по отступам) и производные слова `[~...]`, раскладывая их в древовидную структуру.
-   **"Обогащение" текста:** Извлекает из текстовых строк стилистические пометы (`_..._`), ссылки (`<...>`) и заметки в скобках `(...)`, сохраняя их в отдельных полях JSON.
-   **Надежное логирование:** Ведет подробный лог (`parser.log`) своей работы, записывая успехи, предупреждения и критические ошибки (`ERROR`), что является основой для дальнейшей итеративной доработки.

## Полный код (`parser.py`)
```python
import sys
import re
import json
import logging

# ==============================================================================
# Часть 1: Настройка логирования
# ==============================================================================
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler("parser.log", mode='w', encoding='utf-8'),
        logging.StreamHandler()
    ]
)

# ==============================================================================
# Часть 2: Вспомогательные функции
# ==============================================================================
def initial_text_processing(text):
    """Применяет к тексту безопасные виды нормализации, не ломающие парсер."""
    replacements = {'cx':'ĉ','gx':'ĝ','hx':'ĥ','jx':'ĵ','sx':'ŝ','ux':'ŭ','CX':'Ĉ','GX':'Ĝ','HX':'Ĥ','JX':'Ĵ','SX':'Ŝ','UX':'Ŭ'}
    for old, new in replacements.items(): text = text.replace(old, new)
    text = text.replace(',,', ';')
    text = text.replace(' -- ', ' — ')
    return text

def finalize_text(text):
    """Заменяет 'опасные' XML-сущности, когда структура уже разобрана."""
    entity_replacements = {'&lt;':'<','&gt;':'>','&amp;':'&','&crt;':'^','&cpy;':'©'}
    for entity, char in entity_replacements.items(): text = text.replace(entity, char)
    return text

def parse_link(link_text):
    """Парсит содержимое угловых скобок <...> в структурированный объект."""
    parts = link_text.split('@')
    if len(parts) == 1: return {"type": "link", "target": parts, "display": parts}
    if len(parts) == 2: return {"type": "link", "target": parts, "display": parts}
    if len(parts) == 3: return {"type": "link", "section": parts, "target": parts, "display": parts}
    return None

def parse_rich_text(text):
    """Извлекает из строки все виды разметки, оставляя чистый текст."""
    content = {"text": text, "marks": [], "notes": [], "links": []}
    link_pattern = r'<([^>]+)>'
    links = re.findall(link_pattern, content["text"])
    for link_content in links:
        parsed_link = parse_link(link_content)
        if parsed_link: content["links"].append(parsed_link)
    content["text"] = re.sub(link_pattern, '', content["text"])
    mark_pattern = r'_([^_]+)_'
    content["marks"] = re.findall(mark_pattern, content["text"])
    content["text"] = re.sub(mark_pattern, '', content["text"])
    note_pattern = r'\(([^)]+)\)'
    content["notes"] = re.findall(note_pattern, content["text"])
    content["text"] = re.sub(note_pattern, '', content["text"])
    content["text"] = re.sub(r'[\s,;=]+$', '', content["text"].strip()).strip()
    content["text"] = finalize_text(content["text"])
    content["marks"] = [finalize_text(m) for m in content["marks"]]
    content["notes"] = [finalize_text(n) for n in content["notes"]]
    return content

def split_into_articles(full_text):
    """Разделяет весь текст на отдельные словарные статьи, отфильтровывая мусор."""
    article_starts = re.finditer(r'^\d{4}-\d{2}-\d{2}', full_text, re.MULTILINE)
    indices = [m.start() for m in article_starts]
    if not indices: return []
    
    raw_articles = []
    for i in range(len(indices)):
        start = indices[i]
        end = indices[i+1] if i + 1 < len(indices) else len(full_text)
        raw_articles.append(full_text[start:end])
        
    clean_articles = [article for article in raw_articles if '[' in article and ']' in article]
    
    return clean_articles

# ==============================================================================
# Часть 3: Основная функция парсинга
# ==============================================================================
def parse_article(article_text):
    """Парсит текст одной словарной статьи в JSON-структуру."""
    article_text = initial_text_processing(article_text)
    lines = [line for line in article_text.strip().split('\n') if line.strip()]
    
    history_pattern = re.compile(r'^\d{4}-\d{2}-\d{2}\s\d{2}:\d{2}\s(\w+)$')
    history_lines, first_content_line_index = [], 0
    for i, line in enumerate(lines):
        if history_pattern.match(line.strip()):
            history_lines.append(line.strip())
            first_content_line_index = i + 1
        else: break
    
    meta = {}
    if history_lines:
        last_edit_parts = history_lines[-1].split()
        meta['last_modified'] = {"date": f"{last_edit_parts} {last_edit_parts}", "author": last_edit_parts}
    
    remaining_lines = lines[first_content_line_index:]
    if not remaining_lines: return None

    first_line = remaining_lines
    headword_match = re.search(r'\[([^\]]+)\](.*)', first_line)
    if not headword_match: return None

    raw_form = headword_match.group(1)
    lemma_parts = raw_form.replace('|', '/').split('/')
    lemma = "".join(p for p in lemma_parts if not p.startswith('('))
    
    remaining_text = headword_match.group(2).strip()
    body = []
    if remaining_text: body.append({"type": "translation", **parse_rich_text(remaining_text)})

    for line in remaining_lines[1:]:
        original_line, line = line, line.strip()
        if not line: continue
        if line.startswith('@'):
            body.append({"type": "special_section", **parse_rich_text(line[1:].strip())}); continue
        def_match = re.match(r'^(\d+)\.\s*(.*)', line)
        if def_match:
            body.append({"type": "definition", "number": def_match.group(1), "content": parse_rich_text(def_match.group(2)), "examples": []}); continue
        deriv_match = re.match(r'^\[~([^\]]+)\](.*)', line)
        if deriv_match:
            body.append({"type": "derivative", "raw_form": f"[~{deriv_match.group(1)}]", "content": parse_rich_text(deriv_match.group(2).strip())}); continue
        if original_line.startswith(('\t', '    ')):
            last_block = body[-1] if body else None
            if last_block:
                if 'examples' not in last_block: last_block['examples'] = []
                last_block['examples'].append(parse_rich_text(line))
            continue
            
    return {"meta": meta, "headword": {"raw_form": f"[{raw_form}]", "lemma": lemma}, "body": body}

# ==============================================================================
# Часть 4: Основной блок выполнения
# ==============================================================================
if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("Ошибка: Не указано имя файла. Пример: python parser.py a.txt")
        sys.exit(1)

    input_filename = sys.argv
    
    try:
        logging.info(f"Attempting to read file: {input_filename} with encoding 'windows-1251'")
        with open(input_filename, 'r', encoding='windows-1251') as f:
            full_text = f.read()
    except FileNotFoundError:
        logging.error(f"File not found: {input_filename}"); sys.exit(1)
    except Exception as e:
        logging.error(f"An error occurred while reading the file: {e}"); sys.exit(1)

    articles = split_into_articles(full_text)
    
    logging.info(f"Loaded '{input_filename}'. Found {len(articles)} articles to process.")
    
    parsed_articles, success_count, fail_count = [], 0, 0

    for i, article_text in enumerate(articles):
        try:
            parsed = parse_article(article_text)
            if parsed and parsed.get('headword'):
                parsed_articles.append(parsed)
                logging.info(f"Article {i+1}/{len(articles)}: Successfully parsed '[{parsed['headword']['lemma']}]'")
                success_count += 1
            else:
                 logging.warning(f"Article {i+1}/{len(articles)}: Skipped (parser returned None). Text:\n---\n{article_text.strip()}\n---")
                 fail_count += 1
        except Exception as e:
            logging.error(f"Article {i+1}/{len(articles)}: CRASHED with error: {e}")
            logging.error(f"Problematic article text:\n---\n{article_text.strip()}\n---")
            fail_count += 1

    logging.info("="*50 + "\nProcessing complete.\n" + f"Successfully parsed: {success_count}\n" + f"Failed or skipped: {fail_count}\n" + "="*50)

    output_filename = "output.json"
    logging.info(f"Saving {success_count} parsed articles to {output_filename}...")
    with open(output_filename, "w", encoding="utf-8") as f:
        json.dump(parsed_articles, f, indent=2, ensure_ascii=False)
    logging.info("Save complete.")