# 🌳 Prophet Muhammad ﷺ Family Tree (Extended)

```mermaid
graph TD
  %% Class Definitions
  classDef ancestor fill:#e0e0e0,stroke:#333,stroke-width:1px,color:#000
  classDef believer fill:#a3e4a3,stroke:#2e7d32,stroke-width:1px,color:#000
  classDef opponent fill:#f5a3a3,stroke:#c62828,stroke-width:1px,color:#000
  classDef wife fill:#90caf9,stroke:#1565c0,stroke-width:1px,color:#000
  classDef child fill:#ffe082,stroke:#ef6c00,stroke-width:1px,color:#000
  classDef prophet fill:#fff176,stroke:#f57f17,stroke-width:2px,color:#000,font-weight:bold
  classDef sahabi fill:#c8e6c9,stroke:#388e3c,stroke-width:1px,color:#000

  %% Lineage from Adnan
  A[Adnan]:::ancestor --> B[Ma'add]:::ancestor
  B --> C[Nizār]:::ancestor
  C --> D[Mudhar]:::ancestor
  D --> E[Ilyās]:::ancestor
  E --> F[Mudrikah]:::ancestor
  F --> G[Khuzaymah]:::ancestor
  G --> H[Kinānah]:::ancestor
  H --> I[An-Nadhr - Quraysh]:::ancestor
  I --> J[Mālik]:::ancestor
  J --> K[Fihr]:::ancestor
  K --> L[Ghalib]:::ancestor
  L --> M[Lū'ayy]:::ancestor
  M --> N[Ka'b]:::ancestor
  N --> O[Murrah]:::ancestor
  O --> P[Kilāb]:::ancestor

  %% Split of Quraysh Clans
  P --> Q1[Qusayy]:::ancestor
  P --> Q2[Zuhrah Clan]:::ancestor

  %% Qusayy's Sons - Major Quraysh Clans
  Q1 --> R1['Abd Manāf]:::ancestor
  Q1 --> R2['Abd al-'Uzzā]:::ancestor
  Q1 --> R3['Abd al-Dār]:::ancestor
  Q1 --> R4['Abd Qusayy]:::ancestor

  %% Abd Manaf's Sons - Major Clans
  R1 --> S1[Hāshim - Banu Hashim]:::ancestor
  R1 --> S2['Abd Shams - Banu Umayyah]:::ancestor
  R1 --> S3[Al-Muṭṭalib]:::ancestor
  R1 --> S4[Nawfal]:::ancestor

  %% Banu Umayyah Line
  S2 --> U1[Umayyah]:::ancestor
  U1 --> U2[Ḥarb]:::ancestor
  U2 --> U3[Abū Sufyān]:::opponent
  U3 --> U4[Mu'āwiyah I - 1st Umayyad Caliph]:::believer
  U3 --> U5[Umm Ḥabībah - Wife of Prophet]:::wife

  %% Hashim to Abdul Muttalib
  S1 --> T['Abd al-Muṭṭalib - Shaybah]:::ancestor

  %% Sons of Abdul Muttalib
  T --> TA[Abu Ṭālib]:::believer
  T --> TB['Abdullāh - Father of Prophet]:::believer
  T --> TC[Ḥamzah - Asad Allah]:::sahabi
  T --> TD[Al-'Abbās - Abbasid Ancestor]:::sahabi
  T --> TE[Abū Lahab - 'Abd al-'Uzzā]:::opponent
  T --> TF[Al-Ḥārith]:::ancestor
  T --> TG[Az-Zubayr]:::ancestor
  T --> TH[Ḥajl]:::ancestor
  T --> TI[Ghaydaq]:::ancestor
  T --> TJ[Al-Muqawwam]:::ancestor

  %% Daughters of Abdul Muttalib
  T --> TK[Ṣafiyyah bint 'Abd al-Muṭṭalib]:::sahabi
  T --> TL['Ātikah]:::sahabi
  T --> TM[Umaymah]:::ancestor
  T --> TN[Arwā]:::ancestor
  T --> TO[Barrah]:::ancestor
  T --> TP[Umm Ḥakīm - al-Bayḍā']:::ancestor

  %% Abu Talib's Children
  TA --> TAA['Alī ibn Abī Ṭālib - 4th Caliph]:::sahabi
  TA --> TAB[Ja'far al-Ṭayyār]:::sahabi
  TA --> TAC['Aqīl]:::believer
  TA --> TAD[Ṭālib]:::ancestor
  TA --> TAE[Fākhitah]:::sahabi
  TA --> TAF[Jumanah]:::sahabi

  %% Abbas's Children
  TD --> TDA['Abdullāh ibn 'Abbās - The Scholar]:::sahabi
  TD --> TDB[Fadl ibn 'Abbās]:::sahabi
  TD --> TDC[Qutham]:::sahabi
  TD --> TDD['Ubaydullāh]:::sahabi
  TD --> TDE['Abd al-Raḥmān]:::sahabi

  %% Hamzah's Family
  TC --> TCA['Umārah ibn Ḥamzah]:::sahabi
  TC --> TCB[Ya'lā bint Ḥamzah]:::sahabi

  %% Safiyyah's Notable Son
  TK --> TKA[Az-Zubayr ibn al-'Awwām]:::sahabi

  %% PROPHET MUHAMMAD ﷺ
  TB --> PROPHET[Prophet Muḥammad ﷺ<br/>570-632 CE]:::prophet

  %% Wives of the Prophet
  PROPHET --> W1[1. Khadijah bint Khuwaylid<br/>Died 619 CE]:::wife
  PROPHET --> W2[2. Sawdah bint Zam'ah]:::wife
  PROPHET --> W3[3. 'Ā'ishah bint Abī Bakr]:::wife
  PROPHET --> W4[4. Ḥafṣah bint 'Umar]:::wife
  PROPHET --> W5[5. Zaynab bint Khuzaymah]:::wife
  PROPHET --> W6[6. Umm Salamah - Hind]:::wife
  PROPHET --> W7[7. Zaynab bint Jaḥsh]:::wife
  PROPHET --> W8[8. Juwayriyah bint al-Ḥārith]:::wife
  PROPHET --> W9[9. Umm Ḥabībah - Ramlah]:::wife
  PROPHET --> W10[10. Ṣafiyyah bint Ḥuyayy]:::wife
  PROPHET --> W11[11. Maymūnah bint al-Ḥārith]:::wife
  PROPHET --> W12[12. Māriyah al-Qibṭiyyah]:::wife

  %% Children from Khadijah
  W1 --> C1[Qāsim - Died young]:::child
  W1 --> C2[Zaynab - m. Abū al-'Āṣ]:::child
  W1 --> C3[Ruqayyah - m. 'Uthmān]:::child
  W1 --> C4[Umm Kulthūm - m. 'Uthmān]:::child
  W1 --> C5[Fāṭimah al-Zahrā' - m. 'Alī]:::child
  W1 --> C6['Abdullāh - al-Ṭāhir/al-Ṭayyib]:::child

  %% Child from Maria
  W12 --> C7[Ibrāhīm - Died young]:::child

  %% Zaynab's Children
  C2 --> C2A['Alī ibn Abī al-'Āṣ]:::child
  C2 --> C2B[Umāmah bint Abī al-'Āṣ]:::child

  %% Fatimah and Ali's Children (Ahl al-Bayt)
  C5 --> F1[Al-Ḥasan ibn 'Alī<br/>2nd Imam]:::sahabi
  C5 --> F2[Al-Ḥusayn ibn 'Alī<br/>3rd Imam - Karbala]:::sahabi
  C5 --> F3[Muḥsin - Died young]:::child
  C5 --> F4[Zaynab bint 'Alī]:::sahabi
  C5 --> F5[Umm Kulthūm bint 'Alī]:::sahabi

  %% Hassan's Descendants
  F1 --> F1A[Al-Ḥasan al-Muthannā]:::child
  F1 --> F1B[Zayd]:::child
  F1A --> F1AA[Many descendants - Sharifs]:::ancestor

  %% Hussain's Descendants
  F2 --> F2A['Alī Zayn al-'Ābidīn<br/>4th Imam]:::child
  F2A --> F2AA[Many descendants - Sayyids]:::ancestor

  %% Key Companions from Other Clans
  Q2 --> Z1[Wahb ibn 'Abd Manāf]:::ancestor
  Z1 --> Z2[Āminah bint Wahb<br/>Prophet's Mother]:::believer

  %% Abu Bakr's Line (Banu Taym)
  N --> ABB1[Taym Clan]:::ancestor
  ABB1 --> ABB2[Abū Bakr al-Ṣiddīq<br/>1st Caliph]:::sahabi
  ABB2 --> ABB3['Ā'ishah - Wife of Prophet]:::wife
  ABB2 --> ABB4['Abd al-Raḥmān]:::sahabi
  ABB2 --> ABB5[Asmā' bint Abī Bakr]:::sahabi

  %% Umar's Line (Banu Adi)
  N --> U_1[Adi Clan]:::ancestor
  U_1 --> U_2['Umar ibn al-Khaṭṭāb<br/>2nd Caliph]:::sahabi
  U_2 --> U_3[Ḥafṣah - Wife of Prophet]:::wife
  U_2 --> U_4['Abdullāh ibn 'Umar]:::sahabi

  %% Uthman's Line (Banu Umayyah)
  S2 --> UT1['Uthmān ibn 'Affān<br/>3rd Caliph]:::sahabi
  UT1 --> UT2[Ruqayyah - Wife 1]:::child
  UT1 --> UT3[Umm Kulthūm - Wife 2]:::child

  %% Ali married to Fatimah (shown above)
  TAA --> ALI_F[Fāṭimah al-Zahrā']:::child

  %% Legend
  subgraph Legend
    L1[Prophet Muhammad ﷺ]:::prophet
    L2[Believers/Sahaba]:::sahabi
    L3[Strong Believers]:::believer
    L4[Wives]:::wife
    L5[Children/Descendants]:::child
    L6[Ancestors]:::ancestor
    L7[Opponents]:::opponent
  end
```

