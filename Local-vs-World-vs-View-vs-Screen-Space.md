To explain all these spaces, I'll use a 2D view but the same thing applies in 3D

Everything starts in local space, relative to 0, 0, 0. This is how the mesh was stored in the file.

If you rendered everything in local space they would be stacked on top of each other like this
![Screenshot 2024-11-02 122111](https://github.com/user-attachments/assets/841690c7-7949-4c49-8bda-a362f3f6ffd3)

Next they are transformed to world space. This is what you imagine the world looking like, with everything in place, with rotation and scale.
![Screenshot 2024-11-02 121713](https://github.com/user-attachments/assets/567b01fa-4012-4172-ae9a-55b3e22b14a5)

It would be nice if the world space could just be rendered, but we need to convert the world space coordinates to screen coordinates, and that would be a lot easier if everything was relative to the camera

So the next step is view space, where everything is relative to the camera

![Screenshot 2024-11-02 122125](https://github.com/user-attachments/assets/9ecb7426-0d73-4530-bdcd-af8b95e81ce1)

Last is screen-space, where everything is flattened and scaled down

![image](https://github.com/user-attachments/assets/e5559da7-c47c-4188-a66a-76358a551d39)