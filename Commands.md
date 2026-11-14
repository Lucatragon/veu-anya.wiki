# ``(-/--)t``, ``(-/--)time``, ``(-/--)cto``

The ``--time`` command is a command you will probably see fairly high in terms of this software, this driver stack, and all ``.ks*`` files. 

``--time`` can have parameters in the function, as ``--time()``. 

``--time`` is capable of outputting actual timestamps of the sound material (the ``.kso``, or other files) with the ``cts`` parameter, or "Current Timestamp of Song", and it can also output the timestamp of the note being played using the ``n`` parameter. 

Example: ``--time(n)``, or ``--time(cts=fn[a] where 0.000 > s > 8.795)``

``--time`` can also be nested inside of a ``--fn[]()``.

Example: ``--fn[a](time(cts where 0.000 > s > 3.586)``

``--cto`` stands for "Current Timestamp Output"

The aliases exist for ease of access. All aliases function the same.

# [allow] ``timestamp{method},action{}``

THIS IS A COMMAND I DECIDED I would want to put in, just because I thought it'd be cool.

As an extra storage saver, but also as an easy way to just go all "hey, this shi changed."

So, what do we normally have when it comes to the chart of a song in ``.kso`` form? A bunch of ``0000 0000 0000 0000``... 

What if there was a way to compress that down? 

We already know that ``0000 0000 0000 0000`` is also written as ``0000x4``, but what if we want to change the beat without making a whole mess in interruption?

Well... ``0000 0000 0000 0000`` and ``0000x4`` have something up their sleeve. If in ``[Information]`` you have a function that says:

```
!Information
   Instrument Clarinet : 0007A6A6A7E8F88E777BE0787D6897DFEBDFED98DD0D7F7EE0F0D7E80D7D... : wC
    Instrument Flute    : 00AAFE85DD93AA210E34665A68BE716E9D00FEDE6A7A88D99E77765F441B... : wF
    Factor 4, Section 4, Time 4 4, Speed 120, Offset 200
    F0 wC, F1 wF, F2 wC, F3 wF
    F0 bb 3, 000 fff
```

We can add something to it to make it so a factor, or an instrument, is allowed to NOT use note ***values*** and instead use note ***changes***.

Example:

```
!Information
   Instrument Clarinet : 0007A6A6A7E8F88E777BE0787D6897DFEBDFED98DD0D7F7EE0F0D7E80D7D... : wC
    Instrument Flute    : 00AAFE85DD93AA210E34665A68BE716E9D00FEDE6A7A88D99E77765F441B... : wF
    Factor 4, Section 4, Time 4 4, Speed 120, Offset 200
    F0 wC, F1 wF, F2 wC, F3 wF
    F0 bb 3, 000 fff
    F0 fn allow timestamp{method: measure period beat}&action{notechange=pref}
```

And now let's try making a chart!

We'll just use F0 and F1 for this command wiki lesson thing. :3

We know that to start off, we need ``F0`` and ``F1`` to be valid headers in the ``!Chart``. Let's do that first:

```
F0  000  000  000  000
F1 0000 0000 0000 0000
```

Next, we need to make some notes. This little ``!Chart`` will be 1,000 milliseconds long, but it serves as an example.

To change a note by 100 hertz (which is 256 in hexadecimal, 255 is FF), normally you write in reassignment. To make a chart with a note starting at 600 and ending at 700, you normally just type ``0700``, or ``700`` in this case with Factor 0, which is right now a Clarinet.

``timestamp{}`` changes that. It serves as an if.type block (so if you ever type ``veu kiri whatis timestamp``, it'll say ``boolean.action: something that executes a function if bool is true``). It does an action, which is normally not in an action header (``action{}``), but in this case, since it is executing a function, it is. 

``action{}`` in this case is ``notechange=pref``. This means that instead of typing ``0700`` to get to ``1792 Hertz``, you only type ``0100``, because in hexademial, ``600`` + ``100`` = ``700``. Before, ``600`` --> ``700`` = ``700``, but now it's adding. 

Subtraction with ``notechange=pref`` is done by sacrificing another byte and typing N0100, or N100 if the thousands is 0 and you can save a byte.

### Other things that can be in ``timestamp{} include``: