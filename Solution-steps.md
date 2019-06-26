The first step when using the direct stiffness method is to identify the individual elements which make up the structure.

![](https://upload.wikimedia.org/wikipedia/commons/5/52/DSMImage1.png)

Once the elements are identified, the structure is disconnected at the nodes, the points which connect the different elements together.

![](https://upload.wikimedia.org/wikipedia/commons/a/ae/DSMImage2.png)

Each element is then analyzed individually to develop member stiffness equations. The forces and displacements are related through the element stiffness matrix which depends on the geometry and properties of the element.

A truss element can only transmit forces in compression or tension. This means that in two dimensions, each node has two degrees of freedom (DOF): horizontal and vertical displacement. The resulting equation contains a four by four stiffness matrix.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/3fc2a1cec439092f5b646a5f80b79736a30e527b)


A frame element is able to withstand bending moments in addition to compression and tension. This results in three degrees of freedom: horizontal displacement, vertical displacement, and in-plane rotation. The stiffness matrix, in this case, is six by six.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/9639e75070635307384cee25e0af9c661db8949e)

Other elements such as plates and shells can also be incorporated into the direct stiffness method and similar equations must be developed.

Once the global stiffness matrix, displacement vector, and force vector have been constructed, the system can be expressed as a single matrix equation.

![](https://upload.wikimedia.org/wikipedia/commons/5/59/DSMImage4.png)

For each degree of freedom in the structure, either the displacement or the force is known.

![](https://upload.wikimedia.org/wikipedia/commons/b/b2/DSMImage5.png)

After inserting the known value for each degree of freedom, the master stiffness equation is complete and ready to be evaluated. There are several different methods available for evaluating a matrix equation including but not limited to Cholesky decomposition and the brute force evaluation of systems of equations. If a structure isn’t properly restrained, the application of a force will cause it to move rigidly and additional support conditions must be added.

The method described in this section is meant as an overview of the direct stiffness method. Additional sources should be consulted for more details on the process as well as the assumptions about material properties inherent in the process.