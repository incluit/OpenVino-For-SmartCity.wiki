# NEAR MISSES
Taking into account the parameters defined and described for collision events (see 3. Collision Detection), our initial approach for detecting near misses events we will considered the following scenarios:

1) Cars that are going into cross direction and suddenly decrease their velocity and change their direction to avoid a collision.
2) Pedestrians crossing by the street without using the crosswalk.
3) Car that goes out of the street in direction to sidewalk or "no street" area.
4) Cars that don't decrease velocity when going into cross direction with people passing through crosswalks. 

In order to verify the proposed scenario (3-4), we will need to extend the Areas of Interest by including "Crosswalks" as well as "No Street Area". This second case will be helpful for example to detect traing tracks as dangerous zones.

