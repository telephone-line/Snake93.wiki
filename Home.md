# How to use Snake93

## Whole Snake93 Function

The variable, `s`, used in this examples is defined by this code:
```js
const s = Snake93;
```

### ShowAlert
How to show a alert?
```js
s.ShowAlert("Your Text");
```

### SetWallpaper
Set the wallpaper
```js
s.SetWallpaper("URL");
```

### PlayAudio
Play's some audio.
```js
s.PlayAudio(url, song_title, song_name, ?showAlert)
```

### OpenLink
Open a link in a browser
```js
s.OpenLink("Your URL 👀");
```

### HTMLAlert
Open a alert box with HTML
**(HelpBox)**
```js  
s.HTMLAlert("<h1>👋 Hello!</h1>");
```

### SetTaskbarHTML
💡 **Tip:**
`Type`, is defined by these two: `append` and `set`
```js
s.SetTaskbarHTML('<button onClick="s.ShowAlert(\"Hello, World!\");">Click me!</button>', 'set'); // Sets the HTML
s.SetTaskbarHTML('<button onClick="s.ShowAlert(\"You clicked the second button\");">My Button 2</button>', 'append'); // Add a second button
```

### SetDesktopHTML
💡 **Tip:**
`Type`, is defined by these two: `append` and `set`
```js
s.SetDesktopHTML('<button onClick="s.ShowAlert(\"Hello, World!\");">Click me!</button>', 'set'); // Sets the HTML
s.SetDesktopHTML('<button onClick="s.ShowAlert(\"You clicked the second button\");">My Button 2</button>', 'append'); // Add a second button
```

### ProgressBar
💡 **Tip:**
You can update the progress bar using `.update(10);`
```js
var my_progression = s.ProgressBar("My Label", "My Title");
my_progression.update(10);
```

### Reboot
Reboot the system (**WARNING:** This will reset Snake93)
```js
s.Reboot();
```

## GDI Effects
### Invertcolors
Inverse the colors of the page.
```js
s.GDI.InvertColors();
```

### Rotate90Deg
Rotate the page 90 degress
```js
s.GDI.Rotate90Deg();
```