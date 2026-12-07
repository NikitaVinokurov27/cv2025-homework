# ДЗ 1 — Indoor / Outdoor

[Ноутбук с результатами](hw1_indoor_outdoor.ipynb) · [Открыть в Colab](https://colab.research.google.com/github/NikitaVinokurov27/cv2025-homework/blob/main/cv_lectures/hw1_indoor_outdoor.ipynb) · [Семинар](https://github.com/MMotionMan/cv_lectures/blob/main/01/seminar1.ipynb)

## Данные

[Исходный архив Indoor vs Outdoor (Яндекс Диск)](https://disk.360.yandex.ru/d/SynB_qWFvG0V4g).

Размер: 457 403 522 байта (436,2 МиБ). SHA-256: `cabdf3daac9cbac7cc20c2f615b28ffdc9f0459d43539f07ad6b615053287944`.

Ноутбук скачивает архив автоматически, проверяет контрольную сумму, исключает 14 точных дубликатов, формирует выборки 70/30 (13 988 / 5 996 изображений). Если скачивание недоступно, архив можно загрузить вручную.

## Запуск

В Colab выбрать GPU и выполнить все ячейки. ResNet18 с весами ImageNet, 224×224, SGD, 10 эпох, batch size 128.

## Сохранённые результаты

| Эксперимент | Validation accuracy | Macro-F1 |
|---|---:|---:|
| SGD, lr=0.01 | 99,63% | 0,9963 |
| SGD, lr=0.001 | 99,30% | 0,9930 |
| Без стратификации, lr=0.01 | 99,75% | 0,9975 |

Метрики получены в Colab на валидационной выборке. Независимой тестовой выборки нет. В версии GitHub исправлен отступ, отключены дополнительные процессы DataLoader и добавлена проверка архива; повторное полное обучение после этих изменений не выполнено.
