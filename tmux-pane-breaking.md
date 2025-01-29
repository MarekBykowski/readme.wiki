```
# To move around pane, first break it with "<prefix> !" (will break it into a separate window)
# then from within the pane send the pane to the window selected with "<prefix> s" below.
# Note window must be preceeded with ":", eg. :1                                
bind-key s command-prompt -p "send pane to:"  "join-pane -t '%%'"               
```
