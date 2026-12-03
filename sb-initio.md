---
name: Library/demob-dev/sb-initio
tags: meta/library
files:
- Case_tpl.md
- Day.md
- Day_template.md
- Pack_tpl.md
- Work.md
- Work_template.md
- attr-prio.md
- attr-date.md
- deed-as-simple-task.md
- tick-as-task-with-date.md
ashare.uri: "https://github.com/demob-dev/sb-initio/blob/main/sb-initio.md"
ashare.hash: 607e956e
ashare.mode: push
---

This is `demob-dev/sb-initio` library.

## Core

```space-lua
-- priority: 10

initioDay = initioDay or {}
initioWork = initioWork or {}
initio = initio or {}

function initioDay.openOrCreate(dateStr)
  local pageName = "Days/" .. dateStr
  if space.pageExists(pageName) then
    editor.navigate(pageName)
    return
  end
  local templatePage = "Library/demob-dev/Day"
  template.createPageFromTemplate(templatePage, pageName, true)
end

function initioDay.entries()
  return query[[
    from j = index.pages("day")
    order by j.date desc
  ]]
end

function initioWork.openOrCreate(dateStr)
  local pageName = "Work/" .. dateStr
  if space.pageExists(pageName) then
    editor.navigate(pageName)
    return
  end
  local templatePage = "Library/demob-dev/Work"
  template.createPageFromTemplate(templatePage, pageName, true)
end

function initioWork.entries()
  return query[[
    from j = index.pages("work")
    order by j.date desc
  ]]
end

--- Get date relative to today
--- @param offset number of days to offset, negative to past, positive to future
--- @return day as YYYY-MM-DD
function date.fromToday(offset)
  local DAY_SECONDS = 60 * 60 * 24
  return os.date(date.date_format, os.time() + DAY_SECONDS * (offset or 0))
end

event.listen {
  name = "editor:pageCreating",
  run = function(e)
    local day =  string.sub(e.data.name, 6, 15)
    local hour = string.sub(e.data.name, -4, -3)
    local mnts = string.sub(e.data.name, -2, -1)
    local template = ""
    if e.data.name:startsWith("Days/") then
        local rawTemplate = space.readPage("Library/demob-dev/Day_template")
        --local tree = markdown.parseMarkdown(rawTemplate)
        --local expandedTree = markdown.expandMarkdown(tree)
        --local template = markdown.renderParseTree(expandedTree)
        template = string.gsub(rawTemplate, "${DATE}", day)
        return { text = template, perm = "rw" }
    elseif e.data.name:startsWith("Work/") then
        template = space.readPage("Library/demob-dev/Work_template")
        template = string.gsub(template, "${DATE}", day)
        template = string.gsub(template, "${HOUR}", hour)
        template = string.gsub(template, "${MNTS}", mnts)
        return { text = template, perm = "rw" }
    end
  end
}

event.listen {
  name = "editor:complete",
  run = function(e)
    local line = e.data.linePrefix or ""
    
    -- 1. Проверяем, что курсор находится в поле `jira: ` (одиночное значение) 
    -- или в элементе списка `- ` под атрибутом `jira`
    local match = string.match(line, "^jira:%s*([^%s]*)$")
    if not match then
      -- Если jira — это массив, раскомментируйте строку ниже:
      -- match = string.match(line, "^%s*%-%s*([^%s]*)$")
      return
    end

    -- 2. Читаем содержимое страницы JiraNearTasks
    local ok, content = pcall(space.readPage, "JiraNearTasks")
    if not ok or not content then
      return
    end

    local options = {}

    -- 3. Разбираем страницу построчно
    for rawLine in string.gmatch(content, "[^\r\n]+") do
      -- Убираем маркеры списков (- , * , [ ] ) и пробелы по краям
      local cleanLine = rawLine:gsub("^%s*[%-%*]%s*", ""):gsub("^%[[xX%s]%]%s*", ""):gsub("^%s+", "")

      -- Игнорируем пустые строки и заголовки Markdown
      if cleanLine ~= "" and not cleanLine:match("^#") then
        -- Извлекаем первые символы до пробела, двоеточия или тире (например, PROJ-123)
        local key = cleanLine:match("^([%w_%-]+)")
        
        if key then
          table.insert(options, {
            label = cleanLine, -- В списке подсказок показывается вся строка
            apply = key,       -- При выборе вставляется только ключ (PROJ-123)
            detail = "Jira"
          })
        end
      end
    end

    if #options == 0 then
      return
    end

    return {
      from = e.data.pos - #match,
      options = options
    }
  end
}

```

