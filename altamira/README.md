# Topologías de graph-zenith
| File | Radix | Switches | Servers | Up links | Stats file |
|:-:|:-:|:-:|:-:|:-:|:-:|
| rfc_12_1.txt | 12 | 11 + 22 | 132 | 6 | rfc_12_1_stats.txt |
| rfc_12_2.txt | 12 | 13 + 26 | 156 | 6 | rfc_12_2_stats.txt |
| rfc_12_3.txt | 12 | 31 + 62 | 372 | 6 | rfc_12_3_stats.txt |
| rfc_12_4.txt | 12 | 70 + 140 | 840 | 6 | rfc_12_4_stats.txt |
| rfc_12_5.txt | 12 | 170 + 340 | 2040 | 6 | rfc_12_5_stats.txt |
| rfc_12_6.txt | 12 | 115 + 230 | 1380 | 6 | rfc_12_6_stats.txt |
| rfc_12_7.txt | 12 | 104 + 208 | 1248 | 6 | rfc_12_7_stats.txt |
| rfc_36_1.txt | 36 | 45 + 90 | 1620 | 18 | rfc_36_1_stats.txt |
| rfc_36_2.txt | 36 | 65 + 130 | 2340 | 18 | rfc_36_2_stats.txt |
| rfc_36_3.txt | 36 | 307 + 614 | 11052 | 18 | rfc_36_3_stats.txt |
| rfc_36_4.txt | 36 | 1389 + 2778 | 50004 | 18 | rfc_36_4_stats.txt |
| rfc_36_5.txt | 36 | 2461 + 3852 | 50076 | 23 | rfc_36_5_stats.txt |
| rfc_36_6.txt | 36 | 2778 + 5556 | 100008 | 18 | rfc_36_6_stats.txt |
| rfc_36_7.txt | 36 | 384 + 768 | 13824 | 18 | rfc_36_7_stats.txt |
| rfc_36_8.txt | 36 | 5556 + 11112 | 200016 | 18 | - |
| rfc_36_22k | 36 | 614 + 1228 | 22104 | 18 | rfc_36_22k_stats |
| rfc_36_22k_20 | 36 | 770 + 1386 | 22176 | 20 | rfc_36_22k_20_stats |
| rfc_36_22k_22 | 36 | 968 + 1584 | 22176 | 22 | rfc_36_22k_22_stats |
| rfc_36_u12_1 | 36 | 152 + 456 | 10944 | 12 | rfc_36_u12_1_stats |
| rfc_36_u12_2 | 36 | 192 + 576 | 13824 | 12 | rfc_36_u12_2_stats |
| rfc_36_u12_3 | 36 | 232 + 696 | 16704 | 12 | rfc_36_u12_3_stats |
| rfc_36_u16_1 | 36 | 248 + 558 | 11160 | 16 | rfc_36_u16_1_stats |
| rfc_36_u16_2 | 36 | 312 + 702 | 14040 | 16 | rfc_36_u16_2_stats |
| rfc_36_u16_3 | 36 | 368 + 828 | 16560 | 16 | rfc_36_u16_3_stats |
| rfc_36_u18_2 | 36 | 375 + 750 | 13500 | 18 | rfc_36_u18_2_stats |
| rfc_36_u18_3 | 36 | 463 + 926 | 16668 | 18 | rfc_36_u18_3_stats |
| rfc_36_u20_1 | 36 | 380 + 684 | 10944 | 20 | rfc_36_u20_1_stats |
| rfc_36_u20_2 | 36 | 480 + 864 | 13824 | 20 | rfc_36_u20_2_stats |
| rfc_36_u20_3 | 36 | 580 + 1044 | 16704 | 20 | rfc_36_u20_3_stats |

# Topologías de CAMINOS
| Name | Radix | Switches | Servers | Up links | Levels |
|:-:|:-:|:-:|:-:|:-:|:-:|
| OFT | 12 | 31 + 62 | 372 | 6 | 2 |
| OFT | 36 | 307 + 614 | 11052 | 18 | 2 |
| FT | 12 | 72 + 72 + 36 | 432 | 6 | 3 |
| FT | 36 | 648 + 648 + 324 | 11664 | 18 | 3 |
| FT | 36 | 11664 + 11664 + 5832 | 209952 | 18 | 4 |

