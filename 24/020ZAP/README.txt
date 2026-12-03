                                                                           ==========
                                                                           Cenník VLD
                                                                           ==========

Autor: curo.sk

  PREMENNÉ PARAMETRE
┌────────────────────┬────────────────────────────┐
│ Názov a hodnota    │ Popis                      │
├────────────────────┼────────────────────────────┤
│ IDK = 0            │ NASTAVENIA IDK             │
│ CB = 0             │ Cena bodu                  │
│ CBSVALZ = 0.009718 │ Cena bodu SVaLZ            │
│ CBEU = 0.028704    │ Cena bodu Nekapitovany(EU) │
│ AGTC = 4.8         │ AGTC                       │
│ PP50 = 10          │ PP50                       │
│ EDU = 2            │ EDU                        │
└────────────────────┴────────────────────────────┘


  CENY ZA PACIENTA
┌─────────────────┬───────────────┬──────────┬───────────────────────────────────┐
│ Popis           │ Premenná cena │ Vzorec   │ Podmienka                         │
├─────────────────┼───────────────┼──────────┼───────────────────────────────────┤
│ vek od 18 do 19 │          5.38 │ IDK+cena │ p.kapitacia && p|vekMedzi(18, 19) │
│ vek od 19 do 27 │          3.52 │ IDK+cena │ p.kapitacia && p|vekMedzi(19, 27) │
│ vek od 27 do 45 │          3.63 │ IDK+cena │ p.kapitacia && p|vekMedzi(27, 45) │
│ vek od 45 do 51 │          3.65 │ IDK+cena │ p.kapitacia && p|vekMedzi(45, 51) │
│ vek od 51 do 53 │          3.92 │ IDK+cena │ p.kapitacia && p|vekMedzi(51, 53) │
│ vek od 53 do 57 │          4.32 │ IDK+cena │ p.kapitacia && p|vekMedzi(53, 57) │
│ vek od 57 do 61 │          4.88 │ IDK+cena │ p.kapitacia && p|vekMedzi(57, 61) │
│ vek od 61 do 64 │          5.85 │ IDK+cena │ p.kapitacia && p|vekMedzi(61, 64) │
│ vek od 64 do 68 │          6.74 │ IDK+cena │ p.kapitacia && p|vekMedzi(64, 68) │
│ vek od 68 do 72 │          7.29 │ IDK+cena │ p.kapitacia && p|vekMedzi(68, 72) │
│ vek od 72 do 87 │          8.15 │ IDK+cena │ p.kapitacia && p|vekMedzi(72, 87) │
│ vek od 87+      │          8.09 │ IDK+cena │ p|vekMedzi(87)                    │
└─────────────────┴───────────────┴──────────┴───────────────────────────────────┘


  CENY ZA VÝKONY
