Created a base theme using light colors.

First app will load base theme and then overwrite with other skin. In this way we don't need to take margins, padding we can focus on colors only.

Although if users(developer) wants to overload padding, margins etc. it's possible. It is perfectly valid and make sense.

Consider as

BaseTheme will loaded first and after that CustomTheme will be loaded. So CustomTheme can overload any property it desires.

Why like this because in maximum cases we want to overload colors only. So it makes easier to create and customize themes.

### Examples
[Base Theme](https://github.com/speedovation/kiwi-skins/blob/master/base/base.qss)  
[Custom theme](https://github.com/speedovation/kiwi-skins/blob/master/dark/dark.qss)