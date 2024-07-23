When executing 'su' command in the terminal, the terminal will always say 'Operation not permitted'.

The 'su' file is inaccessable even you set it to 777.**(THE MAGISK APP ITSELF CANNOT GET ROOT ACCESS TOO)**.

_but you can still use 'magisk su' command to get root access.That's weird, huh?_

Well. Unfortunately, vivo had done some **"MAGICAL"** restrictions inside their official ROMs _(even the official debug build roms can't execute 'su' directly ,WTF vivo!)_ ,you can't execute **ANYTHING WHICH IS NAMED 'su'** directly.

But actually you can bypass those restrictions by simply rename 'su' to 'suu' and enjoy root access XD

(tested on my own vivo device)

![~~~](https://github.com/4accccc/randomstuffs/blob/main/vivo%20su.jpg?raw=true)
