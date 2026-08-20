# Iluminação em Quake (1996)

Documento técnico sobre o modelo de iluminação do Quake, escrito a partir do
código-fonte contido neste repositório (release GPL de 21/12/1999). Todas as
referências apontam para arquivos reais: `WinQuake/` (Quake original, com
renderizador por software e GLQuake) e `QW/client/` (QuakeWorld).

Três tópicos:

1. **Light levels** — o que é um "nível de luz" no Quake, onde ele mora, com que
   precisão e como vira pixel na tela.
2. **Sector-based lighting** — o modelo do Doom/Build, por que o Quake o
   abandonou, e o que existe no BSP do Quake no lugar dele.
3. **Ausência de iluminação verdadeiramente dinâmica** — o que o Quake consegue
   animar em tempo real, o que ele *não* consegue, e o porquê arquitetural.

---

## 1. Light levels

### 1.1 A luz é um dado pré-calculado, não um cálculo de runtime

No Quake não existe "cálculo de iluminação" enquanto o jogo roda. O que existe é
uma **tabela de amostras de luz** gravada dentro do arquivo `.bsp` pelo
compilador de mapas (`light.exe`), e o motor apenas *lê* e *escala* essa tabela.

O lump de iluminação é o lump 8 do BSP:

```c
// WinQuake/bspfile.h:72
#define	LUMP_LIGHTING	8
```

e é carregado inteiro, cru, para a memória:

```c
// WinQuake/model.c:504-513
void Mod_LoadLighting (lump_t *l)
{
	if (!l->filelen)
	{
		loadmodel->lightdata = NULL;
		return;
	}
	loadmodel->lightdata = Hunk_AllocName ( l->filelen, loadname);
	memcpy (loadmodel->lightdata, mod_base + l->fileofs, l->filelen);
}
```

Repare que não há parsing nenhum: é um `memcpy`. O lump é um array plano de
**bytes**. Um byte = uma amostra de luz = um "light level".

### 1.2 Um light level é 1 byte, monocromático

Cada amostra é um `byte` de 0 a 255, representando **intensidade apenas** — não
há cor. Isso é uma decisão de formato, não de renderizador: o Quake II é que
introduziu lightmaps RGB (3 bytes por amostra). No Quake 1, a cor final de um
pixel vem inteiramente da textura; a lightmap só decide *quão claro* aquele
texel aparece.

Consequência prática: uma lâmpada vermelha e uma lâmpada azul produzem
exatamente a mesma lightmap. O "clima" colorido dos mapas do Quake vem da
paleta das texturas e do `colormap`, nunca das luzes.

### 1.3 Resolução: uma amostra a cada 16 unidades ("luxel 16×16")

A lightmap não tem a resolução da textura. Ela é amostrada a cada **16 unidades
de mundo**, o que gera o característico `>>4` (divisão por 16) espalhado por
todo o renderizador.

A extensão de cada face é calculada e arredondada para múltiplos de 16 no
carregamento:

```c
// WinQuake/model.c:753-756  (CalcSurfaceExtents)
s->texturemins[i] = bmins[i] * 16;
s->extents[i] = (bmaxs[i] - bmins[i]) * 16;
if ( !(tex->flags & TEX_SPECIAL) && s->extents[i] > 256)
	Sys_Error ("Bad surface extents");
```

Daí saem duas verdades importantes:

- O número de amostras de uma face é `((extents[0]>>4)+1) * ((extents[1]>>4)+1)`.
  Essa expressão aparece literalmente em todo lugar
  (`WinQuake/gl_rsurf.c:150-152`, `WinQuake/r_light.c:211-218`).
- Como `extents` é limitado a 256, o **máximo é 17×17 amostras por face**. Por
  isso o buffer de trabalho é `18*18`:

```c
// WinQuake/gl_rsurf.c:35
unsigned		blocklights[18*18];
```

É essa limitação que obriga o `qbsp` a picotar superfícies grandes em faces
menores: uma parede enorme vira várias faces, cada uma com sua lightmap de no
máximo 17×17. Fora isso, `Sys_Error ("Bad surface extents")`.

Faces sem lightmap são marcadas explicitamente e simplesmente não participam
do sistema: céu e água recebem `SURF_DRAWTILED`, e a água ganha `extents`
artificiais gigantes justamente para não ser tratada como iluminável:

```c
// WinQuake/model.c:811-825
if (!Q_strncmp(out->texinfo->texture->name,"sky",3))	// sky
{
	out->flags |= (SURF_DRAWSKY | SURF_DRAWTILED);
	continue;
}
if (!Q_strncmp(out->texinfo->texture->name,"*",1))		// turbulent
{
	out->flags |= (SURF_DRAWTURB | SURF_DRAWTILED);
	for (i=0 ; i<2 ; i++)
	{
		out->extents[i] = 16384;
		out->texturemins[i] = -8192;
	}
	continue;
}
```

