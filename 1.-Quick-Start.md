# Combos

Combo output works using a ComboComputer object - similarly to the official Slippi-js parser, but with altered logic for higher quality output. See combo_example.py, py for simple multiprocessed example. Additionally, the combo detection logic is pretty heavily commented for those interested in the nuts and bolts. Everything should be pretty easy to modify for those looking to make bespoke detection logic.

To create the object that handles combo computing:

```python
example = ComboComputer()
```

To load parse the replay and load the relevant data into the object:

```python
example.prime_replay(Path)
```

To generate the list of combos for a specific slippi connect code. At the moment, the connect code is NOT optional. Additional optional keyword arguments allow toggling of the various checks that extend a combo. All are boolean flags set to True by default (hitstun_check, hitlag_check, tech_check, downed_check, offstage_check, dodge_check, shield_check, shield_break_check, ledge_check)

```python
example.combo_compute("CODE#123")
```

Filter these combos for desired criteria (helper functions included), for example, ever combo that killed that: have more than 5 hits and does more than 40%, or does more than 70%:

```python
for c in example.combos:
    if(
        c.did_kill and
        (c.minimum_length(5) and c.minimum_damage(40)) or
        (c.minimum_damage(60))
        ):
```

You can also reference the original parsed replay's metadata - contained within the StatsComputer object - to filter for character, stage, date range, opponent name/character, ranked/unranked, etc.

combo_example.py exports this filtered list to json format that is compatible with [Project Clippi](https://github.com/vinceau/project-clippi), and can be loaded in for playback with no fuss.

Combos are stored as a ComboData object (see: slippi/combo.py). Combo data includes the connect code of the player, a list of the moves used, a boolean flag for a kill, the start/end percent, the start/end frame, the death direction, and stock counts for both players. This allows for a variety of precise filtering options such as: combos contain/do not contain one or multiple instances of a move, filtering for the first, second, etc. or final move of a combo, filtering for combo frame-length, and more. 

# Stats


Stats calculation works through a StatsComputer, much like Combos in the previous section.

To create the object that handles stat computing:

```python
example = StatsComputer() # stats computer objects are reusable and don't require a file on instantiation

example = StatsComputer(file_path) # creating with a file will automatically parse the replay to prepare for 
```
Stats computers aren't just helpers for stat generation, but also `StatsComputer.players` which contains aggregated player metadata and convenience functions for exporting the data to Pandas/Polars accessible through the `StatsComputer.players[i].stats` container and the `.to_polars()`/`.to_pandas()` methods of each stat type 

To load parse the replay and load the relevant data into the object:

```python
example.prime_replay(Path) # prime_replay() clears out the old data and replaces it with a fresh replay
```

To generate the stats, either a specific stat function can be called or all available stat functions can be called. The latter also has default keyword args to selectively disable stat calculations

```python
wavedash = example.wavedash_compute("CODE#123")

take_hit = example.take_hit_compute("CODE#123")

all_stats = example.stats_compute("CODE#123", tech=False)
```

To view stats that have already been generated:

```python

stats = example.get_player("CODE#123") # container with stat types

wd = stats.wavedahes # essentially list[WavedashData], has helper functions to_polars(), to_pandas(), and to_excel()

```