## Tags

This library defines the `work` tag, for tagging pages that contain a work entry, and the `day` tag, for pages that contain a day entry.

```space-lua
tag.define {
  name = "work",
  schema = {
    type = "object",
    properties = {
      date = schema.string(),
      time = schema.string(),
      term = schema.number(),
      case = schema.nullable("string"),
      jira = schema.nullable("string"),
    },
  },
}
--
tag.define {
  name = "day",
  schema = {
    type = "object",
    properties = {
      date = schema.string(),
    },
  },
}
--
tag.define {
  name = "pack",
  schema = {
    type = "object",
    properties = {
      pack = schema.nullable("string"),
    },
  },
}
--
tag.define {
  name = "case",
  schema = {
    type = "object",
    properties = {
      pack = schema.nullable("string"),
      done = schema.number(),
    },
  },
}
```

## Commands

```space-lua
command.define {
  name = "Initio: Today",
  run = function()
    initioDay.openOrCreate(date.today())
  end
}

command.define {
  name = "Initio: Add code fences",
  key = "Ctrl-a",
  run = function()
    editor.insertAtCursor("```\n|^|\n```\n", false, true)
  end
}
```

## Utilites

```space-lua
templates.workEntry = template.new([==[
* [[${name}|${time}]]-${term}${ some(jira) and " [" .. jira .. "](https://git.esterdev.com/jira/browse/" .. jira ..")" or ""}${ some(case) and " "..case or ""} ${get_first_paragraph(name)}
]==])

templates.entryDeed = template.new([==[
* [${state}] [[${string.find(ref, "[@#]") and ref or "$" .. ref}|${name}]]
]==])

templates.entryPageWithDesc = template.new([==[
* [[${name}]] ${get_first_paragraph(name)}
]==])

-- Вспомогательная функция для рекурсивного поиска первого абзаца в дереве
local function find_first_paragraph(tree)
    if tree.type == "Paragraph" then
        return tree
    end
    if tree.children then
        for _, child in ipairs(tree.children) do
            local found = find_first_paragraph(child)
            if found then
                return found
            end
        end
    end
    return nil
end

-- Основная функция: Принимает имя страницы, читает её тело и парсит в дерево
function get_first_paragraph(page_name)
    -- 1. Безопасно читаем тело страницы
    local success, body = pcall(space.readPage, page_name)
    if not success or not body then
        return "Ошибка: Не удалось прочитать страницу '" .. page_name .. "'"
    end
    -- 2. Передаем полученную строку body в парсер Markdown
    local tree = markdown.parseMarkdown(body)
    -- 3. Выполняем полезную работу с деревом (например, ищем первый абзац)
    local paragraph_node = find_first_paragraph(tree)
    if paragraph_node then
        -- Рендерим узел обратно в Markdown-текст
        return markdown.renderParseTree(paragraph_node)
    else
        return "undescribed"
    end
end

local function generateHoursArray()
    local hours = {}
    for i = 0, 23 do
        local timeStr = string.format("%02d:00", i)
        hours[timeStr] = timeStr
    end
    return hours
end

local function mergeTablesInPlace(t1, t2)
    for k, v in pairs(t2) do
        if t1[k] == nil then
            t1[k] = v
        end
    end
    return t1
end

local --- Сливает две таблицы. Значения из t1 имеют приоритет.
-- @param t1 (table) Первая таблица
-- @param t2 (table) Вторая таблица
-- @return (table) Новая объединенная таблица
function mergeTables(t1, t2)
    local result = {}

    -- 1. Копируем все пары ключ-значение из первой таблицы
    for k, v in pairs(t1) do
        result[k] = v
    end

    -- 2. Добавляем пары из второй таблицы, только если ключа нет в первой
    for k, v in pairs(t2) do
        if result[k] == nil then
            result[k] = v
        end
    end

    return result
end

--- Получить ссылку на текущую страницу если она имеет тег needTag
function initio.getCurrentPageLink(needTag)
  if table.includes((editor.getCurrentPageMeta() or {}).tags, needTag) then
    local name = editor.getCurrentPage() or ""
    return name>"" and "[["..name.."]]" or ""
  else
    return ""
  end
end
```

