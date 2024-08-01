Replace ```PixelShader = <pSdr>``` with ```PixelShader = compile ps_1_1 ShaderName()``` to use the game's compiler

```hlsl
struct PixelInputType
{
    float4 col : COLOR0;
};

float4 MyPixelShader(PixelInputType input) : COLOR
{
    return input.col;
}

Technique T0
{
    Pass P0
    {
        //...

        VertexShader = <vSdr>; // Can also be replaced with 'compile vs_1_1 MyVertexShader'
        PixelShader = compile ps_1_1 MyPixelShader();
    }
}
```

Truth be told I don't know how any of it relates back to the game, so unfortunately you're on your own.