The LoadFromStaticMesh node allows you to load an imported [StaticMesh](https://docs.unrealengine.com/latest/INT/Engine/Content/Types/StaticMeshes/) into a MeshDeformationComponent to deform it.

In order to do this **you must have enabled 'Allow CPU Access'** in the 'General' section of the Details pane for the mesh editor,

![Allow CPU Access](./Load-From-Static-Mesh/allow_cpu_access.png)

This is one of the most used nodes in the MDT as it provides the most common method of obtaining starter geometry for deformations.

## Demos
This is first demonstrated in *PassthroughDemo/PassthroughMap*, but is also used in most other demos.
