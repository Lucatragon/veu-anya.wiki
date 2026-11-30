# ``(-/--)t``, ``(-/--)time``, ``(-/--)cto``

The ``--time`` command is a command you will probably see fairly high in terms of this software, this driver stack, and all ``.ks*`` files. It is an action block, in particular, ``action.time``, meaning ``veu kiri whatis --time`` will output ``action.time: a function which needs timestamp output``

``--time`` can have parameters in the function, as ``--time()``. 

``--time`` is capable of outputting actual timestamps of the sound material (the ``.kso``, or other files) with the ``cts`` parameter, or "Current Timestamp of Song", and it can also output the timestamp of the note being played using the ``n`` parameter. 

Example: ``--time(n)``, or ``--time(cts=fn[a] where 0.000 > s > 8.795)``

``--time`` can also be nested inside of a ``--fn[]()``.

Example: ``--fn[a](time(cts where 0.000 > s > 3.586)``

``--cto`` stands for "Current Timestamp Output"

The aliases exist for ease of access. All aliases function the same.

__***WHY***__ would you need ``--t``? You might need it for fades, automation, rendering, animation (``mwahahahahahhahaha`` >:3), or anything else that uses time.

# [allow] ``timestamp(method),action()``, or ``timestamp(m),fn[a]()``

THIS IS A COMMAND I DECIDED I would want to put in, just because I thought it'd be cool.

As an extra storage saver, but also as an easy way to just go all "hey, this shi changed." This is a conjoined block, which outputs ``action.time:output(boolean.action),conjunction,function.action`` when in a terminal typing ``veu kiri whatis timestamp(method),action()``.

### Are ``timestamp()`` and ``--t`` the same? 

Yes and no. ``-t`` is not part of ``timestamp()``, but ``timestamp()`` is a part of ``--t``, in this case the ``:output`` parameter. This means that typing ``veu kiri outputis info --t`` will show ``timestamp(), parameters(method), is.type boolean.action, serves.type action.type:output, output.type.required.bool true, required.output [ forced, fn[a]() ]``. ``veu kiri outputis --t`` will just show ``timestamp()``.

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
    F0 fn allow timestamp(method: measure period beat end)&action(notechange=pref)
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

``timestamp()`` changes that. It serves as an if.type block (so if you ever type ``veu kiri whatis timestamp``, it'll say ``boolean.action: something that executes a function if bool is true``). It does an action, which is normally not in an action header (``action()``), but in this case, since it is executing a function, it is. 

``action()`` in this case is ``notechange=pref``. This means that instead of typing ``0700`` to get to ``1792 Hertz``, you only type ``0100``, because in hexademial, ``600`` + ``100`` = ``700``. Before, ``600`` --> ``700`` = ``700``, but now it's adding. 

Subtraction with ``notechange=pref`` is done by sacrificing another byte and typing N0100, or N100 if the thousands is 0 and you can save a byte.

### Other things that can be in ``timestamp() include``:
* ``method: hertz``, which allows you to set the timestamp to be what would mimic lossless audio at 48 kHz, at the same time, it is 20% bigger than WAV if you do this, however it can surprisingly be pretty damn lightweight if say, you have ``Time 8 4`` (which creates 16 measures per newline) and 80% of the song ends up being ``0000x10``.
* ``method: .output``, which outputs the current ``timestamp{}`` method that is right now set, which by default if not configured is ``measure period beat``.
* ``method: measure period beat``, which makes the music in the DAW left to right, top to bottom.
* ``method: inverse-measure period beat``, which makes the music in the DAW right to left, top to bottom.
* ``method: inverse-beat period measure``, which makes the music in the DAW top to bottom, left to right, which is inspired by some Taiwanese and Hong Konk writing styles in which they write top to bottom, right to left.
*  ``method: beat``, which makes the music in the DAW top to bottom, like Etterna or ArrowVortex, which are like DanceDanceRevolution.
* ``method: inverse-beat``, which makes the music in the DAW bottom to top, similar to Guitar Hero.
* ``method: inverse-beat type=line morph=fade&archin&archout piano``, which makes the music in the DAW bottom to top, with different instruments playing notes in the position they would be on a piano, snapping onto the grid, with different notes next to each other appearing like they are linked. Without ``piano``, it serves the same sort of animation style for notes as Arcaea, a mobile rhythm game. 
* ``method: inverse-funnel.hertz``, which makes the music in the DAW move from the inside of a funnel outward, with the 12 o'clock position being 0 Hertz, and 20 000 Hz or more being the 12 o'clock position again.
* ``method: inverse-funnel.channel``, which makes the music in the DAW move like ``inverse-funnel.hertz``, except the 12 o'clock position is the 0th Factor (the first instrument).
* ***with the above two scripts, you can remove ``inverse-`` from the argument and get the opposite effect.***

These are literally all ``methods`` whose only purpose is to be visually appealing to all audiences.

You will be able to trigger ``DAW mode`` viewing in Kiri Player by going to ``[in the app] Taskbar, near title > "View" > "DAW mode"``

# ``action()``, or ``fn[a]()``

Literally virtually anything can be an action. 

"Virtually anything"? Yes, if ``veu kiri regex {serves.type OR is.type OR output.type IS action. OR slave.action}, frog``, where ``frog`` is the command, and it outputs ``fn: true``, it can be inside of a function, and it is technically a standalone function.

### What are the parameters of an action? Surely it can't do everything?

It __***can***__ do virtually everything. Here's an example:

```
!Information
    Instrument Flute FF5F5FF8F5F96F98F6549F5F08F5F8F64F9F59F ... : iW :< yes I know this is gibberish >:
    Factor 1
    fn.code is zzz
    fn.clo[a](--t(ms.x).output).output
    fn.opt[a](if.this(--t(timestamp(method: measure period note).output& conv.divided 1000) & last.output 
<= 0.400 & parameters.last.operator = phase.fade.iW).true,action(sudo output battery percentage 'using 
preffered methods' is true).hertz --> iW.currentNote & var.i.Bat = last.output)
```

Now, whenever we call ``fn.clo``, it will notify the DAW of the output of an action, which in this case, it is asking ``--t`` what the current millisecond is, without the second (meaning 1m 42.420s outputs "420").

``fn.opt`` does a lot of different things though! Thankfully, you don't have to be a nerd to read it!

```
    fn.opt[a](if.this(--t(timestamp(method: measure period note).output & conv.divided 1000) & last.output 
<= 0.400 & parameters.last.operator i= phase.fade.iW).true,action(sudo output battery percentage 'using 
preffered methods' is true).hertz --> iW.currentNote & var.i.Bat = last.output)

Let's say phase fade needs 1 note to fully execute, and the current timestamp is 00H 01M 42S 420M.

fn.opt                         Function OPT
[a]                            is an action...
(                              with the parameters...
  if.this                      IF
  (
    --t                        Time
    (
      timestamp(...)           The Time output needed is default. This means what's outputted is 420 
      .output                  Isolate the output, we need that. 
      & conv.divided 1000      Now divide the result by 1000. What's outpuuted is 0.420

                               In this case, IF Time.output, which is 0.420,
    )
    &                          AND
    last.output                Compare the last output we just isolated
    <=                         IF it is less than or equal to
    0.400                      0.400                                                     TRUE
    &                          AND
    parameters.last.operator   The parameters of the time command
    i=                         included
    phase.fade.iW              Fade Phase of iW (Instrument Flute F0) (which by default is true if it's 
                               already a thing in the DAW, so let's assume it's true)
    ).true                     is TRUE (which is true)
    ,                          then
    action(...)                perform the action of what Kiri says is:
                                 OUTPUT Battery0 Percentage using standard methods (so like, using upower
                                 if Sudo is enabled, which if it's not then it'll silently fail)
    .hertz                     Convert that output of the action into Hertz
                             
                             ! Note: Normally this is done by doing ".output & last.output conv.hertz" instead
                               of just .hertz
    -->                        Which is now...
    iw.currentNote             The current note of iW (Instrument Flute F0) (in Hertz)
    &
    var.i.Bat                  variable INTEGER named Bat
    =                          is
    last.output                what we just did, setting the current note of iW (Instrument Flute F0) in Hertz,
                               which we assume this function wants to store what that number was for some reason, 
                               maybe for automation.
    )                          
DONE
```

That's a long output function, but it outputs correctly. And that in the end is all that matters.

# ``--query()``, with inputs ``note``, ``measure``, ``.num``, and ``.ofm``

So this one is very interesting. WHAT DOES IT DO?

There are two display modes in Anya's DAW: Advanced mode and Simple mode. This is strictly a Simple mode option, or Advanced under a function that is of type ``cast``, but you can still write plugins with it regardless of what viewing mode you are in. This plugin simply tells an instrument to play X note. 

So... what... again, does it do? I haven't explained fully yet.

Say you have a coordinated pattern of notes you want to play. Let's say it's every third note but repeat every measure. That on the map would go something like:

```
X00X00X0 X00X00X0 X00X00X0 X00X00X0
```

Now there is a way to simplify that, but it involves math. 

The correct way to simplify it is:

```
!Instrument
new Pattern "Drums every Third" dA (
    output.True.if.this(--query(every 3 start @ 1 restart if.this(--query(--cto.note, base this.cto.Measure).output e= 1))[
    instrument.Volume = normal, output.if.this(false)["0%".output]]
    instrument.Data = iD1
    instrument.Data.method = play.always loop
) 
...
!Chart
F0 0000 0000 0000 0000 0000 0000 0000 0000
F1 dA
F2 043E 031A 21D3 332A 101A 229A 3398 0191
F3 etc...
F4 etc...
F5 etc...

/* note that 'etc...' is not actually part of a chart */
```

### Why would you use this? 
* In this case, it has saved 37 bytes of data, and in the case of a typical 80-measure song, that's about 3 KB of data saved.
* In the case of songs with typically 6 to 12 factors, implementing this change can show ``!Chart`` savings of up to 80% or more if implemented correctly.

### Why would you not use this? 
* It makes your song repeat - ignore if your genre of music actually supports that change.
* Sometimes, it's easier to actually make the instrument sound how you want it to than to query the timestamp and do all that for minimal changes in some cases.

[I will edit this when more commands come to my head or when I see more need to fill the roster.]