Por isso céu e água em Quake são sempre "fullbright": não existe amostra de luz
para eles.

### 1.4 Até 4 níveis de luz sobrepostos por face (`styles[4]`)

Cada face não guarda *uma* lightmap, e sim até **quatro**, empilhadas. É o campo
`styles`, presente já no formato em disco:

```c
// WinQuake/bspfile.h:187-200
#define	MAXLIGHTMAPS	4
typedef struct
{
	short		planenum;
	short		side;
	int			firstedge;
	short		numedges;
	short		texinfo;
// lighting info
	byte		styles[MAXLIGHTMAPS];
	int			lightofs;		// start of [numstyles*surfsize] samples
} dface_t;
```

Interpretação: `lightofs` aponta para o início de `numstyles * surfsize` bytes
consecutivos. Se a face é iluminada por uma luz estática (style 0) e por uma
tocha piscante (style 5), o compilador grava **duas** lightmaps completas
seguidas — uma com a contribuição só da luz estática, outra com a contribuição
só da tocha. `styles[0]=0`, `styles[1]=5`, `styles[2]=styles[3]=255` (255 =
"não usado", o sentinela testado em todos os laços).

O carregamento apenas copia isso para a estrutura de runtime:

```c
// WinQuake/model.c:800-807
for (i=0 ; i<MAXLIGHTMAPS ; i++)
	out->styles[i] = in->styles[i];
i = LittleLong(in->lightofs);
if (i == -1)
	out->samples = NULL;      // face sem dados de luz
else
	out->samples = loadmodel->lightdata + i;
```

`lightofs == -1` significa "sem amostras" — a face fica preta ou fullbright,
dependendo do caminho de código.

Esse limite de 4 é rígido e é uma fonte clássica de bug em mapas: se cinco
luzes com styles diferentes atingem a mesma face, a quinta é descartada pelo
compilador.

### 1.5 Como o light level vira pixel: 8.8 fixo, e o fator de escala por style

Em tempo de execução o motor combina as N lightmaps da face num único buffer
`blocklights`, em ponto fixo **8.8** (256 = 1.0):

```c
// WinQuake/gl_rsurf.c:164-179  (R_BuildLightMap)
// clear to no light
	for (i=0 ; i<size ; i++)
		blocklights[i] = 0;

// add all the lightmaps
	if (lightmap)
		for (maps = 0 ; maps < MAXLIGHTMAPS && surf->styles[maps] != 255 ;
			 maps++)
		{
			scale = d_lightstylevalue[surf->styles[maps]];
			surf->cached_light[maps] = scale;	// 8.8 fraction
			for (i=0 ; i<size ; i++)
				blocklights[i] += lightmap[i] * scale;
			lightmap += size;	// skip to next lightmap
		}
```

`d_lightstylevalue[]` é o **único** parâmetro dinâmico dessa conta (ver §3.1).
Com o style parado, ele vale 256, e a soma é literalmente a lightmap gravada em
disco, multiplicada por 1.0.

Depois vem a conversão para o formato final, e aqui os dois renderizadores
divergem — e essa divergência é a origem de "GLQuake é mais claro que o Quake
software":

**GLQuake** desloca 7 bits (ou seja, multiplica por 2 em relação ao 8.8) e
satura, além de **inverter** o valor, porque a lightmap é aplicada como
alpha/blend sobre a textura:

```c
// WinQuake/gl_rsurf.c:193-200
t = *bl++;
t >>= 7;
if (t > 255)
	t = 255;
dest[3] = 255-t;
```

Ou seja: qualquer amostra ≥ 128 com style normal já satura em branco. O ganho
de 2× era necessário porque o pipeline GL faz `textura * lightmap`, e sem ele
o mundo ficaria escuro demais; o efeito colateral é o "overbright clamp" que
achata os realces.

**Renderizador por software** faz o oposto: ele não escala cor, ele produz um
**índice de nível de luz** para uma lookup table de paleta:

```c
// WinQuake/r_surf.c:172-201  (R_BuildLightMap)
// clear to ambient
	for (i=0 ; i<size ; i++)
		blocklights[i] = r_refdef.ambientlight<<8;
	...
// bound, invert, and shift
	for (i=0 ; i<size ; i++)
	{
		t = (255*256 - (int)blocklights[i]) >> (8 - VID_CBITS);
		if (t < (1 << 6))
			t = (1 << 6);
		blocklights[i] = t;
	}
```

Com

```c
// WinQuake/vid.h:22-23
#define VID_CBITS	6
#define VID_GRADES	(1 << VID_CBITS)   // 64
```

