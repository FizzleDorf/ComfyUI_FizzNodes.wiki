Welcome to the ComfyUI_FizzNodes wiki. Here you can read about the functions of this repo's nodes and resources to help with experimentation and production of your projects. You can use the side bar to navigate through the documentation.

## Installation

For the easiest install experience, install the [Comfyui Manager](https://github.com/ltdrdata/ComfyUI-Manager) and use that to automate the installation process.
Otherwise, to manually install, simply clone the repo into the custom_nodes directory with this command:
```
git clone https://github.com/FizzleDorf/ComfyUI_FizzNodes.git
```
and install the requirements using:
```
.\python_embed\python.exe -s -m pip install -r requirements.txt
```
If you are using a venv, make sure you have it activated before installation and use:
```
pip install -r requirements.txt
```

## Important!

Instructions | Example
---|---
Regular prompt schedule nodes require an int primitive node set to incremental after generating in the current_frame input. To set this up, simply right click on the node and convert current_frame to an input. Then, double click the input to add a primitive node. Set the node value control to increment and the value to 0. The primitive should look like this: | ![primitiveNode](https://github.com/FizzleDorf/ComfyUI_FizzNodes/assets/46942135/c78063c8-8542-484b-a15c-1f47a8c2d489) 
The text inputs ```pre_text``` and ```app_text``` are for appending or prepending text to every scheduled prompt. The primitive that is made from double clicking the input is single line and might be a little inconvenient. I reccomend using the TextBox from these [modded nodes](https://github.com/Derfuu/Derfuu_ComfyUI_ModdedNodes) as the input for either of these inputs. This node suite also has a lot of math operator nodes that can come in handy when using these nodes. | ![text box](https://github.com/FizzleDorf/ComfyUI_FizzNodes/assets/46942135/df865a30-cf1c-4479-9ca4-c319486aabc5)
The Prompt Scheduler has multiple options that need to be converted to an input in order to properly use them. The Prompt weight channels (```pw_a```, ```pw_b```, etc.) can take in the result from a Value scheduler giving full control of the token weight over time. | ![value example](https://github.com/FizzleDorf/ComfyUI_FizzNodes/assets/46942135/24dbd807-920c-40ea-bb9c-8b8ce556402d)
An example setup that includes prepended text and two prompt weight variables would look something like this: | ![example setup](https://github.com/FizzleDorf/ComfyUI_FizzNodes/assets/46942135/24156699-dfce-487b-a1a7-009d6c7a8507)

"Note: I used [keyframe string generator](https://www.chigozie.co.uk/keyframe-string-generator/) to manually set the animation curves in the value schedule."
