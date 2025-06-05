```
# To move around pane, first break it with "<prefix> !" (will break it into a separate window)
# then from within the pane send it to the window selected with "<prefix> s" below.
# Note the window must be preceded with ":", eg. :1                                
bind-key s command-prompt -p "send pane to:"  "join-pane -t '%%'"               
```

Or manually

1. Break pane into a separate window `<prefix> !`
2. `<prefix>:` then type `:join-pane -s 2:0 -t 0.1`