**o renderizador por software tem exatamente 64 níveis de luz discretos.** O
`colormap.lmp` é uma tabela de 256 cores × 64 níveis; iluminar um texel é
`colormap[nivel*256 + indice_da_cor]`, uma indexação de memória, sem
multiplicação. Era isso que tornava viável iluminar por texel em um Pentium: o
custo de "aplicar luz" foi transformado em um acesso a tabela.

Note também o `r_refdef.ambientlight` somado como piso: é o mínimo global
(usado, por exemplo, no modo fullbright/powerup) — e ele não existe no caminho
GL.

Por fim, a luz não é aplicada por texel isoladamente: o rasterizador por
software interpola linearmente as amostras dentro de blocos de 16 texels
(`R_DrawSurfaceBlock8_mip*` em `WinQuake/r_surf.c`, com `lightleft`,
`lightright`, `lightstep`, `lightdelta`). É daí que vem o degradê suave apesar
da resolução baixíssima da lightmap. No GL, o mesmo suavizado sai de graça do
filtro bilinear da textura de lightmap.

### 1.6 O light level de uma *entidade* (modelos MDL)

Modelos animados não têm lightmap. Eles recebem **um único valor escalar** de
luz, obtido traçando um raio 2048 unidades para baixo e lendo a lightmap da
primeira superfície atingida:

```c
// WinQuake/r_light.c:238-259
int R_LightPoint (vec3_t p)
{
	...
	end[0] = p[0];
	end[1] = p[1];
	end[2] = p[2] - 2048;
	r = RecursiveLightPoint (cl.worldmodel->nodes, p, end);
	if (r == -1)
		r = 0;
	if (r < r_refdef.ambientlight)
		r = r_refdef.ambientlight;
	return r;
}
```

`RecursiveLightPoint` (`WinQuake/r_light.c:141-236`) desce a BSP, acha a face, e
faz exatamente a mesma soma ponderada por `d_lightstylevalue` da §1.5 — inclusive
respeitando os 4 styles. É por isso que um monstro embaixo de uma luz piscante
pisca junto.

Consequências desse "uma amostra por modelo":

- O modelo inteiro tem **um** nível de luz; um ogro não pode ter a cabeça na luz
  e os pés na sombra.
- A luz é lida do **chão**, não da posição do modelo: um item flutuando sobre
  lava clara fica claro.
- A "direção" da luz é falsa. Não existe vetor de luz real; o sombreamento é uma
  tabela pré-computada de produtos escalares, com a direção derivada do
  **yaw da própria entidade**:

```c
// WinQuake/gl_rmain.c:515-521
shadedots = r_avertexnormal_dots[((int)(e->angles[1] * (SHADEDOT_QUANT / 360.0))) & (SHADEDOT_QUANT - 1)];
shadelight = shadelight / 200.0;
an = e->angles[1]/180*M_PI;
shadevector[0] = cos(-an);
shadevector[1] = sin(-an);
shadevector[2] = 1;
```

E há um punhado de casos especiais que denunciam o quanto o sistema era
aproximado — inclusive um `HACK HACK HACK` literal no código:

```c
// WinQuake/gl_rmain.c:499-514
	// clamp lighting so it doesn't overbright as much
	if (ambientlight > 128)
		ambientlight = 128;
	if (ambientlight + shadelight > 192)
		shadelight = 192 - ambientlight;
	// ZOID: never allow players to go totally black
	i = currententity - cl_entities;
	if (i >= 1 && i<=cl.maxclients)
		if (ambientlight < 8)
			ambientlight = shadelight = 8;
	// HACK HACK HACK -- no fullbright colors, so make torches full light
	if (!strcmp (clmodel->name, "progs/flame2.mdl")
		|| !strcmp (clmodel->name, "progs/flame.mdl") )
		ambientlight = shadelight = 256;
```

---

## 2. Sector-based lighting

### 2.1 O que é o modelo por setores (e por que ele é a referência)

No Doom (1993) e nos motores Build (Duke Nukem 3D), o mundo é dividido em
**setores**: regiões 2D fechadas com altura de piso e teto. O brilho é uma
**propriedade do setor**, um único número (0–255 no Doom) aplicado
uniformemente a todo o piso, teto e paredes daquele setor. Sobre isso vinham
dois truques baratos: *light diminishing* (a imagem escurece com a distância,
via tabela de colormap por distância) e *fake contrast* (paredes N-S recebem
+16, paredes L-O recebem −16, dando volume sem cálculo nenhum).

Esse modelo tem uma propriedade que interessa muito aqui: **mudar a
iluminação custa escrever um inteiro.** Piscar uma sala inteira no Doom é
`sector->lightlevel = x`. Nada é recalculado, nada é reenviado, nada é
invalidado. É por isso que o Doom tem luzes estroboscópicas, corredores que
pulsam e escuridão que se acende progressivamente, tudo em hardware de 1993.

