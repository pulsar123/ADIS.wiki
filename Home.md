Welcome to the Asteroid_detector wiki!

An example of the code operation: using a time sequence for a very faint moving object - interstellar comet 3I/Atlas. The sequence consists of 147 images with 30 seconds exposures taken on July 15, 2025, when the comet was very faint (around 17.3 mag) - too faint to be seen in the individual images. The telescope was RC with 200mm aperture, f/8. The pixel scale is 0.37"/pixel. The images were taken under bright sky pollution conditions (Bortle 7-8). The camera was SVBony SV705C (not cooled).

The background is extremely busy (a dense part of the Milky Way) - around 5000 stars. Here is the stacked image (registered on stars) for the sequence (the comet is too faint to be seen in the stacked image):

![master_crop](https://github.com/user-attachments/assets/29dd9515-03ee-46fe-b887-ab94dd472ffb)

Here is the image sequence stacked using the comet ephemerides alignment feature of the package ASTAP. The comet is now visible, but just barely, because of the busy stellar background:

<img width="1293" height="796" alt="Screenshot 2026-03-04 110021_resize" src="https://github.com/user-attachments/assets/1e4b37ea-cedd-4d65-9e45-f067aa1a82d7" />

Here I used StarNet AI-based tool to remove stars from every image in the sequence, and then stack it on the comet using ASTAP:

<img width="1281" height="799" alt="Screenshot 2026-03-04 110650" src="https://github.com/user-attachments/assets/b0c66182-c97b-40e9-bf6e-83972536516a" />

The comet is now more visible, but the star residuals are still very prominent.

Finally, here is the application of my code reconv - applied to each image in the sequence, then stacked using ASTAP:

<img width="1284" height="793" alt="Screenshot 2026-03-04 103635_resize" src="https://github.com/user-attachments/assets/b85f6e96-ffd0-4231-9b45-d7ab84177cbb" />

The comet now really stands out against the background, with the star trails effectively eliminated. 

With this approach it should be feasible to do automatic asteroids/comets discovery in astronomical image sequences - this will be the second part of my software package.