## Key Notes:

### Major Quraysh Clans:
- **Banu Hashim**: Prophet's clan (Abd al-Muttalib's descendants)
- **Banu Umayyah**: Umayyad dynasty founders (Abd Shams's descendants)
- **Banu Taym**: Abu Bakr's clan
- **Banu Adi**: Umar's clan
- **Banu Zuhrah**: Prophet's maternal grandfather's clan

### The Rightly Guided Caliphs (Khulafa Rashidun):
1. Abu Bakr al-Siddiq (573-634) - Banu Taym
2. Umar ibn al-Khattab (584-644) - Banu Adi
3. Uthman ibn Affan (576-656) - Banu Umayyah
4. Ali ibn Abi Talib (600-661) - Banu Hashim

### Ahl al-Bayt (Household of the Prophet):
- Prophet Muhammad ﷺ
- Fatimah al-Zahra
- Ali ibn Abi Talib
- Hassan ibn Ali
- Hussain ibn Ali

### Important Family Connections:
- **Safiyyah bint Abd al-Muttalib**: Prophet's aunt, mother of Zubayr ibn al-Awwam
- **Hamzah**: Prophet's uncle, martyred at Uhud (625 CE)
- **Abbas**: Prophet's uncle, ancestor of Abbasid dynasty
- **Abdullah ibn Abbas**: "The Scholar," renowned companion and exegete

### Descendants:
- **Sharifs**: Descendants of Hassan ibn Ali
- **Sayyids**: Descendants of Hussain ibn Ali
- **Abbasids**: Descendants of Abbas (Abbasid Caliphate 750-1258)
- **Umayyads**: Descendants of Umayyah (Umayyad Caliphate 661-750)