O preço é igualmente óbvio: **não existe sombra**. Uma coluna no meio de uma
sala iluminada não projeta nada; o piso inteiro tem o mesmo brilho. A geometria
não influencia a luz, só a topologia dos setores. Para simular sombra, o mapper
tinha que *criar setores extras* com brilho menor, desenhando a sombra à mão.

### 2.2 O Quake não tem setores — e isso é verificável no formato

Esta é a parte que costuma gerar confusão, então vale ser categórico: **não
existe nenhum campo de nível de luz por região no BSP do Quake.** Nem no nó, nem
no leaf, nem no plano, nem no modelo. A luz existe apenas por *texel de face*
(§1).

O leaf — a estrutura mais próxima de um "setor" no Quake — é este:

```c
// WinQuake/bspfile.h:213-225
typedef struct
{
	int			contents;
	int			visofs;				// -1 = no visibility info
	short		mins[3];			// for frustum culling
	short		maxs[3];
	unsigned short		firstmarksurface;
	unsigned short		nummarksurfaces;
	byte		ambient_level[NUM_AMBIENTS];
} dleaf_t;
```

O único campo que *parece* iluminação é `ambient_level[NUM_AMBIENTS]`. Ele **não
é luz**: é o volume dos sons ambientes automáticos daquele leaf:

```c
// WinQuake/bspfile.h:203-209
#define	AMBIENT_WATER	0
#define	AMBIENT_SKY		1
#define	AMBIENT_SLIME	2
#define	AMBIENT_LAVA	3
#define	NUM_AMBIENTS			4		// automatic ambient sounds
```

Ironicamente, portanto, o Quake tem "som por setor" mas não "luz por setor" — o
áudio ambiente ficou com o modelo do Doom, a iluminação não.

### 2.3 O que o Quake usa no lugar: face + lightmap por texel

A unidade de iluminação do Quake é a **face** (`dface_t` / `msurface_t`), não a
região. Cada face carrega seu próprio pedaço da lightmap (§1.4). O resultado é
o inverso exato do trade-off do Doom:

| | Doom / Build (setores) | Quake (lightmaps por face) |
|---|---|---|
| Unidade da luz | região (setor) | texel (a cada 16 unidades) |
| Sombras | inexistentes (desenhadas à mão com setores) | reais, calculadas por ray-cast no compilador |
| Gradientes | não existem dentro do setor | contínuos ao longo da face |
| Custo em runtime | zero | zero (pré-calculado) — mas ver §3 |
| Custo para mudar a luz | escrever 1 inteiro | reconstruir e reenviar texels |
| Custo em disco/RAM | nenhum | o lump 8, frequentemente o maior do BSP |
| Cor | nenhuma (índice na paleta) | nenhuma (1 byte de intensidade) |

O ganho visual foi enorme e é *a* assinatura estética do Quake: sombras suaves
projetadas por arcos e grades, penumbra em cantos, o cone de luz de uma tocha no
chão. Nada disso é possível no modelo por setores.

O preço, e é aqui que os três tópicos se conectam, é que **a luz do Quake está
soldada à geometria no momento da compilação**. No Doom o brilho é um dado
mutável de um objeto lógico; no Quake ele é um bitmap gravado no arquivo,
alinhado a superfícies específicas, cujo conteúdo codifica a posição das
paredes que estavam ali quando o mapa foi compilado.

### 2.4 O análogo mais próximo de um "setor" no Quake: o *light style*

Se existe algo no Quake que funciona como o agrupamento lógico dos setores do
Doom, é o **style**. As entidades `light` do mapa podem receber uma chave
`style`, e o compilador então grava a contribuição daquelas luzes numa lightmap
separada, marcada com aquele número de style (§1.4). Em runtime, o QuakeC
manipula o style por número:

```c
// qw-qc/misc.qc:47-58  (light_fluoro / luz acionável)
void() light_use =
{
	if (self.spawnflags & START_OFF)
	{
		lightstyle(self.style, "m");
		self.spawnflags = self.spawnflags - START_OFF;
	}
	else
	{
		lightstyle(self.style, "a");
		self.spawnflags = self.spawnflags + START_OFF;
	}
};
```

A analogia é boa mas incompleta:

- **Semelhança**: um `style` é um "tag" que agrupa luzes e permite acioná-las
  juntas, como um tag de setor no Doom. São 64 styles disponíveis
  (`MAX_LIGHTSTYLES`, `WinQuake/quakedef.h:108`).
