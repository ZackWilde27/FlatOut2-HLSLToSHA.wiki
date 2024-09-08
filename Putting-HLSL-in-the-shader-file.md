Replace ```PixelShader = <pSdr>``` with ```PixelShader = compile ps_1_1 ShaderName()``` to use the game's compiler

```hlsl
// Thanks to shader playground, I've almost completely figured out the vertex shader side of things
float4x4 localToScreen : WORLDVIEWPROJ;
float4x4 localToWorld : WORLD;

struct VSInput
{
    float3 pos : POSITION;
    float3 nrm : NORMAL;
    float4 diff : COLOR;
    float2 uv : TEXCOORD0;
}

float4 MyVertexShader(VSInput input) : POSITION
{
    //float3x3 rotateToWorld = (float3x3)localToWorld;
    return mul(input.pos, localToScreen);
}


// Don't know about the pixel shader though

struct PSInput
{
    float4 col : COLOR0;
};

float4 MyPixelShader(PSInput input) : COLOR
{
    return input.col;
}

Technique T0
{
    Pass P0
    {
        //...

        VertexShader = compile vs_1_1 MyVertexShader();
        PixelShader = compile ps_1_1 MyPixelShader();
    }
}
```

Truth be told I don't know how any of the pixel shader stuff relates back to the game, so unfortunately you're on your own.