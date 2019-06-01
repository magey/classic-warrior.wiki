### Parry haste
Initial analysis of all the data we have shows this behavior for NPC parry (the blue line is time remaining on swing, the orange line is the haste):

![NPC parry haste](https://user-images.githubusercontent.com/44882404/58754237-7c02c400-84d4-11e9-8fa8-6132c255b509.png)

Player parry seems to follow the same rules (we don't have nearly as many data points though so it's noisier):

![Player parry haste](https://user-images.githubusercontent.com/44882404/58754261-f9c6cf80-84d4-11e9-8887-7f57c8800e80.png)

In summary:
```
If time remaining > 60%, reduce by 40% of speed
If time remaining < 20%, no reduction
Otherwise, reduce by (time remaining - 20%)
```