- **Diferença fundamental**: o style não agrupa *regiões*, agrupa *fontes de
  luz*. E ele só pode **escalar** um padrão pré-calculado — o formato daquela
  luz (onde ela cai, onde há sombra) é imutável. Um setor do Doom pode virar
  qualquer brilho porque não há forma nenhuma para preservar; um style do Quake
  só pode aumentar e diminuir uma forma já congelada.

Isso leva direto ao terceiro tópico.

---

## 3. Ausência de iluminação verdadeiramente dinâmica

"Verdadeiramente dinâmica" aqui significa: uma fonte de luz que pode nascer,
mover-se e morrer em runtime, que interage com a geometria (é ocluída por
paredes, projeta sombras) e que afeta o mundo e as entidades de forma
consistente. **O Quake não tem isso.** O que ele tem são dois mecanismos que
imitam partes desse comportamento, cada um com um conjunto explícito de
limitações.

### 3.1 Mecanismo 1 — Light styles: animação de amplitude, não de luz

Um style é uma string de letras `a`–`z`, avaliada a **10 Hz**:

```c
// WinQuake/r_light.c:33-53  (idêntico em gl_rlight.c e no QuakeWorld)
void R_AnimateLight (void)
{
	int			i,j,k;
//
// light animations
// 'm' is normal light, 'a' is no light, 'z' is double bright
	i = (int)(cl.time*10);
	for (j=0 ; j<MAX_LIGHTSTYLES ; j++)
	{
		if (!cl_lightstyle[j].length)
		{
			d_lightstylevalue[j] = 256;
			continue;
		}
		k = i % cl_lightstyle[j].length;
		k = cl_lightstyle[j].map[k] - 'a';
		k = k*22;
		d_lightstylevalue[j] = k;
	}
}
```

Toda a "iluminação dinâmica por style" do Quake cabe nessas 20 linhas. A
aritmética é literalmente `(letra - 'a') * 22`:

| letra | valor 8.8 | multiplicador |
|---|---|---|
| `a` | 0 | 0.00 (apagado) |
| `m` | 264 | ≈1.03 (normal) |
| `z` | 550 | ≈2.15 (dobro) |

São **26 amplitudes possíveis, a 10 quadros por segundo**. Os padrões padrão são
definidos em QuakeC no início do mapa:

```c
// qw-qc/world.qc:333-371
	lightstyle(0, "m");
// 1 FLICKER (first variety)
	lightstyle(1, "mmnmmommommnonmmonqnmmo");
// 2 SLOW STRONG PULSE
	lightstyle(2, "abcdefghijklmnopqrstuvwxyzyxwvutsrqponmlkjihgfedcba");
// 3 CANDLE (first variety)
	lightstyle(3, "mmmmmaaaaammmmmaaaaaabcdefgabcdefg");
// 4 FAST STROBE
	lightstyle(4, "mamamamamama");
	...
// 63 testing
	lightstyle(63, "a");
```

O caminho completo é servidor → rede → cliente, o que garante que todos os
jogadores vejam a mesma piscada:

```c
// WinQuake/pr_cmds.c:1221-1246  (builtin #35)
void PF_lightstyle (void)
{
	style = G_FLOAT(OFS_PARM0);
	val = G_STRING(OFS_PARM1);
// change the string in sv
	sv.lightstyles[style] = val;
// send message to all clients on this server
	if (sv.state != ss_active)
		return;
	for (j=0, client = svs.clients ; j<svs.maxclients ; j++, client++)
		if (client->active || client->spawned)
		{
			MSG_WriteChar (&client->message, svc_lightstyle);
			MSG_WriteChar (&client->message,style);
			MSG_WriteString (&client->message, val);
		}
}
```

O cliente recebe em `WinQuake/cl_parse.c:822-828` e guarda em `cl_lightstyle[]`;
os styles ativos também são serializados no savegame
(`WinQuake/host_cmd.c:538-539, 644-645`).

**O que isso não é.** O style não cria luz: ele multiplica uma lightmap que já
existe. Se o compilador não gravou contribuição daquela luz naquela face, nenhum
valor de style vai fazer aquela face acender. Uma tocha piscando ilumina
exatamente o mesmo conjunto de texels, com exatamente o mesmo formato de sombra,
o tempo todo — só a amplitude muda. E ela não pode se mover: a fonte não existe
mais em runtime, só o rastro que ela deixou nos texels.

Limites duros: 64 styles (`MAX_LIGHTSTYLES`), string de 64 caracteres
(`MAX_STYLESTRING`, `WinQuake/quakedef.h:114`), 4 styles por face
(`MAXLIGHTMAPS`).

### 3.2 Mecanismo 2 — Dynamic lights (*dlights*): luz móvel, sem oclusão

Este é o mais próximo de luz dinâmica de verdade. É uma luz pontual efêmera,
criada pelo **cliente**:

