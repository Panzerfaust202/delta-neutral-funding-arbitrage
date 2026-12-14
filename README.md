## 1. Клонирование репозитория

```bash
git clone https://github.com/Panzerfaust202/delta-neutral-funding-arbitrage
cd delta-neutral-funding-arbitrage
```

## 2. Настройка виртуального окружения

Создайте и активируйте изолированное окружение Python (**требуется Python 3.12**):

**Windows (PowerShell / CMD):**
```powershell
py -3.12 -m venv defi_env
defi_env\Scripts\activate
```

**Linux / macOS:**
```bash
python3.12 -m venv defi_env
source defi_env/bin/activate
```

## 3. Установка зависимостей

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 4. Запуск бэктестинга

1. Запустите Jupyter Notebook из активированного окружения:
   ```bash
   jupyter notebook
   ```
2. Откройте файл `vega_project.ipynb` и выполните все ячейки (**Kernel → Restart & Run All**).
