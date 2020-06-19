# Output Catalog and Restarting
The program will save a file that is named according to the prefix you chose, the username of your account, and the date.  For example:
```
NRGs27-data-rfinn-2019-Sep-24.fits
```
If you restart the program (on the same date for now), halphamain.py will read in this file, and you can continue working on galaxies.

If the file doesn't exist in the working directory, halphamain.py will create a new file, and you can start populating the rows as you analyze each galaxy.

# Contents of Output Fits File
The output catalog contains quite a large amount of information on each galaxy.  I'm sure we will pare down this list eventually...  The current columns are listed below.

WARNING: don't hold your breath while reading this list!

| Column | Name | Unit | Description |
------|------|------|---------|
| 0 | ID | None |  |
| 
| 1 | REDSHIFT | None |  |
| 2 | NSAID | None |  |
| 3 | NSA_FLAG | None |  |
| 4 | NSA_RA | deg |  |
| 5 | NSA_DEC | deg |  |
| 6 | AGCNUMBER | None |  |
| 7 | AGC_FLAG | None |  |
| 8 | AGC_RA | deg |  |
| 9 | AGC_DEC | deg |  |
| 10 | GAL_RA | deg |  |
| 11 | GAL_DEC | deg |  |
| 12 | ELLIP_RA | deg |  |
| 13 | ELLIP_DEC | deg |  |
| 14 | HA_FLAG | None |  |
| 15 | FILT_COR | None |  |
| 16 | NSA_RMAG | None |  |
| 17 | SERSIC_TH50 | arcsec |  |
| 18 | SERSIC_N | None |  |
| 19 | SERSIC_BA | None |  |
| 20 | SERSIC_PHI | deg |  |
| 21 | ZDIST | None |  |
| 22 | BBOX | None |  |
| 23 | FILTER_RATIO | None |  |
| 24 | GAL_XC | pix |  |
| 25 | GAL_XC_ERR | pix |  |
| 26 | GAL_YC | pix |  |
| 27 | GAL_YC_ERR | pix |  |
| 28 | GAL_MAG | mag |  |
| 29 | GAL_MAG_ERR | mag |  |
| 30 | GAL_RE | pix |  |
| 31 | GAL_RE_ERR | pix |  |
| 32 | GAL_N | None |  |
| 33 | GAL_N_ERR | None |  |
| 34 | GAL_BA | deg |  |
| 35 | GAL_BA_ERR | deg |  |
| 36 | GAL_PA | None |  |
| 37 | GAL_PA_ERR | None |  |
| 38 | GAL_SKY | None |  |
| 39 | GAL_CHISQ | None |  |
| 40 | GAL_2SERSIC | None |  |
| 41 | GAL_2SERSIC_ERR | None |  |
| 42 | GAL_2SERSIC_ERROR | None |  |
| 43 | GAL_2SERSIC_CHISQ | None |  |
| 44 | ELLIP_XCENTROID | pix |  |
| 45 | ELLIP_YCENTROID | pix |  |
| 46 | ELLIP_EPS | None |  |
| 47 | ELLIP_THETA | deg |  |
| 48 | ELLIP_GINI | None |  |
| 49 | ELLIP_GINI2 | None |  |
| 50 | ELLIP_AREA | None |  |
| 51 | ELLIP_SUM | None |  |
| 52 | ELLIP_ASYM | None |  |
| 53 | ELLIP_ASYM_ERR | None |  |
| 54 | ELLIP_ASYM2 | None |  |
| 55 | ELLIP_ASYM2_ERR | None |  |
| 56 | GAL_R24 | arcsec |  |
| 57 | GAL_R24_ERR | arcsec |  |
| 58 | GAL_R25 | arcsec |  |
| 59 | GAL_R25_ERR | arcsec |  |
| 60 | GAL_R26 | arcsec |  |
| 61 | GAL_R26_ERR | arcsec |  |
| 62 | GAL_R_F25 | arcsec |  |
| 63 | GAL_R_F25_ERR | arcsec |  |
| 64 | GAL_R24V | arcsec |  |
| 65 | GAL_R24V_ERR | arcsec |  |
| 66 | GAL_R25V | arcsec |  |
| 67 | GAL_R25V_ERR | arcsec |  |
| 68 | GAL_R_F50 | arcsec |  |
| 69 | GAL_R_F50_ERR | arcsec |  |
| 70 | GAL_R_F75 | arcsec |  |
| 71 | GAL_R_F75_ERR | arcsec |  |
| 72 | GAL_M24 | mag |  |
| 73 | GAL_M24_ERR | mag |  |
| 74 | GAL_M25 | mag |  |
| 75 | GAL_M25_ERR | mag |  |
| 76 | GAL_M26 | mag |  |
| 77 | GAL_M26_ERR | mag |  |
| 78 | GAL_F_30R24 | cm-2 erg s-1 |  |
| 79 | GAL_F_30R24_ERR | cm-2 erg s-1 |  |
| 80 | GAL_F_R24 | cm-2 erg s-1 |  |
| 81 | GAL_F_R24_ERR | cm-2 erg s-1 |  |
| 82 | GAL_C30 | None |  |
| 83 | GAL_C30_ERR | None |  |
| 84 | GAL_PETRO_R | arcsec |  |
| 85 | GAL_PETRO_R_ERR | arcsec |  |
| 86 | GAL_PETRO_FLUX | cm-2 erg s-1 |  |
| 87 | GAL_PETRO_FLUX_ERR | cm-2 erg s-1 |  |
| 88 | GAL_PETRO_R50 | arcsec |  |
| 89 | GAL_PETRO_R50_ERR | arcsec |  |
| 90 | GAL_PETRO_R90 | arcsec |  |
| 91 | GAL_PETRO_R90_ERR | arcsec |  |
| 92 | GAL_PETRO_CON | None |  |
| 93 | GAL_PETRO_CON_ERR | None |  |
| 94 | GAL_PETRO_MAG | mag |  |
| 95 | GAL_PETRO_MAG_ERR | mag |  |
| 96 | GAL_HR16 | arcsec |  |
| 97 | GAL_HR16_ERR | arcsec |  |
| 98 | GAL_HR17 | arcsec |  |
| 99 | GAL_HR17_ERR | arcsec |  |
| 100 | GAL_HR_F25 | arcsec |  |
| 101 | GAL_HR_F25_ERR | arcsec |  |
| 102 | GAL_HR_F50 | arcsec |  |
| 103 | GAL_HR_F50_ERR | arcsec |  |
| 104 | GAL_HR_F75 | arcsec |  |
| 105 | GAL_HR_F75_ERR | arcsec |  |
| 106 | GAL_HM16 | mag |  |
| 107 | GAL_HM16_ERR | mag |  |
| 108 | GAL_HM17 | mag |  |
| 109 | GAL_HM17_ERR | mag |  |
| 110 | GAL_HF_30R24 | cm-2 erg s-1 |  |
| 111 | GAL_HF_30R24_ERR | cm-2 erg s-1 |  |
| 112 | GAL_HF_R24 | cm-2 erg s-1 |  |
| 113 | GAL_HF_R24_ERR | cm-2 erg s-1 |  |
| 114 | GAL_HC30 | None |  |
| 115 | GAL_HC30_ERR | None |  |
| 116 | GAL_HR_F95R24 | arcsec |  |
| 117 | GAL_HR_F95R24_ERR | arcsec |  |
| 118 | GAL_HF_TOT | cm-2 erg s-1 |  |
| 119 | GAL_HF_TOT_ERR | cm-2 erg s-1 |  |
| 120 | GAL_HPETRO_R | arcsec |  |
| 121 | GAL_HPETRO_R_ERR | arcsec |  |
| 122 | GAL_HPETRO_FLUX | cm-2 erg s-1 |  |
| 123 | GAL_HPETRO_FLUX_ERR | cm-2 erg s-1 |  |
| 124 | GAL_HPETRO_R50 | arcsec |  |
| 125 | GAL_HPETRO_R50_ERR | arcsec |  |
| 126 | GAL_HPETRO_R90 | arcsec |  |
| 127 | GAL_HPETRO_R90_ERR | arcsec |  |
| 128 | GAL_HPETRO_CON | None |  |
| 129 | GAL_HPETRO_CON_ERR | None |  |
| 130 | GAL_HPETRO_MAG | mag |  |
| 131 | GAL_HPETRO_MAG_ERR | mag |  |
| 132 | GAL_LOG_SFR_HA | solMass yr-1 |  |
| 133 | GAL_LOG_SFR_HA_ERR | solMass yr-1 |  |
| 134 | GAL_SSFR_IN | None |  |
| 135 | GAL_SSFR_IN_ERR | None |  |
| 136 | GAL_SSFR_OUT | None |  |
| 137 | GAL_SSFR_OUT_ERR | None |  |
| 138 | R24 | arcsec |  |
| 139 | R24_ERR | arcsec |  |
| 140 | R25 | arcsec |  |
| 141 | R25_ERR | arcsec |  |
| 142 | R26 | arcsec |  |
| 143 | R26_ERR | arcsec |  |
| 144 | R_F25 | arcsec |  |
| 145 | R_F25_ERR | arcsec |  |
| 146 | R24V | arcsec |  |
| 147 | R24V_ERR | arcsec |  |
| 148 | R25V | arcsec |  |
| 149 | R25V_ERR | arcsec |  |
| 150 | R_F50 | arcsec |  |
| 151 | R_F50_ERR | arcsec |  |
| 152 | R_F75 | arcsec |  |
| 153 | R_F75_ERR | arcsec |  |
| 154 | M24 | mag |  |
| 155 | M24_ERR | mag |  |
| 156 | M25 | mag |  |
| 157 | M25_ERR | mag |  |
| 158 | M26 | mag |  |
| 159 | M26_ERR | mag |  |
| 160 | F_30R24 | cm-2 erg s-1 |  |
| 161 | F_30R24_ERR | cm-2 erg s-1 |  |
| 162 | F_R24 | cm-2 erg s-1 |  |
| 163 | F_R24_ERR | cm-2 erg s-1 |  |
| 164 | C30 | None |  |
| 165 | C30_ERR | None |  |
| 166 | PETRO_R | arcsec |  |
| 167 | PETRO_R_ERR | arcsec |  |
| 168 | PETRO_FLUX | cm-2 erg s-1 |  |
| 169 | PETRO_FLUX_ERR | cm-2 erg s-1 |  |
| 170 | PETRO_R50 | arcsec |  |
| 171 | PETRO_R50_ERR | arcsec |  |
| 172 | PETRO_R90 | arcsec |  |
| 173 | PETRO_R90_ERR | arcsec |  |
| 174 | PETRO_CON | None |  |
| 175 | PETRO_CON_ERR | None |  |
| 176 | PETRO_MAG | mag |  |
| 177 | PETRO_MAG_ERR | mag |  |
| 178 | HR16 | arcsec |  |
| 179 | HR16_ERR | arcsec |  |
| 180 | HR17 | arcsec |  |
| 181 | HR17_ERR | arcsec |  |
| 182 | HR_F25 | arcsec |  |
| 183 | HR_F25_ERR | arcsec |  |
| 184 | HR_F50 | arcsec |  |
| 185 | HR_F50_ERR | arcsec |  |
| 186 | HR_F75 | arcsec |  |
| 187 | HR_F75_ERR | arcsec |  |
| 188 | HM16 | mag |  |
| 189 | HM16_ERR | mag |  |
| 190 | HM17 | mag |  |
| 191 | HM17_ERR | mag |  |
| 192 | HF_30R24 | cm-2 erg s-1 |  |
| 193 | HF_30R24_ERR | cm-2 erg s-1 |  |
| 194 | HF_R24 | cm-2 erg s-1 |  |
| 195 | HF_R24_ERR | cm-2 erg s-1 |  |
| 196 | HC30 | None |  |
| 197 | HC30_ERR | None |  |
| 198 | HR_F95R24 | arcsec |  |
| 199 | HR_F95R24_ERR | arcsec |  |
| 200 | HF_TOT | cm-2 erg s-1 |  |
| 201 | HF_TOT_ERR | cm-2 erg s-1 |  |
| 202 | HPETRO_R | arcsec |  |
| 203 | HPETRO_R_ERR | arcsec |  |
| 204 | HPETRO_FLUX | cm-2 erg s-1 |  |
| 205 | HPETRO_FLUX_ERR | cm-2 erg s-1 |  |
| 206 | HPETRO_R50 | arcsec |  |
| 207 | HPETRO_R50_ERR | arcsec |  |
| 208 | HPETRO_R90 | arcsec |  |
| 209 | HPETRO_R90_ERR | arcsec |  |
| 210 | HPETRO_CON | None |  |
| 211 | HPETRO_CON_ERR | None |  |
| 212 | HPETRO_MAG | mag |  |
| 213 | HPETRO_MAG_ERR | mag |  |
| 214 | LOG_SFR_HA | solMass yr-1 |  |
| 215 | LOG_SFR_HA_ERR | solMass yr-1 |  |
| 216 | SSFR_IN | None |  |
| 217 | SSFR_IN_ERR | None |  |
| 218 | SSFR_OUT | None |  |
| 219 | SSFR_OUT_ERR | None |  |
| 220 | CONTSUB_FLAG | None |  |
| 221 | MERGER_FLAG | None |  |
| 222 | SCATLIGHT_FLAG | None |  |
| 223 | ASYMR_FLAG | None |  |
| 224 | ASYMHA_FLAG | None |  |
| 225 | OVERSTAR_FLAG | None |  |
| 226 | OVERGAL_FLAG | None |  |
| 227 | PARTIAL_FLAG | None |  |
| 228 | EDGEON_FLAG | None |  |
| 229 | COMMENT | None |  |


Yup, that's right, we are up to 230 columns!

### To generate skeleton table
```

infile = 'NRGs27-data-rfinn-2019-Sep-23.fits'
tab = fits.getdata(infile)
for i,c in enumerate(tab.columns): print('|',i,'|',tab.columns[i].name,'|',tab.columns[i].unit,'|  |')
```
