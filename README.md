# Порядок воспроизведения результатов

## 1. Клонирование репозитория

git clone https://github.com/Panzerfaust202/delta-neutral-funding-arbitrage
cd delta-neutral-funding-arbitrage

## 2. Настройка виртуального окружения

Создайте и активируйте изолированное окружение Python:

Windows (PowerShell / CMD):
python -m venv defi_env
.\defi_env\Scripts\activate

Linux / macOS:
python3 -m venv defi_env
source defi_env/bin/activate

## 3. Установка зависимостей

python -m pip install --upgrade pip
pip install -r requirements.txt

## 4. Запуск бэктестинга

1. Запустите Jupyter Notebook из активированного окружения:
   ```bash
   jupyter notebook
   ```
2. Откройте файл backtest2.ipynb и последовательно выполните все ячейки (Cell -> Run All)
