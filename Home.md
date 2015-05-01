Welcome to the thedepths wiki!

* May 1, 2015.  The de-fog effect revealed a problem with how the level memory was overlapping the screen update memory.  I will either need to refactor the level, or use a new mapper.  I plan to convert to SNROM/SUROM  MMC1 which will provide lots of PRG ROM, 8K CHR RAM and 8K PRG RAM.

* Oct 13, 2014.  The stairs are broken.  As part of adding treasure, the code that adds and processes going up and down stairs got broken.  Also, the code that shows which level you are on.
The treasure is currently accumulated using an unsafe routine, which is why the screen flickers.

