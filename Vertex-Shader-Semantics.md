The syntax for each parameter is ```type``` ```name``` : ```semantic```

The type is optional, and the semantics are case-insensitive

<br>

The semantics are:

- POSITION

    Can be called POSITION, VPOS, or SV_Position<br>
    The type is float3 by default<br>
    The parameter holds the position of the vertex in local space

<br>

- NORMAL

    Must be called NORMAL<br>
    The type is float3 by default<br>
    The parameter holds the direction facing away from the surface of the mesh at the given point, in local space

<br>

- COLOR

    Can be called COLOR or SV_Target<br>
    The type is float4 by default<br>
    The parameter holds the diffuse colour given to each vertex, this one will depend on the shader

<br>

- TEXCOORD

    This one can have an index at the end like TEXCOORD0 or TEXCOORD1<br>
    The type is float2 by default<br>
    The parameter holds the UV coordinates of the given vertex.
