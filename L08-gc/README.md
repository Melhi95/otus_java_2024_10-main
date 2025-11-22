<div style="display: table; margin: auto;">

## Таблица c разным размером кучи
### Без оптимизаций

| Heap size | spend (ms) | sec | pref |    GC pause    |
|:---------:|:----------:|:---:|:----:|:--------------:|
|   256MB   |   46585    | 46  |  ❌   | Young GC: ~500 |
|   512MB   |   45429    | 45  |  ❌   | Young GC: ~250 |
|  1024MB   |   46852    | 46  |  ❌   | Young GC: ~125 |
|  2048MB   |   41200    | 41  |  ❌   | Young GC: ~64  |
|  4096MB   |   36460    | 36  |  ❌   | Young GC: ~32  |
|  8192MB   |   27602    | 27  |  ❌   | Young GC: ~16  |

### С оптимизацией
- Замена Integer на int (~ -36000 ms)
- Оптимизация цикла (~ -1000 ms)
- Указание initialCapacity для ArrayList (~ -200 ms)

| Heap size | spend (ms) | sec | pref |   GC pause    |
|:---------:|:----------:|:---:|:----:|:-------------:|
|   256MB   |   10613    | 10  |  ✅   | Young GC: ~50 |
|   512MB   |    9176    |  9  |  ✅   | Young GC: ~25 |
|  1024MB   |    8167    |  8  |  ✅   | Young GC: ~15 |
|  2048MB   |    7988    |  7  |  ✅   | Young GC: ~8  |
|  4096MB   |    8456    |  8  |  ✅   | Young GC: ~4  |
|  8192MB   |    9170    |  9  |  ✅   | Young GC: ~2  |

### Итоги
- Оптимальный размер кучи для данной задачи ~1024MB
</div>