# Ejecuciones Altamira
## RFC (Lazy)
### Radix 12 (varios candidatos)
- **prueba-07**: RFC (132)
- **prueba-08**: RFC (156)
- **prueba-09**: RFC (372)

### Radix 36
- **prueba-10**: RFC (1620)
- **prueba-11**: RFC (2340)
- **prueba-12**: RFC (11052) sin terminar

## OFT
- **prueba-23**: OFT (372)
- **prueba-24**: OFT (11052) sin terminar 

## Lazy (un candidato y determinista) Uniform, RandomPermutation
### Radix 12
- **prueba-30**: RFC (132)
- **prueba-31**: RFC (156)
- **prueba-32**: RFC (372)

### Radix 36
- **prueba-33**: RFC (1620)
- **prueba-34**: RFC (2340)
- **prueba-35**: RFC (11052)

## CartesianTransform
### Radix 12
- **prueba-56**: RFC (132)
- **prueba-57**: RFC (156)
- **prueba-58**: RFC (372)

### Radix 36
- **prueba-59**: RFC (1620)
- **prueba-60**: RFC (2340)
- **prueba-61**: RFC (11052)

## Lazy (un candidato y no determinista) Uniform, RandomPermutation
### Radix 12
- **prueba-42**: RFC (132)
- **prueba-43**: RFC (156)
- **prueba-44**: RFC (372)

### Radix 36
- **prueba-45**: RFC (1620)
- **prueba-46**: RFC (2340)
- **prueba-47**: RFC (11052)

## CartesianTransform
### Radix 12
- **prueba-50**: RFC (132)
- **prueba-51**: RFC (156)
- **prueba-52**: RFC (372)

### Radix 36
- **prueba-53**: RFC (1620)
- **prueba-54**: RFC (2340)
- **prueba-55**: RFC (11052)

## Lazy (varios candidatos y determinista)
### Radix 12
- **prueba-36**: RFC (132)
- **prueba-37**: RFC (156)
- **prueba-38**: RFC (372)

### Radix 36
- **prueba-39**: RFC (1620)
- **prueba-40**: RFC (2340)
- **prueba-41**: RFC (11052) RandomPermutation sin terminar

## OFT con speedup y always
- **prueba-48**: OFT (372)
- **prueba-49**: OFT (11052)
## OFT con speedup y lazy determinista
- **prueba-62**: OFT (372)
- **prueba-63**: OFT (11052)
## OFT con speedup y lazy no determinista
- **prueba-64**: OFT (372)
- **prueba-65**: OFT (11052)

## Lazy UGAL mejorado (no determinista y corrección de casos)
### Radix 12
- **prueba-74**: RFC (132)
- **prueba-75**: RFC (156)
- **prueba-76**: RFC (372)

### Radix 36
- **prueba-77**: RFC (1620)
- **prueba-78**: RFC (2340)
- **prueba-79**: RFC (11052) sin terminar

## Lazy + KSP
### Radix 12
- **prueba-80**: RFC (132)
- **prueba-81**: RFC (156)
- **prueba-82**: RFC (372)

### Radix 36
- **prueba-83**: RFC (1620)
- **prueba-84**: RFC (2340) OOM error 
- **prueba-85**: RFC (11052) OOM error 

## Comparación
| Topología | Nº máximo de rutas mínimas |
|:---------:|:----:|
| RFC (12,132) | 5 (distancia=2) |
| RFC (12,156) | 5 (distancia=2), 7 (distancia=3), 5 (distancia=4) |
| RFC (12,372) | 4 (distancia=2), 6 (distancia=3), 4 (distancia=4) |
| RFC (12,1620) | 13 (distancia=2) |
| RFC (12,2340) | 12 (distancia=2), 16 (distancia=3), 12 (distancia=4) |
| RFC (12,11052) | <=10 (distancia=2), <=14 (distancia=3), <=10 (distancia=4) |

## KSPAdaptive con Randomized
- **prueba-89**: RFC (132) k=[1,6]
- **prueba-90**: RFC (156) k=[1,6]
- **prueba-91**: RFC (372) k=[1,6]

## KSPAdaptive con RandomizedSuccesiveDisjoint
- **prueba-92**: RFC (132) k=[1,6]
- **prueba-93**: RFC (156) k=[1,6]
- **prueba-94**: RFC (372) k=[1,6]

