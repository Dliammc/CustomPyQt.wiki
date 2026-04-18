<img src="https://github.com/Dliammc/CustomPyQt/blob/main/documentation_images/wiki_c_combobox_image_light.png" width=45% hspace="10px" vspace="10px" alt="CButton Image" class="center">
<img src="https://github.com/Dliammc/CustomPyQt/blob/main/documentation_images/wiki_c_combobox_image_dark.png" width=45% hspace="10px" vspace="10px" alt="CButton Image" class="center">

## Example

```python

combobox = CComboBox(app, values=["One", "Two", "Three"], current_value="CComboBox")

```

## Arguments

| Argument                  | Value                                                                            |
| ------------------------- | -------------------------------------------------------------------------------- |
| master                    | self, Any PySide Qt Widget or PyCt Widget                                        |
| width                     | integer, width in pixels                                                         |
| height                    | integer, height in pixels                                                        |
| values                    | list: [string, string, ...], menu item's text values                             |
| current_value             | string, default menu value or text value when there is no menu items             |
| tooltip                   | string, tooltip                                                                  |
| font_family               | string, font                                                                     |
| font_size                 | integer, font size in pixels                                                     |
| font_style                | string, font style                                                               |
| border_width              | integer, border width in pixels                                                  |
| menu_border_width         | integer, menu border width in pixels                                             |
| item_border_width         | integer, menu item border width in pixels                                        |
| corner_radius             | integer, corner radius in pixels                                                 |
| text_color                | tuple: ("light color", "dark color") or single color, text color                 |
| background_color          | tuple: ("light color", "dark color") or single color, background color           |
| border_color              | tuple: ("light color", "dark color") or single color, border color               |
| hover_color               | tuple: ("light color", "dark color") or single color, hover color                |
| menu_background_color     | tuple: ("light color", "dark color") or single color, menu background color      |
| menu_border_color         | tuple: ("light color", "dark color") or single color, menu border color          |
| item_text_color     | tuple: ("light color", "dark color") or single color, menu item text color |
| item_background_color     | tuple: ("light color", "dark color") or single color, menu item background color |
| item_border_color         | tuple: ("light color", "dark color") or single color, menu item border color     |
| item_hover_color         | tuple: ("light color", "dark color") or single color, menu item hover color     |
| hover_color               | tuple: ("light color", "dark color") or single color, menu item hover color      |
| disabled_text_color       | tuple: ("light color", "dark color") or single color, disabled text color        |
| disabled_background_color | tuple: ("light color", "dark color") or single color, disabled background color  |