```c
// WinQuake/client.h:71-83
#define	MAX_DLIGHTS		32
typedef struct
{
	int		key;				// so entities can reuse same entry
	vec3_t	origin;
	float	radius;
	float	die;				// stop lighting after this time
	float	decay;				// drop this each second
	float	minlight;			// don't add when contributing less
} dlight_t;
```

São **32 no máximo**, e a alocação é um "menor prazo de morte vence"
(`CL_AllocDlight`, `WinQuake/cl_main.c:317`): quando estouram, a mais velha é
reciclada. Elas nascem de flags de efeito de entidade e de temp entities:

```c
// WinQuake/cl_main.c:541-568
		if (ent->effects & EF_MUZZLEFLASH)
		{
			dl = CL_AllocDlight (i);
			...
			dl->radius = 200 + (rand()&31);
			dl->minlight = 32;
			dl->die = cl.time + 0.1;
		}
		if (ent->effects & EF_BRIGHTLIGHT)   // quad, rocket
		{
			dl = CL_AllocDlight (i);
			dl->radius = 400 + (rand()&31);
			dl->die = cl.time + 0.001;
		}
```

mais explosões e raios em `WinQuake/cl_tent.c:199, 255, 282` (`radius = 350`,
`die = cl.time + 0.5`, com `decay`).

**Como elas atingem o mundo.** Duas etapas por quadro. Primeiro marca-se quais
faces cada luz toca, descendo a BSP:

```c
// WinQuake/r_light.c:69-107
void R_MarkLights (dlight_t *light, int bit, mnode_t *node)
{
	...
	dist = DotProduct (light->origin, splitplane->normal) - splitplane->dist;
	if (dist > light->radius)
	{
		R_MarkLights (light, bit, node->children[0]);
		return;
	}
	if (dist < -light->radius)
	{
		R_MarkLights (light, bit, node->children[1]);
		return;
	}
// mark the polygons
	surf = cl.worldmodel->surfaces + node->firstsurface;
	for (i=0 ; i<node->numsurfaces ; i++, surf++)
	{
		if (surf->dlightframe != r_dlightframecount)
		{
			surf->dlightbits = 0;
			surf->dlightframe = r_dlightframecount;
		}
		surf->dlightbits |= bit;
	}
	R_MarkLights (light, bit, node->children[0]);
	R_MarkLights (light, bit, node->children[1]);
}
```

O índice da luz vira um **bit** em `surf->dlightbits` — daí o limite de 32
caber num `int`. Note o que esse código faz e o que ele não faz: ele só compara
a **distância ao plano** do nó. Não há teste de visibilidade, não há PVS, não há
ray-cast. Quando a luz está dentro do raio do plano, ele marca as faces e desce
pelos **dois** lados.

Depois, a contribuição é somada por texel:

```c
// WinQuake/gl_rsurf.c:96-127  (R_AddDynamicLights)
		rad = cl_dlights[lnum].radius;
		dist = DotProduct (cl_dlights[lnum].origin, surf->plane->normal) -
				surf->plane->dist;
		rad -= fabs(dist);
		minlight = cl_dlights[lnum].minlight;
		if (rad < minlight)
			continue;
		...
		for (t = 0 ; t<tmax ; t++)
		{
			td = local[1] - t*16;
			if (td < 0) td = -td;
			for (s=0 ; s<smax ; s++)
			{
				sd = local[0] - s*16;
				if (sd < 0) sd = -sd;
				if (sd > td)
					dist = sd + (td>>1);
				else
					dist = td + (sd>>1);
				if (dist < minlight)
					blocklights[t*smax + s] += (rad - dist)*256;
			}
		}
```

Três observações que resumem por que isso *não* é iluminação dinâmica de
verdade:

1. **Não há raiz quadrada.** `dist = max(sd,td) + min(sd,td)/2` é uma
   aproximação octogonal da distância euclidiana. Barata e visivelmente
   não-circular em superfícies grandes.
2. **A queda é linear** (`rad - dist`), não quadrática. Não é física, é uma
   rampa.
3. **Não há oclusão.** O único teste geométrico é a distância ao plano da face.
   Uma rocket voando de um lado de uma parede fina ilumina o outro lado — o
   famoso "light bleeding" do Quake. Sombras dinâmicas são impossíveis por
   construção: nenhuma parte desse código sabe o que está entre a luz e o texel.
4. **São monocromáticas.** Mesmo no QuakeWorld, onde `dlight_t` ganhou um campo
   `color[4]` (`QW/client/client.h:117-126`, preenchido em
   `QW/client/cl_ents.c:97-110`), esse campo **não** é lido por
   `R_AddDynamicLights` — ele só colore o *flashblend* (§3.3). A lightmap
   continua 1 byte de intensidade.

### 3.3 O custo real: por que `gl_flashblend` vinha ligado por padrão