# Adición de LowestSinghWeight
## KSP con Randomized
- **prueba-95**: RFC (132) k=[1,6]
- **prueba-96**: RFC (156) k=[1,6]
- **prueba-97**: RFC (372) k=[1,6]

## KSP con RandomizedSuccesiveDisjoint
- **prueba-98**: RFC (132) k=[1,6]
- **prueba-99**: RFC (156) k=[1,6]
- **prueba-100**: RFC (372) k=[1,6]

## KSPAdaptive con RandomizedSuccesiveDisjoint
- **prueba-104**: RFC (132) k=[1,6]
- **prueba-105**: RFC (156) k=[1,6]
- **prueba-106**: RFC (372) k=[1,6]

# pattern=FixedRandom

## KSPAdaptive con Randomized k=[1,10]
- **prueba-110**: RFC (132)
- **prueba-111**: RFC (156)
- **prueba-112**: RFC (372)

- **prueba-114**: RFC (1620)
- **prueba-115**: RFC (2340)
- **prueba-116**: RFC (11052)

- **prueba-113**: OFT (372)
- **prueba-117**: OFT (11052) OOM error -> Triton (prueba-56)

## Valiant
- **prueba-118**: RFC (132)

- **prueba-121**: OFT (372)
- **prueba-122**: OFT (11052)

- **prueba-123**: RFC (1620)

## Polarized nuevas políticas 
- **prueba-130**: RFC (132)
- **prueba-131**: RFC (156)
- **prueba-132**: RFC (372)

- **prueba-133**: RFC (1620)  
- **prueba-134**: RFC (2340) 
- **prueba-135**: RFC (11052)

## Polarized con homogéneos y 3 CVs 
- **prueba-136**: RFC (132)
- **prueba-137**: RFC (156)
- **prueba-138**: RFC (372)

- **prueba-139**: RFC (1620)  
- **prueba-140**: RFC (2340) 
- **prueba-141**: RFC (11052)

- **prueba-192**: OFT (372) 
- **prueba-193**: OFT (11052)

## KSPAdaptive con elefantes y ratones y uniforme
- **prueba-148**: RFC (132)
- **prueba-149**: RFC (156)
- **prueba-150**: RFC (372)

- **prueba-151**: RFC (1620)
- **prueba-152**: RFC (2340)
- **prueba-153**: RFC (11052)

## Polarized con elefantes y ratones y uniforme
- **prueba-160**: RFC (132)
- **prueba-161**: RFC (156)
- **prueba-162**: RFC (372)

- **prueba-163**: RFC (1620)
- **prueba-164**: RFC (2340)
- **prueba-165**: RFC (11052)

- **prueba-190**: OFT (372)
- **prueba-191**: OFT (11052)

## KSPAdaptive con elefantes y ratones y tráficos adversos
- **prueba-173**: RFC (132)
- **prueba-174**: RFC (156)
- **prueba-175**: RFC (372)

- **prueba-176**: RFC (1620)
- **prueba-177**: RFC (2340)
- **prueba-178**: RFC (11052)

## Polarized con elefantes y ratones y tráficos adversos
- **prueba-179**: RFC (132)
- **prueba-180**: RFC (156)
- **prueba-181**: RFC (372)

- **prueba-182**: RFC (1620)
- **prueba-183**: RFC (2340)
- **prueba-184**: RFC (11052)

- **prueba-185**: OFT (372)
- **prueba-186**: OFT (11052)

## KSPAdaptive con elefantes y ratones y producto bipartito
- **prueba-194**: RFC (132)
- **prueba-195**: RFC (156)
- **prueba-196**: RFC (372)

- **prueba-197**: RFC (1620)
- **prueba-198**: RFC (2340)
- **prueba-199**: RFC (11052)

- **prueba-226**: OFT (372) error de cartesian transform
- **prueba-227**: OFT (11052) error 

## Shortest con elefantes y ratones y producto bipartito
- **prueba-200**: RFC (132)
- **prueba-201**: RFC (156)
- **prueba-202**: RFC (372)

- **prueba-203**: RFC (1620)
- **prueba-204**: RFC (2340)
- **prueba-205**: RFC (11052)

