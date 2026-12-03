                                                                           ==========
                                                                           Cenník VLD
                                                                           ==========

Autor: curo.sk

  PREMENNÉ PARAMETRE
┌────────────────────┬───────────────────────────────────────────────────┐
│ Názov a hodnota    │ Popis                                             │
├────────────────────┼───────────────────────────────────────────────────┤
│ IDK = 0            │ NASTAVENIA IDK                                    │
│ CB = 0.0254        │ Cena bodu                                         │
│ CBSVALZ = 0.009255 │ Cena bodu SVaLZ                                   │
│ CBEU = 0.0254      │ Cena bodu Nekapitovany(EU)                        │
│ AGTC = 4.8         │ AGTC                                              │
│ PP50 = 10          │ PP50                                              │
│ FOB = 2            │ Pripočítaľná položka FOB k výkonom 159a,159z,159x │
│ EDU = 2            │ EDU k výkonom H0003, H0004                        │
└────────────────────┴───────────────────────────────────────────────────┘


  CENY ZA PACIENTA
┌─────────────────┬───────────────┬──────────┬───────────────────────────────────┐
│ Popis           │ Premenná cena │ Vzorec   │ Podmienka                         │
├─────────────────┼───────────────┼──────────┼───────────────────────────────────┤
│ vek od 18 do 19 │          5.17 │ IDK+cena │ p.kapitacia && p|vekMedzi(18, 19) │
│ vek od 19 do 27 │          3.44 │ IDK+cena │ p.kapitacia && p|vekMedzi(19, 27) │
│ vek od 27 do 45 │          3.58 │ IDK+cena │ p.kapitacia && p|vekMedzi(27, 45) │
│ vek od 45 do 51 │          3.63 │ IDK+cena │ p.kapitacia && p|vekMedzi(45, 51) │
│ vek od 51 do 53 │          4.02 │ IDK+cena │ p.kapitacia && p|vekMedzi(51, 53) │
│ vek od 53 do 57 │          4.74 │ IDK+cena │ p.kapitacia && p|vekMedzi(53, 57) │
│ vek od 57 do 61 │          5.29 │ IDK+cena │ p.kapitacia && p|vekMedzi(57, 61) │
│ vek od 61 do 64 │          6.16 │ IDK+cena │ p.kapitacia && p|vekMedzi(61, 64) │
│ vek od 64 do 68 │          6.52 │ IDK+cena │ p.kapitacia && p|vekMedzi(64, 68) │
│ vek od 68 do 72 │          6.79 │ IDK+cena │ p.kapitacia && p|vekMedzi(68, 72) │
│ vek od 72 do 87 │          7.49 │ IDK+cena │ p.kapitacia && p|vekMedzi(72, 87) │
│ vek od 87+      │          8.52 │ IDK+cena │ p.kapitacia && p|vekMedzi(87)     │
└─────────────────┴───────────────┴──────────┴───────────────────────────────────┘


  CENY ZA VÝKONY
