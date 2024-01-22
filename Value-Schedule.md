### ValueSchedule
This node interpolates float values as well as calculates expressions given by the user through the text input.

To keyframe a value, you need to format it correctly.

```
#: (value)
```

where ```#``` is you keyframe (as a whole number) and ```value``` is your value or expression.

A colon (```:```) needs to be placed between the key number and the value amd the value needs to be enclosed in parenthesis (```()```). If you plan on having a value after, make sure you have a comma (```,```) at the end of the keyed value or there will be an error.

An example of syntax is as follows:
```0: (0.0), 24: (0.8), 48: (6%t), 72: (-cos(0.5*t/12))```

-----