## Shortest con homogéneos
- **prueba-206**: RFC (132)
- **prueba-207**: RFC (156)
- **prueba-208**: RFC (372)

- **prueba-209**: RFC (1620)
- **prueba-210**: RFC (2340)
- **prueba-211**: RFC (11052)

## Shortest con elefantes y ratones y tráficos adversos
- **prueba-212**: RFC (132)
- **prueba-213**: RFC (156)
- **prueba-214**: RFC (372)

- **prueba-215**: RFC (1620)
- **prueba-216**: RFC (2340)
- **prueba-217**: RFC (11052)

## KSPAdaptive con producto bipartito
- **prueba-218**: RFC (132)
- **prueba-219**: RFC (156)
- **prueba-220**: RFC (372)

- **prueba-221**: RFC (1620)
- **prueba-222**: RFC (2340)
- **prueba-223**: RFC (11052)

- **prueba-224**: OFT (372)
- **prueba-225**: OFT (11052) error

## Polarized con producto bipartito 
- **prueba-228**: RFC (132)
- **prueba-229**: RFC (156)
- **prueba-230**: RFC (372)

- **prueba-231**: RFC (1620)  
- **prueba-232**: RFC (2340) 
- **prueba-233**: RFC (11052)

- **prueba-234**: OFT (372) 
- **prueba-235**: OFT (11052)

## Polarized con elefantes y ratones y producto bipartito
- **prueba-236**: RFC (132)
- **prueba-237**: RFC (156)
- **prueba-238**: RFC (372)

- **prueba-239**: RFC (1620)
- **prueba-240**: RFC (2340)
- **prueba-241**: RFC (11052)

- **prueba-242**: OFT (372)
- **prueba-243**: OFT (11052)

## Shortest con producto bipartito
- **prueba-244**: RFC (132)
- **prueba-245**: RFC (156)
- **prueba-246**: RFC (372)

- **prueba-247**: RFC (1620)
- **prueba-248**: RFC (2340)
- **prueba-249**: RFC (11052)

- **prueba-250**: OFT (372)
- **prueba-251**: OFT (11052)

## Shortest con elefantes y ratones y uniforme
- **prueba-252**: RFC (132)
- **prueba-253**: RFC (156)
- **prueba-254**: RFC (372)

- **prueba-255**: RFC (1620)
- **prueba-256**: RFC (2340)
- **prueba-257**: RFC (11052)

## Shortest con elefantes y ratones
- **prueba-258**: OFT (372)
- **prueba-259**: OFT (11052)

## UpDownDeroutingLazy
- **prueba-154**: RFC (132)
- **prueba-155**: RFC (156)
- **prueba-166**: RFC (372) cambio politicas de CV

- **prueba-157**: RFC (1620)
- **prueba-158**: RFC (2340)
- **prueba-159**: RFC (11052) parado

## UpDownDeroutingAlways
- **prueba-167**: RFC (132)
- **prueba-168**: RFC (156)
- **prueba-169**: RFC (372)

- **prueba-170**: RFC (1620)
- **prueba-171**: RFC (2340) parado
- **prueba-172**: RFC (11052) parado

## Polarized con homogéneos
- **prueba-260**: RFC (840) least_paths => 10
- **prueba-263**: RFC (1248) least_paths => 5
- **prueba-262**: RFC (1380) least_paths => 3
- **prueba-261**: RFC (2040) least_paths => 1

## Polarized con elefantes y ratones
- **prueba-264**: RFC (840)
- **prueba-265**: RFC (1248)
- **prueba-266**: RFC (1380)
- **prueba-267**: RFC (2040)

## KSPAdaptive k=[16,28] con homogéneos
- **prueba-268**: RFC (1620)
- **prueba-269**: RFC (2340) en triton
- **prueba-270**: RFC (11052)

## KSPAdaptive k=[50,400] con homogéneos y Randomize
- **prueba-271**: RFC (1620)
- **prueba-62**: RFC (2340) en Triton
- **prueba-273**: RFC (11052) sin terminar -> prueba-63 en Triton

## KSPAdaptive k=18 con homogéneos y RandomizedSuccesiveDisjoint
- **prueba-274**: RFC (1620)
- **prueba-275**: RFC (2340)
- **prueba-276**: RFC (11052)


