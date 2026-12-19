# tiniest snake game

a playable 2d snake game in 238 bytes of html + js (253 chars as a data uri)

## how to play

copy this, paste it into your browser address bar, and hit enter:

```
data:text/html,<body onload="s=[f=d=1];onkeydown=e=>d=[16,-1,-16,1][e.which&3];setInterval('s.includes(h=s[0]+d&255)?s=[d=1]:(s.unshift(h),h-f?s.pop():f=f+94&254);c.width|=0;[f,...s].map(v=>c.getContext`2d`.fillRect((v&15)*8,v/2&-8,7,7))',99)"><canvas id=c>
```

(if your browser deletes `data:` when you paste it, just type `data:` first then paste the rest)

use arrow keys to move. edges wrap around, hitting yourself restarts the game.

## how it works

- `<body onload="...">` runs as soon as `<canvas id=c>` loads, no `<script>` or closing tags needed
- `[16,-1,-16,1][e.which&3]` maps arrow keys (37-40) using `&3` so we don't have to subtract 37
- `h=s[0]+d&255` wraps the snake around the 16x16 grid
- `f=f+94&254` moves the food around pseudo-randomly without `Math.random()`
- `c.width|=0` clears the canvas every frame
- `(v&15)*8` and `v/2&-8` avoid `%` so it doesn't break the `data:` url

if you can make it even smaller without breaking the data uri, open a pr
