## Globals

Every node has a access to _**Global variables**_. If you want to transfer data globaly (without wires) use this method.

To put value in global scope use: `G['name_of_global_variable'] = value` _('G' means global)_

![pyno](https://github.com/honix/Pyno/blob/master/screenshots/wiki/set.PNG)

_(Setter code)_

***

![pyno](https://github.com/honix/Pyno/blob/master/screenshots/wiki/get.PNG)

_(Getter code)_

***

## Stores

Every node has they own _**Stores**_. This information stored in your node and turning your node from just function to object with data.

To store value use: `S['name_of_variable'] = value` _('S' means store, save)_

![pyno](https://github.com/honix/Pyno/blob/master/screenshots/wiki/save.PNG)

_(Try and except is for initialize variable before reference to it)_

***

With stores we can create sensors:

![pyno](https://github.com/honix/Pyno/blob/master/screenshots/wiki/change.PNG) 

_(Returns True if value was changed)_

***

![pyno](https://github.com/honix/Pyno/blob/master/screenshots/wiki/framediff.PNG) 

_(Returns one frame value difference)_