Aqui está o coração da questão. Como a luz do Quake é um bitmap, **qualquer**
mudança de iluminação — um pisca de style, uma dlight passando — obriga a
reconstruir texels. Não existe caminho barato.

**No GLQuake**, cada face afetada é reconstruída e a região suja da textura de
lightmap é reenviada para a GPU:

```c
// WinQuake/gl_rsurf.c:789-822  (R_RenderBrushPoly)
	// check for lightmap modification
	for (maps = 0 ; maps < MAXLIGHTMAPS && fa->styles[maps] != 255 ; maps++)
		if (d_lightstylevalue[fa->styles[maps]] != fa->cached_light[maps])
			goto dynamic;

	if (fa->dlightframe == r_framecount	// dynamic this frame
		|| fa->cached_dlight)			// dynamic previously
	{
dynamic:
		if (r_dynamic.value)
		{
			lightmap_modified[fa->lightmaptexturenum] = true;
			theRect = &lightmap_rectchange[fa->lightmaptexturenum];
			... // acumula o retângulo sujo
			R_BuildLightMap (fa, base, BLOCK_WIDTH*lightmap_bytes);
		}
	}
```

seguido de `glTexSubImage2D` do retângulo acumulado
(`WinQuake/gl_rsurf.c:438-450`). Em 1996, upload de textura por quadro era caro
o suficiente para justificar desligar o efeito inteiro. Repare no
`fa->cached_dlight`: a face precisa ser reconstruída **mais uma vez** depois que
a luz passa, para remover o brilho — o sistema paga na entrada e na saída.

Por isso o GLQuake vem, de fábrica, **sem iluminação dinâmica no mundo**:

```c
// WinQuake/gl_rmain.c:95
cvar_t	gl_flashblend = {"gl_flashblend","1"};
```

Com `gl_flashblend 1`, `R_PushDlights` retorna imediatamente
(`WinQuake/gl_rlight.c:207-210`) e nenhuma lightmap é tocada. No lugar disso,
desenha-se um disco translúcido aditivo no ar:

```c
// WinQuake/gl_rlight.c:75-104  (R_RenderDlight)
	rad = light->radius * 0.35;
	VectorSubtract (light->origin, r_origin, v);
	if (Length (v) < rad)
	{	// view is inside the dlight
		AddLightBlend (1, 0.5, 0, light->radius * 0.0003);
		return;
	}
	glBegin (GL_TRIANGLE_FAN);
	glColor3f (0.2,0.1,0.0);
	...
```

É um *bilboard*, não iluminação: ele não escurece com a distância à parede, não
respeita geometria (atravessa paredes visualmente) e não altera o brilho de
nenhuma superfície. O fato de a configuração padrão do renderizador acelerado
ser "finja a luz dinâmica com um adesivo" é o resumo mais honesto do estado da
arte em 1996.

E há ainda o interruptor geral:

```c
// WinQuake/gl_rmain.c:85
cvar_t	r_dynamic = {"r_dynamic","1"};
```

**No renderizador por software** o custo é diferente e ainda mais interessante.
O software Quake não redesenha superfícies a cada quadro: ele mantém um *surface
cache* de superfícies já iluminadas e mipmapeadas. Uma mudança de luz
**invalida** essa entrada:

```c
// WinQuake/d_surf.c:262-283  (D_CacheSurface)
	r_drawsurf.lightadj[0] = d_lightstylevalue[surface->styles[0]];
	r_drawsurf.lightadj[1] = d_lightstylevalue[surface->styles[1]];
	r_drawsurf.lightadj[2] = d_lightstylevalue[surface->styles[2]];
	r_drawsurf.lightadj[3] = d_lightstylevalue[surface->styles[3]];
//
// see if the cache holds apropriate data
//
	cache = surface->cachespots[miplevel];
	if (cache && !cache->dlight && surface->dlightframe != r_framecount
			&& cache->texture == r_drawsurf.texture
			&& cache->lightadj[0] == r_drawsurf.lightadj[0]
			&& ... )
		return cache;
```

Se qualquer um dos quatro `lightadj` mudou, ou se há dlight, o cache é
descartado e a superfície inteira é reconstruída — textura + luz, para aquele
mip. Um corredor cheio de luzes estroboscópicas (style 4, `"mamamamamama"`)
invalida o cache dez vezes por segundo, e o custo aparece como queda de
framerate. Essa é a razão técnica pela qual os mapas originais usam luzes
animadas com parcimônia, em superfícies pequenas.

### 3.4 O que simplesmente não existe

Listando explicitamente, com a justificativa no código:

