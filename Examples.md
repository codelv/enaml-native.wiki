### Hello world

```python
from enamlnative.widgets.api import *

enamldef ContentView(LinearLayout):
    TextView:
        text = "Hello world!"

```


### Text Input 

```python
from enamlnative.widgets.api import *

enamldef ContentView(LinearLayout):
    EditText: et:
       pass
    TextView:
        text << "You typed: {}".format(et.text)

```


### Toggle Switch 
You can handle Switch, CheckBox, and ToggleButton checked changes with the `checked` attribute.

```python
from enamlnative.widgets.api import *

enamldef ContentView(LinearLayout):
    Switch: sw:
       pass
    TextView:
        text << "Switch state: {}".format(sw.checked)

```



### Button 
You can handle button clicks with the `clicked` event.

```python
from enamlnative.widgets.api import *

enamldef ContentView(LinearLayout):
    Button: btn:
       attr clicks = 0
       clicked :: self.clicks +=1
    TextView: txt:
       text << "Clicked: {}".format(btn.clicks)

```




### Clickable 
Any `View` can be made clickable by setting `clickable=True` and using the `clicked` event.

```python
from enamlnative.widgets.api import *

enamldef ContentView(LinearLayout):
    TextView: txt:
       attr clicks = 0
       text << "Click me: {}".format(self.clicks)
       clickable = True
       clicked :: self.clicks +=1

```