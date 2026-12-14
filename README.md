# football_rl

Environment for our RL project.
One play is one episode. It needs only numpy and pygame

```
pip install -e ".[render]"
```

```python
import football_rl as fb

env = fb.make(n_wr=3, n_ol=2, n_def=5, defense="zone", wr_routes=["post", "go", "slant"])
state, info = env.reset()                        # state: one flat float32 array with the full game
env.actions["qb"]                                # ['stay', 'left', 'right', 'throw_wr1_lead0', ...]
state, reward, terminated, truncated, info = env.step({"qb": 4})
```
