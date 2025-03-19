Replace ```PixelShader = <pSdr>``` with ```PixelShader = compile ps_3_0 ShaderName()``` to use the game's compiler

The game supports shader models 1_1 to 3_0, or at least it compiles

There's something causing the game to crash when the shader is run, I've reverted it back to the basic shader while I try and figure it out.

```hlsl
Texture Tex0;
Texture Tex1;
Texture Tex2;
Texture Tex3;

const string inputStreamFormat = "PosNormColorTex1";

// There is one flaw, getting the compiler to respect reserved constants is quite difficult.
// You not only have to create them here, but if they aren't also used in the code, it'll forget about them.
// Not only that, Microsoft's compiler will remove code that isn't 'really' needed, so you have to use it in the code in a meaningful way.
float4x4 localToScreen : register(c0);
float4x4 localToWorld : register(c4);

#define LocalToScreen(x) mul(x, localToScreen)
#define LocalToWorld(x) mul(x, localToWorld)
#define RotateToWorld(x) mul(x, (float3x3)localToWorld)

float4 CAMERA : register(c8);
float4 PLANEX : register(c17);
float4 PLANEY : register(c18);
float4 PLANEZ : register(c19);

struct VSInput
{
    float3 pos : POSITION;
    float3 nrm : NORMAL;
    float4 diff : COLOR;
    float2 uv : TEXCOORD0;
}

struct PSInput
{
    float4 pos : POSITION;
    float2 uv : TEXCOORD0;
    float3 normalUV : TEXCOORD1;
    float3 reflectionUV : TEXCOORD2;
    float4 AMBIENT : COLOR0;
    float4 EXTRA : COLOR1;
};

#define FRESNEL AMBIENT.a
#define BLEND EXTRA.a

PSInput MyVertexShader(VSInput i)
{
    PS_INPUT o;

    o.pos = LocalToScreen(float4(i.pos, 1));
    o.uv = i.uv;

    // I used to have the full readme summary written out,
    // it compiles, and the game starts, but the moment a car shows up on screen it crashes, which is strange.

    return o;
}

float4 SHADOW : register(c2);

sampler2D colour : register(s0);
samplerCUBE specular : register(s1);
sampler2D dirt : register(s2);
samplerCUBE lighting : register(s3);

float4 MyPixelShader(PSInput i) : COLOR
{
    return tex2D(colour, i.uv) * float4(0.0f, 0.0f, 1.0f, 1.0f);
}

// The technique and pass name is the same across everything
Technique T0
{
    Pass P0
    {
        // In FlatOut 2 the pass can require either a bit of setup or a lot depending on the shader
        Texture[0] = <Tex0>;
	Texture[1] = <Tex1>;
	Texture[2] = <Tex2>;
	Texture[3] = <Tex3>;

        VertexShader = compile vs_3_0 MyVertexShader();
        PixelShader = compile ps_3_0 MyPixelShader();
    }
}
```