┌─────────────────┬───────────────────────────┬───────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│   Premenná cena │ Vzorec                    │ Popis                                         │ Podmienka                                                    │
├─────────────────┼───────────────────────────┼───────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│            4.79 │ vv.pocet*cena             │ Nekapitovaný - Vykon 4                        │ !p.kapitacia && vv.kod in ['4']                              │
│            6.38 │ vv.pocet*cena             │ Nekapitovaný - Vykon 8                        │ !p.kapitacia && vv.kod in ['8']                              │
│            null │ vv.bodyCelkom*CBSVALZ     │ Nekapitovaný - SVALZ výkon                    │ !p.kapitacia && p.typ in ['BE','CU'] && vv.typ=='SVaLZ'      │
│            null │ vv.bodyCelkom*CBEU        │ Nekapitovaný - iné ako SVALZ                  │ !p.kapitacia && p.typ in ['BE','CU'] && vv.typ!='SVaLZ'      │
│         0.00973 │ vv.bodyCelkom*cena        │ Nekapitovaný - Neodkladna statostlivost       │ !p.kapitacia && d.od|ma('jeNeodkladna') && vv.typ=='SVaLZ'   │
│          0.0339 │ vv.bodyCelkom*cena        │ Nekapitovaný - Neodkladna statostlivost       │ !p.kapitacia && d.od|ma('jeNeodkladna') && vv.typ!='SVaLZ'   │
│           0.027 │ vv.bodyCelkom*cena        │ Výkon 1b                                      │ vv.kod in ['1b']                                             │
│           0.027 │ vv.bodyCelkom*cena        │ Výkon 11a                                     │ vv.kod in ['11a']                                            │
│            null │ vv.bodyCelkom*CB          │ Výkon 64                                      │ vv.kod in ['64']                                             │
│           0.027 │ vv.bodyCelkom*cena        │ Výkon 70                                      │ vv.kod in ['70']                                             │
│            5.65 │ vv.pocet*cena             │ CRP                                           │ vv.kod in ['4571a','4571A']                                  │
│            5.98 │ vv.pocet*cena             │ EKG                                           │ vv.kod in ['5702','5702Z']                                   │
│          0.0882 │ vv.bodyCelkom*cena        │ TOKS                                          │ vv.kod in ['159a','159x','159z']                             │
│          0.0882 │ vv.bodyCelkom*cena        │ Cholesterol ako cast PP                       │ vv.kod in ['159b']                                           │
│            0.09 │ vv.bodyCelkom*cena        │ Očkovanie                                     │ vv.kod in ['252b']                                           │
│              10 │ vv.pocet*cena             │ Očkovanie Covid 252L                          │ vv.kod in ['252L']                                           │
│             7.5 │ vv.pocet*cena             │ Očkovanie Covid 252K                          │ vv.kod in ['252K']                                           │
│          0.0882 │ vv.bodyCelkom*cena        │ Preventívne prehliadky                        │ vv.kod in ['160']                                            │
│           19.53 │ vv.pocet*cena             │ Predoperačné vyšetrenie                       │ vv.kod in ['60b']                                            │
│              16 │ vv.pocet*cena             │ Vykon 10                                      │ vv.kod in ['10']                                             │
│          0.0375 │ vv.bodyCelkom*cena        │ Návštevná služba                              │ vv.kod in ['25','26','29','30']                              │
│          0.0882 │ vv.bodyCelkom*cena        │ Určenie glykémie glukometrom                  │ vv.kod in ['3671']                                           │
│           0.084 │ vv.bodyCelkom*cena        │ Špecializovaná zdravotná starostlivosť pre po │ vv.kod in ['160R']                                           │
│                 │                           │ jicajtov, hasičov a záchranárov - PP          │                                                              │
│            5.98 │ vv.pocet*cena             │ Špecializovaná zdravotná starostlivosť pre po │ vv.kod in ['5702R']                                          │
│                 │                           │ jicajtov, hasičov a záchranárov - EKG         │                                                              │
│           0.065 │ vv.bodyCelkom*cena        │ Špecializovaná zdravotná starostlivosť pre po │ vv.kod in ['5766R','5708R','15bR','1227R','1255R','1544aR',' │
│                 │                           │ jicajtov, hasičov a záchranárov               │ 5708R','1205R','1591R','250bR','3525R','3592R','252bR','3784 │
│                 │                           │                                               │ R','3671R','3679R','3693R','3692R','3674aR','3677aR','5051R' │
│                 │                           │                                               │ ,'FotoR','PACSR']                                            │
│            16.2 │ vv.pocet*cena             │ Starostlivosť o poistenca s artériovou hypert │ vv.kod in ['H0003','H0004']                                  │
│                 │                           │ enziou, dyslipidémiou a/alebo obezitou        │                                                              │
│               5 │ vv.pocet*cena             │ Stratifikácia kardiovaskulárneho rizika       │ vv.kod in ['H0006']                                          │
│            6.24 │ vv.pocet*cena             │ Kvantitatívne vyšetrenie INR POCT             │ vv.kod in ['H0007']                                          │
│             7.2 │ vv.pocet*cena             │ Stanovenie ABI oscilometricky                 │ vv.kod in ['H0008']                                          │
│            19.8 │ vv.pocet*cena             │ Celodenné snímanie tlaku                      │ vv.kod in ['5715']                                           │
│          0.0882 │ vv.pocet*390*cena         │ Komplexné vyšetrenie                          │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['160']        │
│        0.028704 │ vv.pocet*cena             │ Odber krvi venepunkciou                       │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['250a']       │
│        0.028704 │ vv.pocet*cena             │ Odber krvi                                    │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['250b']       │
│        0.009718 │ vv.pocet*cena             │ Moč chemicky                                  │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['3525']       │
│        0.009718 │ vv.pocet*cena             │ FW                                            │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['3592']       │
│          0.0945 │ vv.pocet*cena             │ Očkovanie                                     │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['252b']       │
│        0.009718 │ vv.pocet*cena             │ Krvný obraz                                   │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['3784']       │
│        0.009718 │ vv.pocet*cena             │ Glukóza                                       │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['3671']       │
│        0.009718 │ vv.pocet*cena             │ GMT                                           │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['3693']       │
│        0.009718 │ vv.pocet*180*cena         │ Cholesterol                                   │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['3674']       │
│        0.009718 │ vv.pocet*cena             │ Triglyceridy                                  │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['3677a']      │
│        0.009718 │ vv.pocet*cena             │ Kreatinín                                     │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['3679']       │
│        0.009718 │ vv.pocet*cena             │ Hrudné orgány - RTG plúc                      │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['5051']       │
│        0.009718 │ vv.pocet*cena             │ EKG                                           │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['5702']       │
│        0.028704 │ vv.pocet*cena             │ Zhodnotenie výsledkov a záver                 │ vv.diagnoza in ['Z06.0','Z17.0'] && vv.kod in ['15b']        │
│             5.2 │ vv.pocet*cena             │ Skríningový antigénový test SARS-CoV-2        │ vv.kod in ['629a']                                           │
│            10.2 │ vv.pocet*cena             │ Skríningový antigénový test SARS-CoV-2 imunof │ vv.kod in ['629b']                                           │
│                 │                           │ luorerscenčnou metódou                        │                                                              │
│            8.98 │ vv.pocet*cena             │ Stanovenie D-diméru                           │ vv.kod in ['3860']                                           │
│            11.6 │ vv.pocet*cena             │ Stanovenie Troponínu                          │ vv.kod in ['4485']                                           │
│           19.78 │ vv.pocet*cena             │ N-terminálny fragment (NT-pro BNP)            │ vv.kod in ['44418']                                          │
│            4.38 │ vv.pocet*cena             │ USG POCUS                                     │ vv.kod in ['5301']                                           │
│            6.78 │ vv.pocet*cena             │ MoCA test                                     │ vv.kod in ['163']                                            │
│               2 │ vv.pocet*cena             │ Delegovaný odber krvi  (vv. 250D)             │ vv.kod in ['250D','250d']                                    │
│            null │ AGTC                      │ Pripočitateľné položky                        │ vv.kod=='AGTC'                                               │
│            null │ PP50                      │ Pripočitateľné položky                        │ vv.kod=='PP50'                                               │
│            null │ FOB                       │ Pripočitateľné položky                        │ vv.kod=='FOB'                                                │
│            null │ EDU                       │ Pripočitateľné položky                        │ vv.kod=='EDU'                                                │
│        0.009255 │ vv.bodyCelkom*cena        │ Nekapitovaný EU - SVALZ výkon                 │ !p.kapitacia && p.typ in ['EU'] && vv.typ=='SVaLZ'           │
│          0.0254 │ vv.bodyCelkom*cena        │ Nekapitovaný EU - iné ako SVALZ               │ !p.kapitacia && p.typ in ['EU'] && vv.typ!='SVaLZ'           │
│        0.009255 │ vv.bodyCelkom*cena        │ EÚ - SVALZ výkon                              │ p.typ in ['EU'] && vv.typ=='SVaLZ'                           │
│          0.0254 │ vv.bodyCelkom*cena        │ EÚ - iné ako SVALZ                            │ p.typ in ['EU'] && vv.typ!='SVaLZ'                           │
└─────────────────┴───────────────────────────┴───────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘


  BODY ZA VÝKONY
┌─────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────┬───────────────────────────┐
│     Počet bodov │ Kódy výkonov                                                                                              │ Podmienka                 │
├─────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────────────────────┤
│              40 │ 70                                                                                                        │                           │
│             390 │ 160                                                                                                       │                           │
│             390 │ 160                                                                                                       │                           │
│             160 │ 1b                                                                                                        │                           │
│            1000 │ 1c                                                                                                        │                           │
│             210 │ 11a                                                                                                       │                           │
│             390 │ 160R                                                                                                      │                           │
└─────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────────────────────┘


  CENY ZA AMBULANTNE PODANÉ LIEKY
┌─────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────┬───────────────────────────┐
│            Cena │ Kódy                                                                                                      │ Typ                       │
└─────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────────────────────┘


  KONTROLA DEKURZU
┌─────────────────────────────────┬────────────┬──────────────────────────────────────────────────────┬──────────────────────────────────────────────────────┐
│ Popis                           │ Dôležitosť │ Ak platí ...                                         │ tak má platiť                                        │
└─────────────────────────────────┴────────────┴──────────────────────────────────────────────────────┴──────────────────────────────────────────────────────┘

