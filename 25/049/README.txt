                                                                       ==================
                                                                       Cenník kardiologia
                                                                       ==================

Autor: curo.sk

  PREMENNÉ PARAMETRE
┌───────────────────────┬───────────────────────┐
│ Názov a hodnota       │ Popis                 │
├───────────────────────┼───────────────────────┤
│ IPP1 = 2.48           │ IPP1                  │
│ IPP2 = 3.98           │ IPP2                  │
│ IPP3 = 6.74           │ IPP3                  │
│ IPP4 = 9.64           │ IPP4                  │
│ LIMIT = 75900         │ Limit                 │
│ EL_POBOCKA = 1        │ Používa el. pobočku ? │
│ CB = 0.03694          │ Cena bodu             │
│ CBSVALZ = 0.009159    │ Cena bodu SVaLZ       │
│ CBSVALZUSG = 0.009574 │ Cena bodu SVaLZ USG   │
│ AGTC = 4.8            │ AGTC                  │
│ PP50 = 10             │ PP50                  │
└───────────────────────┴───────────────────────┘


  CENY ZA PACIENTA
┌───────┬───────────────┬─────────┬───────────┐
│ Popis │ Premenná cena │ Vzorec  │ Podmienka │
└───────┴───────────────┴─────────┴───────────┘


  CENY ZA VÝKONY
┌─────────────────┬───────────────────────────┬───────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│   Premenná cena │ Vzorec                    │ Popis                                         │ Podmienka                                                    │
├─────────────────┼───────────────────────────┼───────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│               5 │ vv.pocet*cena             │ Odber venóznej krvi                           │ vv.kod in ['250X']                                           │
│            null │ vv.bodyCelkom*CB          │ Výkon 15b - vyodnotenie odberov               │ vv.kod in ['15b']                                            │
│            null │ vv.bodyCelkom*CB          │ Výkon 60,62,63                                │ vv.kod in ['60','62','63']                                   │
│            null │ vv.bodyCelkom*CBSVALZUSG  │ Funkčná diagnostika                           │ vv.kod in ['5301','5316','5715','5716','5728','5738','5739', │
│                 │                           │                                               │ '5742','5743']                                               │
│            null │ vv.bodyCelkom*CBSVALZUSG  │ Echokardiografia - vv. 5744, 5745, 5746, 5746 │ vv.kod in ['5744','5745','5746','5746b','5754']              │
│                 │                           │ b, 5754                                       │                                                              │
│            null │ vv.bodyCelkom*CBSVALZUSG  │ Ergometria - vv. 5708                         │ vv.kod in ['5708']                                           │
│            null │ vv.bodyCelkom*CB          │ EKG - vv. 603a, 15c                           │ vv.kod in ['603a','15c']                                     │
│            null │ vv.bodyCelkom*CBSVALZUSG  │ Ekg holter - vv. 5712, 5713, 5714             │ vv.kod in ['5712','5713','5714']                             │
│            null │ vv.bodyCelkom*CB          │ Výkon 65,66,67                                │ vv.kod in ['65','66','67']                                   │
│           0.035 │ vv.bodyCelkom*cena        │ Telemedicína                                  │ vv.kod in ['1b','1c','11a','70']                             │
│           0.026 │ vv.bodyCelkom*cena        │ Zhodnotenie rtg. dokumentácie - vv. 15d       │ vv.kod in ['15d']                                            │
│            null │ AGTC                      │ Pripočitateľné položky                        │ vv.kod=='AGTC'                                               │
│            null │ IPP1                      │ Pripočitateľné položky                        │ vv.kod=='IPP1'                                               │
│            null │ IPP2                      │ Pripočitateľné položky                        │ vv.kod=='IPP2'                                               │
│            null │ IPP3                      │ Pripočitateľné položky                        │ vv.kod=='IPP3'                                               │
│            null │ PP50                      │ Pripočitateľné položky                        │ vv.kod=='PP50'                                               │
│            null │ vv.bodyCelkom*CB          │ Výkony - Bezdomovec, Cudzinec, EU             │ p.typ in ['BE','CU','EU']                                    │
│            null │ vv.bodyCelkom*CBSVALZ     │ SVALZ výkony                                  │ vv.typ=='SVaLZ'                                              │
│            null │ vv.bodyCelkom*CB          │ Výkony - iné ako SVALZ                        │ vv.typ!='SVaLZ'                                              │
│            null │ vv.bodyCelkom*CB          │ Výkony                                        │ 1                                                            │
└─────────────────┴───────────────────────────┴───────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘


  BODY ZA VÝKONY
┌─────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────┬───────────────────────────┐
│     Počet bodov │ Kódy výkonov                                                                                              │ Podmienka                 │
├─────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────────────────────────┤
│             500 │ 60                                                                                                        │                           │
│             310 │ 62                                                                                                        │                           │
│             250 │ 63                                                                                                        │                           │
│              40 │ 70                                                                                                        │                           │
│            2000 │ 5744                                                                                                      │                           │
│            1800 │ 5745                                                                                                      │                           │
│            2100 │ 5746                                                                                                      │                           │
│             750 │ 5754                                                                                                      │                           │
└─────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────────────────────┘


  CENY ZA AMBULANTNE PODANÉ LIEKY
┌─────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────┬───────────────────────────┐
│            Cena │ Kódy                                                                                                      │ Typ                       │
└─────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────────────────────┘


  KONTROLA DEKURZU
┌─────────────────────────────────┬────────────┬──────────────────────────────────────────────────────┬──────────────────────────────────────────────────────┐
│ Popis                           │ Dôležitosť │ Ak platí ...                                         │ tak má platiť                                        │
└─────────────────────────────────┴────────────┴──────────────────────────────────────────────────────┴──────────────────────────────────────────────────────┘

