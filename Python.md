
https://pydle.net/

``` python
gridColors = [
  "     ",
  " ooo ",
  "obobo",
  "o r o",
  "o   o"
]
x = 0
y = 0
colorLookup = {
    " ": "black",
    "o": "orange",
    "b": "blue",
    "r": "red",
    "y": "yellow"
}
for rowColors in gridColors:
    for char in rowColors:
        pydle(x, y, "", colorLookup[char])
        x = x + 1
    x = 0
    y = y + 1
