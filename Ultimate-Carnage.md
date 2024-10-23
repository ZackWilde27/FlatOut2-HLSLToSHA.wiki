I'm planning on making a separate repo for this, but for now it's a wiki page

Ultimate Carnage uses pre-compiled shaders, which means you'll need something like FXC to compile your HLSL to an FX file with the FO extension

<br>

# Compiling

Compiling is done with [fxc](https://learn.microsoft.com/en-us/windows/win32/direct3dtools/fxc). It can be found in some Windows SDKs or the Direct X SDK

Open a terminal in the same folder as fxc.exe and run this command:
```
./fxc path-to-script.hlsl /T fx_2_0 /Fo path-to-output.fo
```

The game uses Shader Model 3.0, which for some reason uses the fx_2_0 profile

The ```/Fe path``` flag can be added to output the errors<br>
The ```/Fc path``` flag can be added to output the assembly

The level of support will vary depending on the version of FXC you have. You might need the ```/LD``` or ```/Gec``` flag.

For the most compatibility use the version included in the [June 2010 Direct X SDK](https://www.microsoft.com/en-ca/download/details.aspx?id=6812)

<br>

# Writing

In FlatOut 2, There was only 1 technique ```T0``` for everything. Meanwhile in UC, every single shader can have their own set of techniques for all kinds of purposes.

The basic structure of a technique goes like this
```hlsl
struct VS_Inputs
{
    pos : POSITION;
    //...
};

struct PS_Inputs
{
    pos : POSITION; // Position needs to be here but it is not given to the pixel shader
    //...
};


PS_Inputs MyVertexShader(VS_Inputs i)
{
    PS_Inputs o;
    //...
    return o;
}

float4 MyPixelShader(PS_Inputs i) : COLOR
{
    //...
}


Technique Default
{
    Pass P0
    {
        VertexShader = compile ps_3_0 MyVertexShader();
        PixelShader = compile ps_3_0 MyPixelShader();
        // I imagine it's possible to change more settings in here but you don't need to in UC
    }
}
```

The ```Default``` technique is the main one that all shaders need, but some will have a ```Shadow``` or ```Tech_1``` technique as well, that can each have separate shaders.

<br>

It appears to be built on top of the system in FlatOut 2, which makes sense.

As a result, a few defines can be created to make it more like my FlatOut 2 compiler
```hlsl
float4x4 g_VS_matWVP : register(c0);
#define LocalToScreen(x) mul(g_VS_matWVP, x)

float4x4 g_VS_matWorld : register(c4);
#define LocalToWorld(x) mul(g_VS_matWorld, x)

#define RotateToWorld(x) mul((float3x3)g_VS_matWorld, x)
```

I've included the templates for default_static.fo and dynamic_nonlit.fo at the bottom of the page

<br>

# Disassembling

FXC has the ```/dumpbin``` flag, which means it will take an FO file, and with the help of the ```/Fc``` flag will give you the original shader's assembly.

I've started working on templates that I translated from the assembly of the original shaders, though I'm starting with the basic shaders because my car body recreation is still crashing the game for some reason.

<br>

# Templates

<br>

### default_static.hlsl
```hlsl
// Default Static Template

//////////////////////////////////////
// Default Technique

float4x4 g_VS_matWVP : register( c0 );
#define LocalToScreen(x) mul(g_VS_matWVP, x)

sampler2D Tex0 : register( s0 );

struct VSDefault_I
{
	float4 pos : SV_POSITION;
    float4 col : COLOR;
    float2 uv : TEXCOORD0;
};

struct PSDefault_I
{
    float4 pos : SV_POSITION;
	float4 col : COLOR;
	float2 uv : TEXCOORD0;
};

PSDefault_I VS_Default(VSDefault_I input)
{
	PSDefault_I output;
	output.pos = LocalToScreen(input.pos);
    output.col = input.col;
    output.uv = input.uv;
	return output;
}

float4 PS_Default(PSDefault_I i) : COLOR
{
	return tex2D(Tex0, i.uv) * i.col;
}

Technique Default
{
	Pass P0
	{
		VertexShader = compile vs_3_0 VS_Default();
		PixelShader = compile ps_3_0 PS_Default();
	}
}

//////////////////////////////////////
// Shadow Technique

struct Shadow_Input
{
	float4 pos : SV_POSITION;
	float2 uv : TEXCOORD0;
};

struct Shadow_Output
{
	float4 col : COLOR;
};

Shadow_Input VS_Shadow(float4 p : SV_POSITION, float2 u : TEXCOORD0)
{
	Shadow_Input o;
	o.pos = LocalToScreen(p);
	o.uv = o.pos.zwzw;
	return o;
}

Shadow_Output PS_Shadow(float2 uv : TEXCOORD0)
{
	Shadow_Output o;
	o.col.xyz = uv.x * (1/uv.y);
    o.col.w = 1;
	return o;
}

Technique Shadow
{
	Pass P0
	{
		VertexShader = compile vs_3_0 VS_Shadow();
		PixelShader = compile ps_3_0 PS_Shadow();
	}
}
```

<br>

### dynamic_nonlit.hlsl
```hlsl
// Dynamic_NonLit Template

//////////////////////////////////////
// Default Technique

float4x4 g_VS_matWVP : register( c0 );
float4x4 g_VS_matWorld : register( c4 );
float4 g_VS_eyePosWorld : register( c20 );
float4 g_VS_fogVariables : register( c48 );

#define LocalToScreen(x) mul(g_VS_matWVP, x)
#define LocalToWorld(x) mul(g_VS_matWorld, x)

sampler2D Tex0 : register( s0 );

struct VSDefault_I
{
	float4 pos : SV_POSITION;
    float2 uv : TEXCOORD0;
};

struct PSDefault_I
{
    float4 pos : SV_POSITION;
	float2 uv : TEXCOORD0;
	half uv1 : TEXCOORD1;
};

PSDefault_I VS_Default(VSDefault_I input)
{
	PSDefault_I output;
	float UVScale = 0.00048828125;
	output.uv = input.uv * UVScale;
	float3 scaledPos;
	scaledPos.xyz = input.pos * 0.0009765625;

	output.pos = LocalToScreen(float4(scaledPos, 1));

	float3 worldPos = LocalToWorld(float4(scaledPos, 1));

	worldPos = -worldPos + g_VS_eyePosWorld;

	worldPos.x = sqrt(dot(worldPos, worldPos));
	worldPos.x = -worldPos.x + g_VS_fogVariables.x;
	worldPos.x *= g_VS_fogVariables.y;
	output.uv1 = min(max(worldPos.x, 0), g_VS_fogVariables.z);

	return output;
}

float4 g_PS_nonLitIntensity : register( c40 );
float4 g_PS_fogColor : register( c44 );

struct PSDefault_O
{
	float4 col : COLOR;
};

// I can't be 100% sure this is accurate because FXC rearranges and optimizes it into very different code that I have to hope does the same thing
PSDefault_O PS_Default(PSDefault_I i)
{
	PSDefault_O o;

	float4 r0 = tex2D(Tex0, i.uv);
	half3 r1 = r0 * g_PS_nonLitIntensity;
	float3 r2 = g_PS_nonLitIntensity;
	r0.rgb = mad(r0, -r2, g_PS_fogColor);

	o.col.a = r0.a;
	o.col.rgb = mad(i.uv1, r0, r1);

	return o;
}

Technique Default
{
	Pass P0
	{
		VertexShader = compile vs_3_0 VS_Default();
		PixelShader = compile ps_3_0 PS_Default();
	}
}

//////////////////////////////////////
// Shadow Technique

struct Shadow_Input
{
	float4 pos : POSITION;
	float2 uv : TEXCOORD0;
};

struct Shadow_Output
{
	float4 col : COLOR;
};

Shadow_Input VS_Shadow(float4 p : SV_POSITION)
{
	Shadow_Input o;

	float scale = 0.0009765625;
	float3 scaledPos;
	scaledPos.xyz = p * scale;

	o.pos = LocalToScreen(float4(scaledPos, 1));
	o.uv = o.pos.zwzw;

	return o;
}

Shadow_Output PS_Shadow(float2 uv : TEXCOORD0)
{
	Shadow_Output o;
	o.col.xyz = uv.x * (1/uv.y);
    o.col.w = 1;
	return o;
}

Technique Shadow
{
	Pass P0
	{
		VertexShader = compile vs_3_0 VS_Shadow();
		PixelShader = compile ps_3_0 PS_Shadow();
	}
}

//////////////////////////////////////
// Shadow Alpha Technique

struct ShadowA_I
{
	float4 pos : Position;
	float4 uv : TEXCOORD;
};

struct ShadowA_O
{
	float4 col : COLOR;
};

ShadowA_I VS_ShadowAlpha(Shadow_Input i)
{
	ShadowA_I o;

	float3 r0 = i.pos * 0.0009765625;
	o.pos = LocalToScreen(float4(r0, 1));

	o.uv.zw = o.pos;
	o.uv.xy = i.uv * 0.00048828125;

	return o;
}

float4 g_PS_depthBufferScale : register(c52);

ShadowA_O PS_ShadowAlpha(ShadowA_I i)
{
	ShadowA_O o;

	float4 r0 = tex2D(Tex0, i.uv);
	r0 = r0.a + -g_PS_depthBufferScale.z;
	clip(r0);
	o.col.rgb = (1/i.uv.w) * i.uv.z;
	o.col.a = 1;

	return o;
}

Technique Shadow_Alpha
{
	Pass P0
	{
		VertexShader = compile vs_3_0 VS_ShadowAlpha();
		PixelShader = compile ps_3_0 PS_ShadowAlpha();
	}
}
```