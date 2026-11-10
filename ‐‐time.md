### ``(-/--)t``, ``(-/--)time``, ``(-/--)cto``

The ``--time`` command is a command you will probably see fairly high in terms of this software, this driver stack, and all ``.ks*`` files. 

``--time`` can have parameters in the function, as ``--time()``. 

``--time`` is capable of outputting actual timestamps of the sound material (the ``.kso``, or other files) with the ``cts`` parameter, or "Current Timestamp of Song", and it can also output the timestamp of the note being played using the ``n`` parameter. 

Example: ``--time(n)``, or ``--time(cts=fn[a] where 0.000 > s > 8.795)``

``--time`` can also be nested inside of a ``--fn[]()``.

Example: ``--fn[a](time(cts where 0.000 > s > 3.586)``

``--cto`` stands for "Current Timestamp Output"

The aliases exist for ease of access. All aliases function the same.