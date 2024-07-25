It's possible to write a vertex shader, but the compiler will treat it as a pixel shader, which is a lot more limited. I'll continue to add to this section as the support gets better

The vertex shader can be called VertexShader, vsMainD3D9, vsMain, or simply main
```hlsl
void vsMainD3D9()
{
   // All code in here will end up in the vertexshader of the SHA file
}
```

### Variables

You can have up to 12 variables, because there's 12 registers to hold values
```hlsl
float4 var1 = colour;
float4 var2 = specular;
float4 var3 = dirt;
//... There's so many that I think it would be difficult to run out
```

Not only that, you can have a whopping 96 constants (though maybe some of those are reserved, I'll get back to you on that)
```hlsl
float4 const1 = float4(1.0f, 0.0f, 0.0f, 0.0f);
float4 const2 = float4(0.0f, 1.0f, 0.0f, 0.0f);
float4 const2 = float4(0.0f, 0.0f, 1.0f, 0.0f);
```


While I'm still working on support I'd recommend copying the vertex shader from the original shader that you are overriding and wrapping it in an asm{}, that way the script can automatically generate the whole file, including the vertex shader.
