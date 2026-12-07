# ДЗ 1. Indoor / Outdoor

Бинарная классификация изображений на PyTorch (ResNet18).

- [Ноутбук](hw1_indoor_outdoor.ipynb) — обучение, графики и выводы.
- [Метрики по эпохам](metrics.csv).
- [Датасет](https://github.com/NikitaVinokurov27/cv2025-homework/releases/download/indoor-outdoor-dataset/indoor-outdoor.zip) — исходный ZIP, 457,4 МБ.

## Запуск

[Открыть в Google Colab](https://colab.research.google.com/github/NikitaVinokurov27/cv2025-homework/blob/main/cv_lectures/hw1_indoor_outdoor.ipynb), выбрать GPU и выполнить ячейки. Архив скачивается автоматически.

После удаления 14 точных дубликатов осталось 19 984 изображения. Train — 13 988, val — 5 996. Размер входа 224×224, оптимизатор SGD, batch size 128, 10 эпох.

## Результаты

| Разбиение | LR | Val accuracy | Macro-F1 |
|---|---:|---:|---:|
| Стратификация | 0.01 | 99,63% | 0,9963 |
| Стратификация | 0.001 | 99,30% | 0,9930 |
| Без стратификации | 0.01 | 99,75% | 0,9975 |

При уменьшении LR точность снизилась на 0,33 п.п. Стратификация практически не меняет баланс классов; для надёжной оценки её влияния нужны повторные эксперименты.

Результаты из сохранённого запуска Colab (отдельного test нет). Для повторного запуска изменены загрузка архива и число процессов DataLoader, исправлен отступ. Полный повторный прогон не проводился. [Предупреждения исходного запуска](dataloader_warnings.txt).

[Материалы семинара](https://github.com/MMotionMan/cv_lectures/blob/main/01/seminar1.ipynb).
