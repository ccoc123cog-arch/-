# 🚀 Деплой Spexs на Render.com

## Быстрый старт

### 1. Создать новый репозиторий на GitHub
- Название: `spexs-lang` (или любое другое)
- Публичный или приватный

### 2. Загрузить файлы
Загрузи все файлы из текущей папки в репозиторий:
```
.dockerignore
.gitignore
Dockerfile
LICENSE
Program.cs
README.md
render.yaml
SpexsLang.csproj
SYNTAX.md
Pages/
Properties/
examples/
libraries/
spexs-interpreter/
wwwroot/
```

**НЕ загружай:**
- `bin/`
- `obj/`
- `icon/`
- `library_for_spexs/`
- `.vs/`
- `.vscode/`

### 3. Подключить к Render.com

1. Зайди на https://render.com
2. Нажми **New +** → **Web Service**
3. Подключи свой GitHub репозиторий
4. Настройки:
   - **Name**: `spexs` (или любое)
   - **Environment**: `Docker`
   - **Branch**: `main`
   - **Plan**: `Free`
5. Нажми **Create Web Service**

### 4. Ждать деплоя
Render автоматически:
- Соберёт Docker образ
- Запустит приложение
- Даст URL типа `https://spexs.onrender.com`

## ⏱️ Время деплоя
- Первый деплой: ~5-10 минут
- Последующие: ~3-5 минут

## ✅ Проверка
После деплоя проверь:
- Главная: `https://your-app.onrender.com/`
- Документация: `https://your-app.onrender.com/docs`
- Playground: `https://your-app.onrender.com/playground`
- Скачать: `https://your-app.onrender.com/download`

## 🔧 Если что-то не работает

### Проблема: 404 Not Found
**Решение**: Проверь что все файлы загружены в репозиторий

### Проблема: wwwroot not found
**Решение**: Убедись что `SpexsLang.csproj` содержит:
```xml
<ItemGroup>
  <Content Include="libraries/**/*.sxp" CopyToPublishDirectory="PreserveNewest" />
  <Content Include="libraries/README.md" CopyToPublishDirectory="PreserveNewest" />
</ItemGroup>
```

### Проблема: Build failed
**Решение**: Проверь логи в Render Dashboard

## 📝 Важные файлы

- `Dockerfile` - конфигурация Docker
- `render.yaml` - конфигурация Render
- `SpexsLang.csproj` - проект .NET
- `.dockerignore` - что не копировать в Docker

## 🎉 Готово!
После успешного деплоя твой сайт будет доступен по URL от Render.
