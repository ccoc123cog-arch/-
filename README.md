# 🚀 Spexs Programming Language

Современный язык программирования, объединяющий лучшее из Python, Java и Go.

## 🌐 Веб-сайт

**Локально**: http://localhost:5000  
**Онлайн**: https://spexs.onrender.com

## ✨ Возможности

- 🐍 Простота Python
- ☕ Надежность Java  
- ⚡ Скорость Go
- 📦 Расширение: `.sxp`

## 🚀 Быстрый старт

### Установка

Скачайте интерпретатор: https://spexs.onrender.com/download

### Использование

```bash
# Запуск файла
spexs program.sxp

# REPL
spexs
```

### Пример кода

```spexs
func factorial(n) {
    if (n <= 1) {
        return 1
    }
    return n * factorial(n - 1)
}

print(factorial(5))  # 120
```

## 📚 Документация

- **Синтаксис**: `SYNTAX.md`
- **Примеры**: `examples/`
- **Сайт**: https://spexs.onrender.com

## 🛠️ Разработка

### Запуск сайта

```bash
dotnet run
```

### Сборка интерпретатора

```bash
cd spexs-interpreter
cargo build --release
```

## 📄 Лицензия

MIT License

---

**Версия**: 1.0.0  
**Создано с ❤️ для разработчиков**
