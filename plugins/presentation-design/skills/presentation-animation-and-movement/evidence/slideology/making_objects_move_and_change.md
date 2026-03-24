# Making Objects Move and Change
**Source:** Slideology, p212-213

## Key Principles

Animation creates the illusion of movement. Presentation software can create an illusion of two-dimensional (and even three-dimensional) animation. The decisions you make while animating influence how quickly the audience can process information and how much they must move their eyes.

**Critical rule:** Text dropping down and then bouncing into place is bothersome and not meaningful. Plan out what pacing makes sense, where objects will travel, and where the object is in the space.

## Core Animation Commands and Their Meanings

| Command | Perceived Meanings |
|---------|-------------------|
| Motion path | Connect, join, combine, pass, advance, speed up |
| Rotate | Change, shift, rank |
| Grow/shrink | Surpass, expand, outweigh, dominate, take over |
| Motion path + shrink horizontally | Collide, fight, pressure |
| Motion path + grow | Manage |

## Physics of Natural Motion

### Bouncing Ball Example
- As the object descends, it should move to the right to follow the angle of entry
- Impact of ground contact changes the shape of the object (circle compresses to oval)
- The shape is restored; height of the arc is shorter on exit due to energy lost from impact

### Perspective and Depth
- Objects in the foreground should be large; objects on the horizon should be small
- Apply path-based animation AND scaling effect to the same object to simulate distance
- Create a horizon and vanishing point on your slide to create the illusion of a third dimension
- Example: a two-way street effect where objects shrink or grow as they move between background and foreground

## Key Technique

Sometimes using more than one animation feature on the same object helps convey a story better -- combine motion paths with scaling, rotation, or shape changes for natural-looking movement.
