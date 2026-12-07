`Lp-n`

<!--Analizo proyecto balsa de 27Km2 de sup. a supuesta cota de coronación de 447 msnm mediante excavado a una profundidad de 4,5 metros (4 de profundidad más 0,5 m de resguardo, con taluzado de 1/1. Mapa discrepa con texto: Corona 451, solera 443. Céntrate sólo en discrepancias de cotas y capacidad, que texto y proyecto establecen 97,9Km3-->

[[Lpñn] Discrepancias de cotas y capacidad en balsa (chrome moonwalker..@gmail)](https://claude.ai/share/467502db-d225-4955-a708-01d7eba8da52)

Estoy comprobando con la geometría del plano (triángulo de lados 157,47 / 272,49 / 259,48 m) si los 97.948 m³ son coherentes con cada juego de cotas.

He revisado el documento (memoria, anejo de dimensionamiento y plano A‑A). Hay tres discrepancias reales de cotas y una de capacidad.

## 1. Cotas: el plano está desplazado 4 m respecto al texto

||Texto (apdo. 3.1)|Plano (sección A‑A)|
|-|-|-|
|Solera / fondo|447|443|
|Coronación|451,00|447|
|Cota máx. de almacenamiento|450,50|no figura (resultaría 446,50)|
|Resguardo|0,5 m|0,5 m|

* **El plano rotula como "coronación" la cota 447, que en el texto es la solera.** Las diferencias son idénticas (4 m entre fondo y coronación) y la geometría coincide, así que parece un desfase uniforme de 4 m. Pero el documento no dice cuál de los dos juegos corresponde al terreno real.
* **Ninguno de los dos recoge tu lectura de 4,5 m de excavación.** Ambos dan 4 m entre solera y coronación, resguardo incluido, y por tanto 3,5 m de lámina útil. El plano titula "balsa de 4 metros de profundidad". Si tú entiendes 4 m de agua más 0,5 m de resguardo, eso no está en el proyecto.
* **No aparece la cota del terreno natural en ninguna parte.** Sin ella no puedes saber cuánto se excava ni cuánto es terraplén. El texto dice "exceso de tierras 0 m³" y que la cara sur queda "parcialmente en terraplén", pero sin la rasante no se puede verificar. Si el terreno estuviera en torno a 447, la versión del plano (coronación a 447) sería excavación pura, y la del texto (coronación a 451) obligaría a 4 m de terraplén perimetral. Conviene contrastarlo con el levantamiento topográfico o el MDT del IGN en el punto UTM 688.577 / 4.670.924.

## 2. Capacidad: los 97.948 m³ no salen de la geometría del plano

El plano es un triángulo de lados 157,47 / 272,49 / 259,48 m, que da unos 19.935 m². Con talud 1:1 y 4 m de altura:

* Si esos lados están a la cota de coronación, el volumen hasta coronación es de unos 74.400 m³ y hasta el nivel máximo (3,5 m) de unos 64.500 m³.
* Aunque esos lados estuvieran en la solera (el caso más favorable), serían unos 85.400 m³ a 4 m y unos 74.100 m³ a 3,5 m.
* Para llegar a 97.948 m³ haría falta una altura de agua de 4,5 m con ese triángulo, que es justo la profundidad que tú supones.

Es decir, o las dimensiones del plano no son las de cálculo, o la capacidad se obtuvo con otra geometría.

## 3\. Otras incoherencias que afectan a la capacidad

* **Forma en planta:** la memoria dice "triangular" (apdo. 1.1) y el anejo "rectangular adaptada al terreno" (apdo. 4.1).
* **Unidades:** el documento da **97.948 m³ (0,098 hm³)**. Tu "97,9 Km³" y "27 Km²" parecen errores de unidad. Con 27.000 m² (2,7 ha) de superficie media a 3,5 m de lámina saldrían unos 95.000 m³, así que probablemente te refieres a 2,7 ha. El triángulo del plano da solo unas 2 ha.
* **Qué volumen es el "útil":** el texto lo llama "volumen útil de almacenamiento", pero no dice si está calculado hasta la cota máxima (3,5 m de agua) o hasta coronación (4 m).

## Qué pediría al proyectista

1. La tabla de cubicación por curvas de nivel, para saber a qué cotas se calculó el volumen.
2. La cota del terreno natural y el balance de tierras (desmonte y terraplén) con las cotas definitivas.
3. Una corrección del plano o del texto, según cuál de los dos juegos de cotas sea el correcto.



<!--I have a project to build a pound (\*.dxf added) over coordinates xyz (see \*.csv) to calculate volume to excavated soil and add it where it is needed-->


[[Lpñn] Excavation volume calculation from coordinates(chrome moonwalker..@gmail)](https://claude.ai/share/4d630bfe-bb12-49d7-a2ce-5ee84930bf50)

Reading the DXF: it's one closed polygon at Z=0, so next I'm checking its shape against the terrain grid. First I'm filing the project goal.

Still working: I'm running a first design scenario on the terrain, using the crest/floor levels from your notes, to get cut and fill volumes.

I ran a first design on your terrain and outline. It gives about 74,700 m³ of excavation and only about 1,800 m³ of fill, so roughly 73,000 m³ of soil would be left over. The map is in balsa\_cut\_fill.png.

**What the files contain**

* The CSV is a regular 2 m grid of 72,790 points covering 500 × 580 m, with elevations from 439.6 to 471.5.
* The DXF is a single closed polygon of 7 vertices enclosing about 27,000 m². It sits in a shallow depression where the terrain is 445–448 (mean about 446).

**Assumptions I used**

* The DXF line is the inner edge of the crest, at 447.
* The floor is at 443 (4 m deep), with 1:1 inner slopes.
* The dike has a 4 m wide crest and a 2:1 outer slope.
* The crest and floor levels come from the plan figures in your earlier notes, and I chose the dike dimensions myself, so please check them.

**Results (bank volumes, no swell or compaction applied)**

|Item|Volume|
|-|-|
|Excavation|about 74,700 m³|
|Fill, mostly dike on the low sides|about 1,800 m³|
|Surplus soil|about 72,900 m³|
|Capacity up to crest 447|about 101,000 m³|
|Capacity up to 446.5 (0.5 m freeboard)|about 87,600 m³|

With 1.5:1 inner slopes the excavation drops to about 71,500 m³ and the capacity up to crest to about 97,600 m³. That is close to the 97.9 figure in the project, so the real design may use a slope nearer 1.5:1.

Because the natural ground is already near the crest level, the dike needs very little soil, and most of the excavated soil has nowhere to go. The excavation includes everything inside the outline, but any soil that is not dike fill needs a separate destination.

**Question:** where do you need the surplus soil placed (a specific area, a platform, or the low sides of the dike)? If it goes in a specific area, give me its outline or coordinates so I can compute that fill. I also need to know whether the DXF line is the crest, the toe of the slope, or the floor, and the slope and dike dimensions from your project.

With 1:1 slopes, crest 447 and floor 443 give 101,000 m³ if you measure to the crest, but only 87,600 m³ with 0.5 m of freeboard (water level 446.5). The right fix depends on which of those your 97,900 m³ means. I assumed the DXF line is the inner edge of the crest, with a 4 m wide dike crest and 2:1 outer slopes.

**If the 97,900 m³ is measured to the crest (447)**

* At 1:1 you already have 101,000 m³, which is 3,100 m³ too much.
* Raising the floor to about 443.13 gives exactly 97,900 m³.
* That means about 71,650 m³ of cut and 1,820 m³ of fill, leaving about 69,800 m³ of surplus.

**If the 97,900 m³ is measured to 0.5 m below the crest (446.5)**
You are about 10,300 m³ short, and there are two ways to close it:

|Option|Cut (m³)|Fill (m³)|Surplus soil (m³)|
|-|-|-|-|
|Raise the crest to 447.44, floor stays at 443|73,400|3,460|69,900|
|Keep the crest at 447, dig the floor to 442.56|85,000|1,820|83,200|

Raising the crest costs very little extra fill because the ground around the outline is already close to 447, so the dike is thin. It also keeps more of the soil on site, whereas digging deeper adds about 11,600 m³ of surplus to haul away. Both options still leave roughly 70,000 m³ or more of surplus, which does not fit in the dike. The volumes are bank measure, so apply your swell and compaction factors to the haul and placement.

To place that surplus I still need to know where it goes: an area on the terrain, or a specific zone around the pond. If you give me its outline or coordinates, I'll compute the fill there and the full soil balance. If you tell me which definition of capacity the project uses, I'll fix the crest and floor and produce a DXF of the design surface and a volume table.

---

---

<!--I have a project to build a pound (\*.dxf added) over coordinates xyz (see \*.csv) to calculate volume to excavated soil and add it where it is needed. The project was estimated the crest elevation at 447 and the base elevation of bottom 443 meters, providing a storage capacity of 97,900 m³, and change to 1:1  slope. Recalculate to put more soil in the crest if it necessary or dig more deep to the target: 97,900 m3-->

[moonwalker..@hotmail](https://claude.ai/share/3e2141db-a10b-4abe-a355-76a049db4a50)

Con un talud 1:1 la balsa gana capacidad, así que para llegar a 97.900 m³ no hace falta profundizar ni recrecer la coronación. El problema real es el balance de tierras: con 447/443 se excavarían unos 73.000 m³ y el terraplén solo necesitaría unos 1.700 m³.

**Cómo he interpretado los archivos.** El DXF es una única polilínea cerrada de 7 vértices y 26.991 m², que he tomado como el borde interior de coronación (arista superior del talud interior). El CSV es un MDT en malla de 1 m. Dentro del polígono el terreno está entre 444,96 y 448,36, con una media de 446,0. Comprobé esta interpretación con el diseño original: con talud interior 1,5:1, el polígono a 447 y el fondo a 443 dan 97.570 m³, a menos del 0,3 % de los 97.900 m³ del proyecto. Por tanto, el talud original era casi seguro 1,5:1 y los 97.900 m³ se miden hasta coronación.

**Qué cambia con 1:1.** Con las mismas cotas 447/443, un talud 1:1 da 100.995 m³, unos 3.100 m³ más de lo necesario. Como el contorno de coronación no cambia, la capacidad depende solo de la profundidad, que para 97.900 m³ exactos es de **3,87 m**. Eso deja una única variable libre, la cota de coronación, que he fijado buscando aprovechar la tierra excavada en el terraplén.

Hipótesis: taludes interior y exterior 1:1 y ancho de coronación de 4 m. Fuera de la coronación, el talud baja en terraplén hasta el terreno más bajo o sube en desmonte donde el terreno queda por encima de la coronación.

|Opción|Coronación|Fondo|Capacidad|Excavación|Terraplén|Excedente|Altura máx. terraplén|
|-|-|-|-|-|-|-|-|
|A – mantener coronación 447|447,00|443,13|97.900 m³|73.000 m³|1.700 m³|+71.300 m³|1,8 m|
|B – intermedia|448,00|444,13|97.900 m³|45.500 m³|5.500 m³|+40.000 m³|2,8 m|
|**C – compensada**|**449,25**|**445,38**|97.900 m³|14.100 m³|14.100 m³|0|4,0 m|

Son volúmenes geométricos (en perfil). Hay dos ajustes que desplazan el punto de equilibrio a **coronación ≈ 448,90 / fondo ≈ 445,04**:

* un desbroce de unos 0,3 m de tierra vegetal, que no sirve para el terraplén (unos 9.500 m³ sobre una huella de 31.000–32.700 m²);
* un esponjamiento-compactación de alrededor del 10 %.

En el lado SO, el talud exterior no alcanza en ninguna opción terreno por debajo de 444, así que no invade el talud de la balsa existente.

En el gráfico anterior, las curvas de excavación y terraplén se cruzan hacia la cota 449,25. Cada 0,25 m que se sube la coronación reduce la excavación en unos 6.000–7.000 m³.

Antes de elegir opción conviene comprobar:

* **Cotas de llenado y desagüe.** La opción C sube el nivel máximo de agua unos 2,25 m. Hay que verificar que la toma (por gravedad o por bombeo) y las obras de desagüe siguen funcionando con las nuevas cotas.
* **Estabilidad de taludes.** Un talud 1:1 es muy vertical para un terraplén compactado de hasta 4 m y para colocar la geomembrana. Hay que comprobar la estabilidad y el anclaje de la lámina, y probablemente por eso el proyecto original usaba en torno a 1,5:1.
* **Resguardo.** Los 97.900 m³ se miden hasta coronación. Si el contrato exige volumen útil por debajo de un resguardo, el fondo tendría que bajar unos 0,5 m más, lo que mueve todas las opciones.
* **Precisión.** Con una malla de 1 m, cuenta con un margen de ±1–2 % en los volúmenes.



[moonwalker..@hotmail](https://claude.ai/share/3e2141db-a10b-4abe-a355-76a049db4a50)