## Widgets

```space-lua

--- Show two markdown blocks in two column
--- @param left markdown content for left column
--- @param right markdown content for right column
function initio.widgetTwoCols(left, right)
  return widget.htmlBlock(dom.div {
    style = "display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px;",
    dom.div {
      style = "min-width: 0;",
      --markdown.renderToDom(left)
      left
    },
    dom.div {
      style = "min-width: 0;",
      --markdown.renderToDom(right)
      right
    }
  })
end

function initio.generateWorkSlotLine(day, from, to)
  local res = ""
  for i = from, to do
    res = res .. string.format("**%02d**", i)
    for k, j in pairs({"00", "15", "30", "45"}) do
      res = res .. string.format("[[Work/%s_%02d%s|:%s]]", day, i, j, j)
    end
    res = res .. " "
  end
  return res
end

function initio.widgetDayInfo()
  local pageDay = ((editor.getCurrentPageMeta() or {}).date or "")
  local pageName = editor.getCurrentPage() or ""
  local packList = {}
  local workList = {}
  local statList = {}
  local taskList = {}
  -- prepare pack list
  for w in query[[
    from w = index.pages("pack")
    where w.pack == ""
    order by w.name
    select w
  ]] do
    table.insert(packList, string.format("[[%s]]", w.name))
  end
  -- prepare direct access to works
  table.insert(workList, initio.generateWorkSlotLine(pageDay,  8, 11))
  table.insert(workList, initio.generateWorkSlotLine(pageDay, 12, 15))
  table.insert(workList, initio.generateWorkSlotLine(pageDay, 16, 19))
  table.insert(workList, " ")
  -- prepare work list
  for w in query[[
    from w = index.pages("work")
    where w.date == pageDay
    order by w.time
    select w
  ]] do
    local work = string.format("[[%s|%s]]-%d%s%s %s",
      w.name, w.time, w.term,
      (some(w.jira) and " "..w.jira or ""),
      (some(w.case) and " "..w.case or ""),
      get_first_paragraph(w.name)
    )
    table.insert(workList, work)
  end
  -- prepare status line of jira timing
  local stat = ""
  local tota = 0
  for k in query[[
  from p = index.pages("work")
  where p.date == ((editor.getCurrentPageMeta() or {}).date or "")
  group by p.jira
  select {
    jira = p.jira,
    dura = sum(p.term),
  }]] do
    tota = tota + k.dura
    stat = stat .. string.format("\n[%10s](https://git.esterdev.com/jira/browse/%s) %s ",k.jira,k.jira, string.format("%dh%02dm", math.floor(k.dura/60), k.dura % 60))
  end
  stat = stat .. string.format("\n    total %02dh%02dm", math.floor(tota/60), tota % 60)
  table.insert(statList, ""..stat)
  -- prepare task list
  -- * all tasks to complete this day
  -- * all tasks from this day
  -- * uncompleted prio tasks if this day is today
  -- * uncompleted overdue tasks if this day is today
  for t in query[[
    from t = index.tasks()
    where t.date == pageDay or t.page == pageName
       or ( pageDay == date.today() and (t.prio or 0) > 0 and not t.done)
       or ( pageDay == date.today() and (t.date and (t.date < pageDay and not t.done)))
    order by t.prio desc nulls last, t.name asc
    select t
  ]] do
    table.insert(taskList, string.format(
      "* [%s] [[%s|%s]]",
      t.state, (string.find(t.ref, "[@#]") and t.ref or "$" .. t.ref), t.name
    ))
  end
  -- return
  return widget.htmlBlock(dom.div {
    dom.div { -- info line with Highes
      "Highes: "..table.concat(packList,", ")
    },
    dom.div { -- work list with daytime report
      style = "display: grid; grid-template-columns: 1fr 10rem; gap: 1rem;",
      dom.div {
        --style = "border:1px solid #333;",
        table.concat(workList, "\n")
      },
      dom.div {
        --style = "border:1px solid #333;",
        "."..table.concat(statList, "\n")
      },
    },
    dom.div { -- task list
      style = "margin-top:1rem;",
      table.concat(taskList, "\n")
    },
  })
end

--- Вывести ссылки на высокоуровневые паки одной строкой
function initio.widgetPackHighLine()
  local res = {}
  -- prepare pack list
  for w in query[[
    from w = index.pages("pack")
    where w.pack == ""
    order by w.name
    select w
  ]] do
    table.insert(res, string.format("[[%s]]", w.name))
  end
  -- return result
  return widget.markdown(table.concat(res,", "))
end

--- Show line of links to days around today
function initio.widgetDaysLine()
  return widget.markdown(
    string.format("[[%s|%s]], ", "Days/"..date.fromToday(-2), date.fromToday(-2))
    ..string.format("[[%s|%s]], ", "Days/"..date.fromToday(-1), date.fromToday(-1))
    ..string.format("**[[%s|%s]]**, ", "Days/"..date.fromToday(0), date.fromToday(0))
    ..string.format("[[%s|%s]], ", "Days/"..date.fromToday(1), date.fromToday(1))
    ..string.format("[[%s|%s]]", "Days/"..date.fromToday(2), date.fromToday(2))
  )
end

function initio.widgetPackInfo()
  local res = {}
  local thisname = editor.getCurrentPage() or ""
  if thisname == "index" then thisname = "" end
  --table.insert(res, "Current pack name: "..thisname)
  -- prepare pack list
  table.insert(res, "#### subpacks")
  for w in query[[
    from w = index.pages("pack")
    where w.pack == (thisname == "" and "" or "[["..thisname.."]]")
    order by w.name
    select w
  ]] do
    local packstr = string.format("[[%s]] %s", w.name, get_first_paragraph(w.name))
    table.insert(res, packstr)
  end
  -- prepare case list
  table.insert(res, "#### cases")
  for w in query[[
    from w = index.pages("case")
    where w.pack == (thisname == "" and "" or "[["..thisname.."]]")
    order by w.name
    select w
  ]] do
    local str = string.format("[[%s]] %s", w.name, get_first_paragraph(w.name))
    table.insert(res, str)
  end
  -- return result
  return widget.markdownBlock(table.concat(res,"\n"))
end

function initio.widgetCaseInfo()
  local res = {}
  local thisname = editor.getCurrentPage() or ""
  local thismeta = editor.getCurrentPageMeta() or ""
  --if thisname == "index" then thisname = "" end
  --table.insert(res, "Current pack name: "..thisname)
  table.insert(res, "Completed "..thismeta.done.."%")
  --table.insert(res, table.includes(thismeta.tags, "case") and "CASE" or "nope")
  -- prepare work list
  table.insert(res, "#### works")
  for w in query[[
    from w = index.pages("work")
    where w.case == "[["..thisname.."]]"
    order by w.date, w.time
    select w
  ]] do
    local work = string.format("[[%s|%s]]-%d%s %s",
      w.name, w.date.." "..w.time, w.term,
      (some(w.jira) and " [" .. w.jira .. "](https://git.esterdev.com/jira/browse/" .. w.jira ..")" or ""),
      get_first_paragraph(w.name)
    )
    table.insert(res, work)
  end
  -- return result
  return widget.markdownBlock(table.concat(res,"\n"))
end
```

#### Styles
```space-style
#sb-main .cm-editor { font-size: 16px; }
html { --editor-width: 860px; font-size: 16px; }
.cm-line.sb-line-fenced-code * { font-size: 14px !important; }
```
