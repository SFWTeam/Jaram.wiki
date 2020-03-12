Welcome The Jaram.
Plugin Create For 3 Step!

###  1- 

Create Files
(just *.py)

### 2-

I used *.py instead main.py

Open The Main.py(*.py)

And Put The Codes.

### 3-

`from src.main.Jaram.plugin.Plugin import enaepl as epl`
`from src.main.Jaram.plugin.Plugin import addcmd as acmd`

The Code Is get The Plugin File Good For You

Add The Codes:

`epl('plugin name', 'plugin version', 'plugin author', 'plugin api')`
`acmd('command', 'command description', 'code')`

Finish! Easy :D

Example:

from src.main.Jaram.plugin.Plugin import enaepl as epl
from src.main.Jaram.plugin.Plugin import addcmd as acmd

epl('test', '1.0', 'GianC-Dev', '1.0')
acmd('test', 'test', 'print("test")')