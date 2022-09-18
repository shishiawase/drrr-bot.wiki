## Methods

**login()**
| Parameter| Type | Description |
|:---------:|:----:|-------------|
| - | - | First, we always log in, thereby we get cookies for further work with the site. |

**save()**
| Parameter| Type | Description |
|:---------:|:----:|-------------|
| - | - | Saves the current logged user so that later, during failures, you can load back into it using `load()`. |
| name | String | *Optional*. Set the name of the config. Default is "config". |

**load()**
| Parameter| Type | Description |
|:---------:|:----:|-------------|
| - | - | Load the saved bot profile. If there is a config and it is loaded will return `true`, otherwise `false`. |
| name | String | *Optional*. Set the name of the loading config. Default is "config". |

**startLoop()**
| Parameter| Type | Description |
|:---------:|:----:|-------------|
| - | - | Run the loop handler to constantly update information from the room / lobby. Usually starts at the end. |
| seconds | double, int | *Optional*. Update frequency, default is 1.5 . |

**stoptLoop()**
| Parameter| Type | Description |
|:---------:|:----:|-------------|
| - | - | Stop the loop handler. |

**@timer()**
| Parameter| Type | Description |
|:---------:|:----:|-------------|
| - | decorator | Timer for performing various commands at a certain time interval, an example below. |
| seconds | int | Set time for the timer in seconds. |
| minutes | int | Set time for the timer in minutes. |
| hours | int | Set time for the timer in hours. |
```python
from drrr import Bot

drrr = Bot()
drrr.login()

@drrr.timer(seconds=10)
def loopHi():
  print("Hello.") # Print "Hello." every 00:00:10 seconds

@drrr.timer(hours=1, minutes=1, seconds=1)
def loopHiTwo():
  print("Hello2.") # Print "Hello2." every 01:01:01

drrr.startLoop()
```

**@later()**
| Parameter| Type | Description |
|:---------:|:----:|-------------|
| - | decorator | Runs the command like the timer after a certain time, but only once. |
| seconds | int | Set time for the timer in seconds. |
| minutes | int | Set time for the timer in minutes. |
| hours | int | Set time for the timer in hours. |

**@event()**
| Parameter| Type | Description |
|:---------:|:----:|-------------|
| - | decorator | Allows you to install filters for certain actions from the chat in order to further process them. One argument must be present in the function under the decorator, see an example. |
| types | Array[String] | Takes an array with the types of event. |
| command | String | *Optional*. Command to which the event will respond. It works only for type - msg \| dm \| me . |
| users | Array[String] | *Optional*. The users on which the event will respond. For response by trypcode - "#tripcode". |
```python
from drrr import Bot

drrr = Bot()
drrr.login()

@drrr.event(['msg'], '!hi')
def sayHello(talk):
  # We takes the "talk" object as a function,
  # which contains information about the current event.
  # In this case, the type of "msg" event and when the user
  # writes "!hi", our function will work, and with the help
  # of the takes "talk" we will find out the name of the person
  # who wrote the command and will answer it

  drrr.msg(f"@{talk['name']}, hello!")

# the same as @drrr.event(types=['msg'], command='!host', users=['#your_trip'])
@drrr.event(['msg'], '!host', ['#your_trip'])
def setHost(talk):
  drrr.host(talk['name']) # bot gave us the host of the room

drrr.startLoop()
# All events and that contains "talk" are given below
```