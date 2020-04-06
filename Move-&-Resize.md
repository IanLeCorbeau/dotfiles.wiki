Default keyboard shortcuts:

**`Alt + Left,Right,Up,Down`**: move window in corresponding direction

**`code`**:
```xml 
    <!-- Move/Resize with keyboard -->
    <keybind key="A-Left">
      <action name="MoveRelative">
        <x>-5</x>
      </action>
    </keybind>
    <keybind key="A-Down">
      <action name="MoveRelative">
        <y>5</y>
      </action>
    </keybind>
    <keybind key="A-Right">
      <action name="MoveRelative">
        <x>5</x>
      </action>
    </keybind>
    <keybind key="A-Up">
      <action name="MoveRelative">
        <y>-5</y>
      </action>
    </keybind>
```

-------------

**`Mod4 + Left,Right,Up,Down`**: Increase window size, each sides separately

**`code`**:

```xml
    <keybind key="W-Left">
      <action name="ResizeRelative">
        <left>5</left>
      </action>
    </keybind>
    <keybind key="W-Right">
      <action name="ResizeRelative">
        <right>5</right>
      </action>
    </keybind>
    <keybind key="W-Up">
      <action name="ResizeRelative">
        <top>5</top>
      </action>
    </keybind>
    <keybind key="W-Down">
      <action name="ResizeRelative">
        <bottom>5</bottom>
      </action>
    </keybind>
```

----------

**`Mod4 + Alt + Left,Right,Up,Down`**: Decrease window size, each side separately

**`code`**:

```xml
    <keybind key="W-A-Left">
      <action name="ResizeRelative">
        <right>-5</right>
      </action>
    </keybind>
    <keybind key="W-A-Right">
      <action name="ResizeRelative">
        <left>-5</left>
      </action>
    </keybind>
    <keybind key="W-A-Up">
      <action name="ResizeRelative">
        <bottom>-5</bottom>
      </action>
    </keybind>
    <keybind key="W-A-Down">
      <action name="ResizeRelative">
        <top>-5</top>
      </action>
    </keybind>
```

----------

**`Mod4 + Alt + minus,plus(equal)`**: Increase/decrease window size

**`code`**:

```xml
    <keybind key="W-A-minus">
      <action name="ResizeRelative">
        <left>-5</left>
        <right>-5</right>
        <top>-2</top>
        <bottom>-2</bottom>
      </action>
    </keybind>
    <keybind key="W-A-equal">
      <action name="ResizeRelative">
        <left>5</left>
        <right>5</right>
        <top>2</top>
        <bottom>2</bottom>
      </action>
    </keybind>
```