- **Sombras dinâmicas de qualquer tipo.** Nem dlights nem styles têm teste de
  oclusão (§3.2). O `r_shadows` do GLQuake
  (`WinQuake/gl_rmain.c:82`, default `0`) projeta um polígono preto achatado do
  modelo no plano encontrado por `R_LightPoint` (`lightspot`/`lightplane`,
  `WinQuake/gl_rlight.c:233-234`) — é uma mancha, sem relação com nenhuma fonte
  de luz real, e ela atravessa geometria.
- **Luzes que se movem e iluminam corretamente.** A dlight se move, mas ilumina
  sem oclusão e sem sombra; ela é um borrão de brilho, não uma fonte.
- **Luz colorida.** Um byte por amostra, ponto final (§1.2).
- **Geometria móvel re-iluminada.** Uma porta ou plataforma é um *brush model*
  com lightmap própria, gravada na posição de compilação; ela **carrega a luz
  consigo** ao se mover. Uma porta que sobe leva a sombra do batente junto. Não
  existe nenhum código que reavalie lightmaps de bmodels em movimento.
- **Fontes de luz em runtime.** As entidades `light` do `.map` são consumidas
  pelo compilador e **não existem** no BSP nem no servidor. Não há como
  QuakeC criar, mover ou apagar uma luz — só como mudar a amplitude de um style
  pré-existente.
- **Radiosidade / luz indireta em tempo real.** O bounce, quando existe, foi
  assado no compilador.

### 3.5 Por que essa arquitetura, e o que veio depois

A escolha faz sentido dentro das restrições: o alvo era um Pentium 90 sem
hardware gráfico, rasterizando por software, e o Quake foi o primeiro FPS com
mundo verdadeiramente 3D. Pré-calcular a iluminação transforma o problema de
"resolver luz por pixel a 30 fps" em "ler um byte e indexar uma tabela". A
lightmap por texel foi o que permitiu ao Quake ter sombras suaves reais quando
o Doom não tinha sombra nenhuma; e a mesma lightmap é o que impediu o Quake de
ter luz dinâmica quando o Doom podia piscar uma sala inteira de graça. Os dois
fatos têm a mesma causa.

A linha evolutiva a partir daí:

- **Quake II (1997)** — lightmaps coloridas (RGB), mesma arquitetura assada,
  mesmos styles, mesmas dlights sem oclusão.
- **Quake III (1999)** — lightmaps com radiosidade no compilador, e um *light
  grid* volumétrico para iluminar entidades (resolvendo o problema de "uma
  amostra por modelo" da §1.6).
- **Doom 3 (2004)** — abandono das lightmaps: iluminação por pixel totalmente
  dinâmica com *stencil shadow volumes*. Só então "luz que se move e projeta
  sombra" virou o modelo padrão — quase uma década depois.

---

## Apêndice: mapa rápido do código

| Assunto | Arquivo:linha |
|---|---|
| Lump de iluminação no BSP | `WinQuake/bspfile.h:72`, `WinQuake/model.c:504` |
| Face em disco (`styles`, `lightofs`) | `WinQuake/bspfile.h:187-200` |
| Face em runtime (software) | `WinQuake/model.h:102-126` |
| Face em runtime (GL, com `cached_light`) | `WinQuake/gl_model.h` (`msurface_s`) |
| Extents / arredondamento para 16 | `WinQuake/model.c:711-757` |
| Animação de styles | `WinQuake/r_light.c:33`, `WinQuake/gl_rlight.c:33` |
| Combinação das lightmaps (GL) | `WinQuake/gl_rsurf.c:138-215` |
| Combinação das lightmaps (software) | `WinQuake/r_surf.c:149-207` |
| Marcação de dlights na BSP | `WinQuake/r_light.c:69-131` |
| Splat de dlight nos texels | `WinQuake/gl_rsurf.c:68-129`, `WinQuake/r_surf.c:61` |
| Flashblend (dlight falsa) | `WinQuake/gl_rlight.c:75-142` |
| Invalidação do surface cache | `WinQuake/d_surf.c:262-283` |
| Upload parcial da lightmap | `WinQuake/gl_rsurf.c:438-450`, `789-823` |
| Luz de entidades (`R_LightPoint`) | `WinQuake/r_light.c:141-259`, `WinQuake/gl_rmain.c:470-521` |
| Builtin `lightstyle` (QuakeC) | `WinQuake/pr_cmds.c:1221` |
| Recepção de `svc_lightstyle` | `WinQuake/cl_parse.c:822` |
| Styles padrão do jogo | `qw-qc/world.qc:333-371` |
| Luzes acionáveis em QuakeC | `qw-qc/misc.qc:47-105` |
| Alocação de dlights | `WinQuake/cl_main.c:317-380` |
| Efeitos que criam dlights | `WinQuake/cl_main.c:541-601`, `WinQuake/cl_tent.c:199-285` |
