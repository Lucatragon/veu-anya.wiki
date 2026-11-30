This page is dedicated to Tadashii. This page exists in this wiki to add awareness of the functionality inside of Veu Anya.

### What is Tadashii? 

Tadashii is a programming language that Lucatragon personally developed inside of a JavaScript sandbox that is being evolved into the runtime of C and Ruby. It uses human-like language-based operators with the goal of being a Swiss Army knife of utility inside of both a digital audio workstation, or DAW, ***and*** an extensive video editor, or EVE, not to mention a lenient and open videogame engine (what we like to call LOVE). The core functions of Tadashii range from playing a specific chapter of a movie if the viewer has watched part of it, to dilating the waveform of a synth drumset based on the percentage of battery life the viewer has, and changing the outfit of a character based on timezone. With only 128 vanilla string-based operators (not including math) covering all three massive scopes, Tadashii aims to be both user-friendly, user-expansive and not only that; free for everyone to develop for, and a wake-up call to modern-day development in all fields.

You program in Tadashii using human-based operators, and this is something not every language has. For example, Tadashii has 5 different ways to say "equals": ``equals``, ``Solve for``, ``e=``, ``=``, and ``to`` (although the last one doubles as an assignment call). This means language such as ``Solve for var.Points div var.Time to var.FinalScore``, which could natively be spoken by English-speakers, is also natively supported in Tadashii. Likewise, Tadashii has 2 different boolean operators: ``if``, and ``is``, with multiple filler words and sub-operators, just so you can better program using whatever language syntax you know by heart. While this language was structured around its ancestors who used ``if (Score != 0) { }`` and ``if score != 0 \n # whatever logic you want \n end``, Tadashii instead uses ``if.var.Score is not 0``.

### What are the core rules of Tadashii? 
1. You must use filler words logically and respectfully to the core English language - failure to do so could result in Tadashii not knowing what you're talking about. Filler words do not have to be used.
2. Tadashii must remain human-readable toward general audiences
3. Variables must have special rules:
  - You cannot name two variables the same name even of different types
  - You cannot set two variables the same alias
  - You must not be forced into declaring variable information that already exists.
    - example: if ``new var i Score``, you must not be forced into ``if var i Score is . . .``, and you must be allowed to do ``if Score is . . .``
4. Alongside 3a, you must not be forced into declaring array information that already exists. This includes names, specified Byte limits (e.g. ByteMaxSizeTotal and ByteMinSizeEntry), and parameters.
  - This also includes disinitialization using kill methods and using nonexist methods. (More on that on another page)
    - An example is an array named Leaderboard could have its first eight entries uninitialized but its ninth entry is initialized. Tadashii must allow that. 
5. Functions should have a stated name and purpose that ties into at least one of these arts: music, video and gaming, with a goal of all three. 
  - This means for example, ``--time``, should be available in as many arts as possible, however some might not have a use for this command, in which case redundancy should and will be mediated.