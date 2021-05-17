# Important Components

# Variables
| Type          | Name            | Description |
| ------------- | --------------- | ----------- |
| UiTextElement | TextBlockAlerts |             |
| GameMode      | GameMode        |             |

# Functions
## SetErrortext()

### Inputs
| Type | Name | Description                       |
| ---- | ---- | --------------------------------- |
| Text | Text | The error message to be displayed |

Displays the passed and sets a timer with a 2 seconds delay, before calling HideAlerts()

> Could make the duration a parameter

## HideAlerts()
Sets the opacity of __TextBlockAlerts__ to 0.