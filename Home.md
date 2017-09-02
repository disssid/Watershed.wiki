# Welcome to the Watershed Change log!

### 08/25/2017 - a7aadb082297f9b2ffd3a0767e7237e032ea74e0

***

1. added a text view to the Hue dialog to display an error status
2. added a constraint check on the lower and upper bounds on the hue ranges, to make sure the lower bound is less than the upper bound
3. in case of failure of the above condition, the text view is updated with the error message.
4. in case the user clicks the "Ok" button with lower bound greater than the upper bound, the dialog is re displayed with the error message in the text view and the values that were earlier selected.


***

***

### 08/30/2017 - b8080d4a25aebb71b5839cc21e74de8bf3526e75

1. changed the two seek bars in the Hue range selection layout to a multi slider
2. range slider used is from repo https://github.com/apptik/MultiSlider
3. set the range slider constraints

***