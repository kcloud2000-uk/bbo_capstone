# The eight functions

Each function takes a point in a box and returns one number. We know nothing else about it. The goal is always to maximise. F3 and F6 are costs that were negated, so higher is still better.

| Function | Inputs | Initial points | Goal | In one line |
|---|---|---|---|---|
| F1 | 2 | 10 | Maximise | A flat field with a few hidden sources. Only a point very close to a source reads above zero. |
| F2 | 2 | 10 | Maximise | A noisy score from a mystery model, with several local peaks. |
| F3 | 3 | 15 | Maximise (negated cost) | The side effects of a mix of three compounds, negated. |
| F4 | 4 | 30 | Maximise | The gap between a fast approximate model and a slow exact one, for stock placement across warehouses. Many local peaks. |
| F5 | 4 | 20 | Maximise | How much a factory reaction produces. One main peak is expected. |
| F6 | 5 | 20 | Maximise (negated cost) | A recipe with five ingredients, scored by penalties. The best score is close to zero. |
| F7 | 6 | 30 | Maximise | The score of a machine-learning model with six settings. |
| F8 | 8 | 40 | Maximise | A score that depends on eight inputs. Strong local peaks are a realistic target. |

The stories are only a guide to the shape of each problem. The real functions stay hidden. Counts of points are in the [data sheet](datasheet.md).
