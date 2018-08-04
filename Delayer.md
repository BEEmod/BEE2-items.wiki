The **Delayer** is an item in the BEE2.4. It allows you to delay the activation or shutdown of an item.

## Usage

To use a delayer, place it in the map and connect two items to it: The item outputting the signal, and the item receiving the signal. There are three Delayer variants chosen via the Button Type option: Activation, Shutdown and Both. The timer property is used to configure how long the activation/shutdown should be delayed. During the time between the input activating/deactivating and the output activating/deactivating, a timer sound will be heard, much like a pedestal button. If the output antline is disabled, this will not play.

## Properties

- *Connect to...* - Used to connect this item to another via inputs and outputs. *Connection visibility* controls how this connection appears, and *Remove connections* can be used to remove an existing connection.
    - This item supports inputs, which activate or shut down the output after a delay.
    - This item supports outputs, which enable/disable after the delay.
- Timer property - Allows choosing a value between 3-30 and infinite. Configures the delay before the activation/shutdown of the output.

## Gallery

![icon](https://raw.githubusercontent.com/BEEmod/BEE2-items/master/packages/tspen/timers/resources/BEE2/items/logic/tspen/timer/delayer.png)
![icon_enable](https://raw.githubusercontent.com/BEEmod/BEE2-items/master/packages/tspen/timers/resources/BEE2/items/logic/tspen/timer/delayer_rising.png)
![icon_disable](https://raw.githubusercontent.com/BEEmod/BEE2-items/master/packages/tspen/timers/resources/BEE2/items/logic/tspen/timer/delayer_falling.png)
![icon_both](https://raw.githubusercontent.com/BEEmod/BEE2-items/master/packages/tspen/timers/resources/BEE2/items/logic/tspen/timer/delayer_both.png)

Delayer icons, from left to right: Combined, Activation, Shutdown, Both