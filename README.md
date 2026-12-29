Gridboard is an alternative to classic solderless breadboards.

The main feature of a gridboard is that all contact points are independent by default.
So you can place all the components in any arrangement you draw on paper or want to use on a PCB. Any 2D layout is possible.

![Gridboard overview](images/overview.png)

After you place the components and jumper wires, they are still electrically isolated from each other since all contact points on the board are independent and you can't put two component leads or jumper wires in one socket hole. And all that remains to do is to connect the required adjacent points on the board to each other, forming electrically connected groups of points.

<img src="images/group.png" width="30%">

To make this possible, the board is double-sided: the back mirrors the front. So on the bottom side you have the same contact points, each soldered to the corresponding point on the front side. And you should connect the required adjacent points to each other by inserting a *tetris jumper* into them from the back side.

<img src="images/sockets_and_tetris_jumpers.png" width="75%">

Tetris jumpers can come in different shapes to fit any required group of contacts.

There are also power rails along each edge of the board (like on a classic breadboard).
You can connect the required points to power and ground through wires on the back side of the board so you do not spoil the front side. On the front side, you can mark the corresponding points with red (power) or white (ground) flags. The flag is just a single-pin colored header.

In my particular implementation, the board is made from standard 2×20 female pin headers. Each socket hole is sized for leads about 0.6 mm in diameter. To make thin resistor and capacitor leads fit, I had to solder single-pin headers onto the leads of each of the corresponding components.

<img src="images/components.png" width="30%">

![Gridboard overview](images/overview_vert.png)