┌─────────────────┬───────────────────────────┬───────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│   Premenná cena │ Vzorec                    │ Popis                                         │ Podmienka                                                    │
├─────────────────┼───────────────────────────┼───────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│            null │ vv.bodyCelkom*CBSVALZ     │ Nekapitovaný - neodkladná starostlivosť - SVA │ !p.kapitacia && d.od|ma('jeNeodkladna') && vv.typ=='SVaLZ'   │
│                 │                           │ LZ                                            │                                                              │
│        0.025959 │ vv.bodyCelkom*cena        │ Nekapitovaný - neodkladná - iné ako SVALZ     │ !p.kapitacia && d.od|ma('jeNeodkladna') && vv.typ!='SVaLZ'   │
│           0.027 │ vv.bodyCelkom*cena        │ Výkon 1b                                      │ vv.kod in ['1b']                                             │
│           0.027 │ vv.bodyCelkom*cena        │ Výkon 11a                                     │ vv.kod in ['11a']                                            │
│           0.027 │ vv.bodyCelkom*cena        │ Výkon 70                                      │ vv.kod in ['70']                                             │
│          0.0882 │ vv.bodyCelkom*cena        │ TOKS                                          │ vv.kod in ['159a','159b','159x','159z']                      │
│          0.0882 │ vv.bodyCelkom*cena        │ Určenie glykémie glukometrom                  │ vv.kod in ['3671']                                           │
│          0.0945 │ vv.bodyCelkom*cena        │ Očkovanie                                     │ vv.kod in ['252b']                                           │
│              10 │ vv.pocet*cena             │ Očkovanie Covid 252L                          │ vv.kod in ['252L']                                           │
│             7.5 │ vv.pocet*cena             │ Očkovanie Covid 252K                          │ vv.kod in ['252K']                                           │
│          0.0375 │ vv.bodyCelkom*cena        │ Návštevná služba                              │ vv.kod in ['25','26','29','30']                              │
│          0.0882 │ vv.bodyCelkom*cena        │ Preventina prehliadka                         │ vv.kod in ['160']                                            │
│           19.53 │ vv.pocet*cena             │ Predoperačné vyšetrenie                       │ vv.kod in ['60b']                                            │
│          0.0078 │ vv.bodyCelkom*cena        │ EKG                                           │ vv.kod in ['5702','5702C']                                   │
│            5.98 │ vv.pocet*cena             │ EKG (5702Z,5702ZV)                            │ vv.kod in ['5702Z','5702']                                   │
│            5.82 │ vv.pocet*cena             │ CRP                                           │ vv.kod in ['4571A','4571a']                                  │
│            21.6 │ vv.pocet*cena             │ Vykon 10                                      │ vv.kod in ['10']                                             │
│               5 │ vv.pocet*cena             │ Stratifikacia CMP                             │ vv.kod in ['H0006']                                          │
│            8.98 │ vv.pocet*cena             │ Stanovenie D-diméru                           │ vv.kod in ['3860']                                           │
│            11.6 │ vv.pocet*cena             │ Stanovenie TroponínuT                         │ vv.kod in ['4485']                                           │
│           19.78 │ vv.pocet*cena             │ N-terminálny fragment (NT-pro BNP)            │ vv.kod in ['44418']                                          │
│            4.38 │ vv.pocet*cena             │ USG vyšetrenie POCUS                          │ vv.kod in ['5301']                                           │
│             5.2 │ vv.pocet*cena             │ Skríningový antigénový test SARS-CoV-2        │ vv.kod in ['629a']                                           │
│            10.2 │ vv.pocet*cena             │ Skríningový antigénový test SARS-CoV-2 imunof │ vv.kod in ['629b']                                           │
│                 │                           │ luorerscenčnou metódou                        │                                                              │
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
│            null │ AGTC                      │ Pripočitateľné položky                        │ vv.kod=='AGTC'                                               │
│            null │ PP50                      │ Pripočitateľné položky                        │ vv.kod=='PP50'                                               │
│            null │ EDU                       │ Pripočitateľné položky                        │ vv.kod=='EDU'                                                │
│            null │ vv.bodyCelkom*CBSVALZ     │ Nekapitovaný -  EU - SVALZ                    │ !p.kapitacia && p.typ in ['EU'] && vv.typ=='SVaLZ'           │
│            null │ vv.bodyCelkom*CBEU        │ Nekapitovaný - EU -  iné ako SVALZ            │ !p.kapitacia && p.typ in ['EU'] && vv.typ!='SVaLZ'           │
│            null │ vv.bodyCelkom*CBSVALZ     │ EÚ - SVALZ výkon                              │ p.typ in ['EU'] && vv.typ=='SVaLZ'                           │
│            null │ vv.bodyCelkom*CBEU        │ EÚ - iné ako SVALZ                            │ p.typ in ['EU'] && vv.typ!='SVaLZ'                           │
└─────────────────┴───────────────────────────┴───────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘


  BODY ZA VÝKONY
┌─────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────┬───────────────────────────┐
│     Počet bodov │ Kódy výkonov                                                                                              │ Podmienka                 │
├─────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────────────────────┤
│              40 │ 70                                                                                                        │                           │
│             390 │ 160                                                                                                       │                           │
│             390 │ 160R                                                                                                      │                           │
│             180 │ 159a                                                                                                      │                           │
│             180 │ 159x                                                                                                      │                           │
│             180 │ 159z                                                                                                      │                           │
│            1000 │ 1c                                                                                                        │                           │
│             210 │ 11a                                                                                                       │                           │
└─────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────────────────────┘


  CENY ZA AMBULANTNE PODANÉ LIEKY
┌─────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────┬───────────────────────────┐
│            Cena │ Kódy                                                                                                      │ Typ                       │
└─────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────────────────────┘


  KONTROLA DEKURZU
┌─────────────────────────────────┬────────────┬──────────────────────────────────────────────────────┬──────────────────────────────────────────────────────┐
│ Popis                           │ Dôležitosť │ Ak platí ...                                         │ tak má platiť                                        │
└─────────────────────────────────┴────────────┴──────────────────────────────────────────────────────┴──────────────────────────────────────────────────────┘

