# CIFAR-10 Classification

Итоговый проект: классификация изображений при ограниченном объёме обучающих данных.

## Цель проекта

Исследование и сравнение трёх подходов к классификации изображений при ограниченном количестве обучающих данных:

- многослойный перцептрон (MLP);
- компактная свёрточная нейронная сеть (CNN), обучаемая с нуля;
- предобученная ResNet18 с использованием Transfer Learning и частичного Fine-tuning.

Основная задача - построение воспроизводимого процесса подготовки данных, обучения, контролируемых экспериментов, выбора итоговой модели, тестирования и инференса.

## Датасет

[CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)

В исследовании используются четыре класса:

- airplane - самолёт;
- automobile - автомобиль;
- cat - кошка;
- dog - собака.

Для моделирования условий ограниченного объёма данных обучающая выборка ограничивается 500 изображениями на класс.

Датасет автоматически загружается с использованием torchvision.

## Используемые технологии

- Python 3.12
- PyTorch и Torchvision
- CUDA 12.8
- Jupyter Notebook
- NumPy и Pandas
- Pillow
- Scikit-learn
- Matplotlib и Seaborn
- tqdm

## Окружение разработки

- Операционная система: Windows 11.
- Python: 3.12.9.
- PyTorch: 2.11.0+cu128.
- Torchvision: 0.26.0+cu128.
- CUDA: 12.8.
- GPU: NVIDIA GeForce RTX 5060 Ti 16 GB.
- IDE: Visual Studio Code.

## Установка и запуск

### Клонирование репозитория

```bash
git clone https://github.com/nikolayzhmurov88-star/cifar10-classification.git
cd cifar10-classification
```

### Создание виртуального окружения

**Windows (PowerShell):**

```powershell
py -3.12 -m venv cifar10_env
.\cifar10_env\Scripts\Activate.ps1
```

**Ubuntu 24.04 (Bash):**

```bash
sudo apt update
sudo apt install -y python3.12 python3.12-venv
python3.12 -m venv cifar10_env
source cifar10_env/bin/activate
```

### Установка зависимостей

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Для обучения на GPU необходим совместимый драйвер NVIDIA.
Отдельная установка CUDA Toolkit не требуется.

Указанные зависимости предназначены для Windows и Linux
с поддержкой CUDA 12.8.

### Регистрация Jupyter Kernel

```bash
python -m ipykernel install --user --name cifar10_env --display-name "Python (cifar10_env)"
```

### Запуск проекта

Открыть `cifar10_classification.ipynb` в VS Code
с установленными расширениями Python и Jupyter,
выбрать ядро `Python (cifar10_env)`
и последовательно выполнить все ячейки.

## Структура проекта

```text
cifar10-classification/
├── cifar10_classification.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

Весь исследовательский процесс реализуется в одном ноутбуке.

Загрузка датасета и создание директорий для хранения данных,
весов моделей и результатов экспериментов выполняются автоматически.

## Методология исследования

- Формирование сбалансированных train, validation и test выборок.
- Предобработка и аугментация изображений.
- Обучение базовой модели MLP.
- Обучение собственной CNN с нуля.
- Контролируемые эксперименты с гиперпараметрами CNN.
- Обучение ResNet18 с замороженным backbone.
- Частичный Fine-tuning ResNet18.
- Сравнение моделей по validation-метрикам.
- Однократная оценка выбранной модели на test.
- Сохранение и восстановление итоговой модели.
- Инференс и измерение производительности.

В каждом эксперименте лучшие веса сохраняются по минимальному
Validation Loss.

Основная метрика выбора итоговой модели - Validation Macro F1.

Тестовая выборка не используется для выбора архитектуры
и настройки гиперпараметров.