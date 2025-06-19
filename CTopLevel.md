<img src="https://github.com/Dliammc/CustomPyQt/blob/main/documentation_images/wiki_c_top_level_image.png" width=50% alt="CTopLevel Image" class="center">

## Example

```python
toplevel = CTopLevel(None, width=400, height=250, title="CTopLevel")
toplevel.show()
```

## Arguments

| Argument                    | Value
| --------------------------- | -------------------------------------------------------------------------------------- |
| master                      | optional Qt Widget or PyCt widget parent                                               |
| width                       | integer, width in pixels                                                               |
| height                      | integer, height in pixels                                                              |
| x                           | integer, x position in pixels                                                          |
| y                           | integer, y position in pixels                                                          |
| title                       | string, title bar text                                                                 |
| icon                        | string, title bar icon path                                                            |
| background_color            | string, tuple: ("light color", "dark color") or single color, background color         |    
| opacity                     | float, opacity or transparency 1.0 no transparancy, 0.0 completly transparent          |
| style                       | string, none by default, optional mica or alt theme on windows 11 only using win32mica | 

## Methods

```python
.setWindowBackground(background_color)

.setWindowTheme(sytem_theme)

.setWindowIcon(icon_path)
```      