---
type: "Practice"
title: "Как превратить описание жеста в движение для Blender"
description: "Опыт Before Handoff на Apple Silicon, команды Kimodo и проверка взмаха левой руки."
x-nsz-parent: "video-3d"
x-nsz-short: "Движение в Kimodo"
---

# Как превратить описание жеста в движение для Blender

Задача — получить трёхсекундный взмах левой руки по описанию, перенести его в Blender и проверить, какая рука поднялась. Персонаж смотрит на зрителя. Его левая рука видна **справа на экране**.

## Как это было у автора

Before Handoff использовал MacBook Pro с M1 Pro и 16 ГБ памяти. Основа примера — [пост @stefan_3d_ai](https://x.com/stefan_3d_ai/status/2134698401338098055), [адаптер Ubaada](https://github.com/ubaada/kimodo-qwen-adapter) и [порт Kimodo для Mac на MLX](https://github.com/ch1ppyone/kimodo-mlx).

> A person stands still, raises their left hand above shoulder height and waves hello, then lowers it. The right arm stays down.

1. [Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) переводит фразу в числовое представление.
2. [Адаптер Qwen для Kimodo](https://github.com/ubaada/kimodo-qwen-adapter) приводит его к формату модели движения.
3. [NVIDIA Kimodo SOMA-RP v1.2](https://huggingface.co/nvidia/Kimodo-SOMA-RP-v1.2) строит последовательность поз. В примере автора их 90 за 3 секунды.

| Старт | Подъём | Ладонь | Взмах | Возврат |
| --- | --- | --- | --- | --- |
| ![Руки опущены](assets/video-3d/pose-a.jpg) | ![Подъём левой руки](assets/video-3d/pose-b.jpg) | ![Открытая ладонь у головы](assets/video-3d/pose-c.jpg) | ![Взмах левой руки](assets/video-3d/pose-d.jpg) | ![Рука снова опущена](assets/video-3d/pose-e.jpg) |

Автор измерил **9,68 секунды** от запуска Python до сохранения движения. Загрузка модели и рендер персонажа в этот замер не входят. При переносе поз проверь длину рук своего героя.

## Повтор на Apple Silicon

В примере использованы Python 3.12 и [kimodo-mlx 0.2.1](https://pypi.org/project/kimodo-mlx/0.2.1/). Команды воспроизведены из практикума. Они создают окружение и устанавливают пакет. Прежде чем начинать, проверь условия работы с пакетами и моделями. В Terminal открой новую папку.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install kimodo-mlx==0.2.1
kimodo-mlx diagnose
```

**Точка остановки.** Продолжай, если диагностика видит Metal и условия моделей подходят для твоей задачи. Проверь страницы Qwen, адаптера и Kimodo выше, а также [условия NVIDIA](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/). По оценке автора, загрузка займёт около 2,4 ГБ.

```bash
kimodo-mlx download --text-encoder qwen \
  --model soma-rp-v1.2
P="A person stands still, raises their left hand "\
"above shoulder height and waves hello, then "\
"lowers it. The right arm stays down."
kimodo-mlx generate --text-encoder qwen \
  --encoder bf16 --stream-encoder \
  --model soma-rp-v1.2 --steps 30 --seed 42 \
  --duration 3 --prompt "$P" --output wave.npz
kimodo-mlx blender wave.npz --output wave.bvh
```

Первый результат — `wave.npz`. Для переноса в Blender используется `wave.bvh`.

## Как проверить импорт

В Blender выставь 24 кадра/с. В **File → Import → Motion Capture (.bvh)** открой `wave.bvh`. Укажи `Scale 0.01`, включи **Scale FPS** и поставь `End 72`. [Инструкция по импорту для этой версии](https://github.com/ch1ppyone/kimodo-mlx/blob/v0.2.1/docs/BLENDER.md).

Длительность сцены — три секунды. Не путай 90 исходных поз с 72 кадрами при 24 кадрах/с. Скелет должен поднять левую руку выше плеча, помахать и опустить её. Правая рука всё время остаётся внизу. Если жест зеркальный, сначала сверь стороны с точки зрения самого героя.

[Все задачи по 3D-видео](video-3d.md) · [Дальше · Хват и одежда](video-3d-grip.md) · [Источники](video-3d-sources.md)

_По практикуму Before Handoff «3D-видео с ИИ. От идеи до первого монтажа», издание 2, с. 13–14. Адаптация Нейросоюза._
