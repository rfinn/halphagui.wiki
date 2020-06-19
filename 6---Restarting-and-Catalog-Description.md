# Output Catalog and Restarting
The program will save a file that is named according to the prefix you chose, the username of your account, and the date.  For example:
```
NRGs27-data-rfinn-2019-Sep-24.fits
```
If you restart the program (on the same date for now), halphamain.py will read in this file, and you can continue working on galaxies.

If the file doesn't exist in the working directory, halphamain.py will create a new file, and you can start populating the rows as you analyze each galaxy.

# Contents of Output Fits File for Virgo Filaments
The output catalog contains quite a large amount of information on each galaxy.  I'm sure we will pare down this list eventually...  The current columns are listed below.

WARNING: don't hold your breath while reading this list!

| Column | Name | Unit | Description |
|------|------|------|---------|
| 0 | VFID | None | ID from Virgo Filament catalog   |
| 1 | RA | deg | RA from VF catalog   |
| 2 | DEC | deg | DEC from VF catalog   |
| 3 | vr | km / s | recession velocity from VF catalog   |
| 4 | radius | arcsec | radius from VF catalog   |
| 5 | HAflag | None | Halpha flag   |
| 6 | REDSHIFT | None | redshift   |
| 7 | ZDIST | None | redshift   |
| 8 | GAL_RA | deg | R-band center RA from galfit   |
| 9 | GAL_DEC | deg | R-band center DEC from galfit   |
| 10 | GAL_HRA | deg | HA center RA from galfit   |
| 11 | GAL_HDEC | deg | HA center DEC from galfit   |
| 12 | ELLIP_RA | deg | R-band center RA from photutil centroid   |
| 13 | ELLIP_DEC | deg | R-band center DEC from photutil centroid   |
| 14 | HA_FLAG | None | shows HA emission   |
| 15 | FILT_COR | None | max filt trans/trans at gal z   |
| 16 | BBOX | None | location of galaxy cutout in mosaic   |
| 17 | FILTER_RATIO | None | R/Ha ratio used in cont subtraction   |
| 18 | GAL_XC | pix | R-band center from galfit (pix)   |
| 19 | GAL_XC_ERR | pix | err in R-band center from galfit (pix)   |
| 20 | GAL_YC | pix | R-band center from galfit (pix)   |
| 21 | GAL_YC_ERR | pix | err in R-band center from galfit (pix)   |
| 22 | GAL_MAG | mag | R-band mag from galfit   |
| 23 | GAL_MAG_ERR | mag | err in R-band mag from galfit   |
| 24 | GAL_RE | pix | R-band effective radius from galfit   |
| 25 | GAL_RE_ERR | pix | err in R-band effective radius from galfit   |
| 26 | GAL_N | None | R-band sersic index from galfit   |
| 27 | GAL_N_ERR | None | err in R-band sersic index from galfit   |
| 28 | GAL_BA | deg | R-band axis ratio from galfit   |
| 29 | GAL_BA_ERR | deg | err in R-band axis ratio from galfit   |
| 30 | GAL_PA | None | R-band position angle from galfit   |
| 31 | GAL_PA_ERR | None | err in R-band position angle from galfit   |
| 32 | GAL_SKY | adu | sky from galfit   |
| 33 | GAL_CHISQ | None | chisq of galfit sersic model   |
| 34 | GAL_2SERSIC | None | galfit R-band 2comp fit   |
| 35 | GAL_2SERSIC_ERR | None | galfit R-band 2comp fit errors   |
| 36 | GAL_2SERSIC_ERROR | None | galfit R-band 2comp fit num err flag   |
| 37 | GAL_2SERSIC_CHISQ | None | galfit R-band 2comp chi sq   |
| 38 | GAL_SERSASYM | None | galfit R-band 1comp sersic w/asymmetry   |
| 39 | GAL_SERSASYM_ERR | None | None   |
| 40 | GAL_SERSASYM_ERROR | None | galfit R-band 1comp sersic w/asymmetry num err flag   |
| 41 | GAL_SERSASYM_CHISQ | None | galfit R-band 1comp sersic w/asymmetry chi sq   |
| 42 | GAL_SERSASYM_RA | deg | RA from galfit R-band 1comp sersic w/asymmetry   |
| 43 | GAL_SERSASYM_DEC | deg | DEC from galfit R-band 1comp sersic w/asymmetry   |
| 44 | GAL_HXC | pix | HA center from galfit (pix)   |
| 45 | GAL_HXC_ERR | pix | err in HA center from galfit (pix)   |
| 46 | GAL_HYC | pix | HA center from galfit (pix)   |
| 47 | GAL_HYC_ERR | pix | err in HA center from galfit (pix)   |
| 48 | GAL_HMAG | mag | HA mag from galfit   |
| 49 | GAL_HMAG_ERR | mag | err in HA mag from galfit   |
| 50 | GAL_HRE | pix | HA effective radius from galfit   |
| 51 | GAL_HRE_ERR | pix | err in HA effective radius from galfit   |
| 52 | GAL_HN | None | HA sersic index from galfit   |
| 53 | GAL_HN_ERR | None | err in HA sersic index from galfit   |
| 54 | GAL_HBA | deg | HA axis ratio from galfit   |
| 55 | GAL_HBA_ERR | deg | err in HA axis ratio from galfit   |
| 56 | GAL_HPA | None | HA position angle from galfit   |
| 57 | GAL_HPA_ERR | None | err in HA position angle from galfit   |
| 58 | GAL_HSKY | None | galfit HA sky   |
| 59 | GAL_HCHISQ | None | galfit chisq of HA model   |
| 60 | GAL_H2SERSIC | None | galfit HA 2-comp fit   |
| 61 | GAL_H2SERSIC_ERR | None | None   |
| 62 | GAL_H2SERSIC_ERROR | None | galfit HA 2-comp num error code   |
| 63 | GAL_H2SERSIC_CHISQ | None | galfit HA 2-comp chisq   |
| 64 | GAL_HSERSASYM | None | galfit HA model w/asym   |
| 65 | GAL_HSERSASYM_ERR | None | None   |
| 66 | GAL_HSERSASYM_ERROR | None | galfit HA asym num error code   |
| 67 | GAL_HSERSASYM_CHISQ | None | galfit HA asym chisq   |
| 68 | GAL_HSERSASYM_RA | deg | None   |
| 69 | GAL_HSERSASYM_DEC | deg | None   |
| 70 | ELLIP_XCENTROID | pix | xcentroid from ellipse   |
| 71 | ELLIP_YCENTROID | pix | ycentroid from ellipse   |
| 72 | ELLIP_EPS | None | axis ratio from ellipse   |
| 73 | ELLIP_THETA | deg | position angle from ellipse   |
| 74 | ELLIP_GINI | None | gini coeff from ellipse   |
| 75 | ELLIP_GINI2 | None | gini coeff method 2   |
| 76 | ELLIP_AREA | None | area from ellipse   |
| 77 | ELLIP_SUM | erg / (cm2 s) | total flux from ellipse   |
| 78 | ELLIP_SUM_MAG | mag | mag from ellipse   |
| 79 | ELLIP_ASYM | None | asym from ellipse   |
| 80 | ELLIP_ASYM_ERR | None | None   |
| 81 | ELLIP_HSUM | erg / (cm2 s) | HA flux from ellipse   |
| 82 | ELLIP_HSUM_MAG | mag | HA mag from ellipse   |
| 83 | ELLIP_HASYM | None | HA asymmetry from ellipse   |
| 84 | ELLIP_HASYM_ERR | None | None   |
| 85 | GAL_R24 | arcsec | galfit isophotal radius at 24mag/sqarc AB   |
| 86 | GAL_R24_ERR | arcsec | None   |
| 87 | GAL_R25 | arcsec | galfit isophotal radius at 25mag/sqarc AB   |
| 88 | GAL_R25_ERR | arcsec | None   |
| 89 | GAL_R26 | arcsec | galfit isophotal radius at 26mag/sqarc AB   |
| 90 | GAL_R26_ERR | arcsec | None   |
| 91 | GAL_R_F25 | arcsec | galfit radius that encloses 25% of total flux   |
| 92 | GAL_R_F25_ERR | arcsec | None   |
| 93 | GAL_R24V | arcsec | galfit isophotal radius at 24mag/sqarc Vega   |
| 94 | GAL_R24V_ERR | arcsec | None   |
| 95 | GAL_R25V | arcsec | galfit isophotal radius at 24mag/sqarc Vega   |
| 96 | GAL_R25V_ERR | arcsec | None   |
| 97 | GAL_R_F50 | arcsec | galfit radius that encloses 50% of total flux   |
| 98 | GAL_R_F50_ERR | arcsec | None   |
| 99 | GAL_R_F75 | arcsec | galfit radius that encloses 75% of total flux   |
| 100 | GAL_R_F75_ERR | arcsec | None   |
| 101 | GAL_M24 | mag | galfit isophotal mag within R24   |
| 102 | GAL_M24_ERR | mag | None   |
| 103 | GAL_M25 | mag | galfit isophotal mag within R25   |
| 104 | GAL_M25_ERR | mag | None   |
| 105 | GAL_M26 | mag | galfit isophotal mag within R26   |
| 106 | GAL_M26_ERR | mag | None   |
| 107 | GAL_F_30R24 | erg / (cm2 s) | galfit flux within 30% of R24   |
| 108 | GAL_F_30R24_ERR | erg / (cm2 s) | None   |
| 109 | GAL_F_R24 | erg / (cm2 s) | galfit flux within R24   |
| 110 | GAL_F_R24_ERR | erg / (cm2 s) | None   |
| 111 | GAL_C30 | None | galfit C30 = flux w/in 0.3 r24 / flux w/in r24   |
| 112 | GAL_C30_ERR | None | None   |
| 113 | GAL_PETRO_R | arcsec | galfit petrosian radius: where sb is 0.2 times mean sb   |
| 114 | GAL_PETRO_R_ERR | arcsec | None   |
| 115 | GAL_PETRO_FLUX | erg / (cm2 s) | galfit flux enclosed within 2xpetro radius   |
| 116 | GAL_PETRO_FLUX_ERR | erg / (cm2 s) | None   |
| 117 | GAL_PETRO_R50 | arcsec | galfit radius enclosing 50% of petrosian flux   |
| 118 | GAL_PETRO_R50_ERR | arcsec | None   |
| 119 | GAL_PETRO_R90 | arcsec | galfit radius enclosing 90% of petrosian flux   |
| 120 | GAL_PETRO_R90_ERR | arcsec | None   |
| 121 | GAL_PETRO_CON | None | galfit 90% petro radius / 50% petro radius   |
| 122 | GAL_PETRO_CON_ERR | None | None   |
| 123 | GAL_PETRO_MAG | mag | galfit magnitude of petrosian flux   |
| 124 | GAL_PETRO_MAG_ERR | mag | None   |
| 125 | GAL_HR16 | arcsec | galfit HA isophotal radius at 16erg/s/cm^2   |
| 126 | GAL_HR16_ERR | arcsec | None   |
| 127 | GAL_HR17 | arcsec | galfit HA isophotal radius at 17erg/s/cm^2   |
| 128 | GAL_HR17_ERR | arcsec | None   |
| 129 | GAL_HR_F25 | arcsec | galfit HA radius that encloses 25% of total flux   |
| 130 | GAL_HR_F25_ERR | arcsec | None   |
| 131 | GAL_HR_F50 | arcsec | galfit HA radius that encloses 50% of total flux   |
| 132 | GAL_HR_F50_ERR | arcsec | None   |
| 133 | GAL_HR_F75 | arcsec | galfit HA radius that encloses 75% of total flux   |
| 134 | GAL_HR_F75_ERR | arcsec | None   |
| 135 | GAL_HM16 | mag | galfit HA isophotal radius at 16erg/s/cm^s   |
| 136 | GAL_HM16_ERR | mag | None   |
| 137 | GAL_HM17 | mag | galfit HA isophotal radius at 17erg/s/cm^2   |
| 138 | GAL_HM17_ERR | mag | None   |
| 139 | GAL_HF_30R24 | erg / (cm2 s) | galfit HA flux within 30% of R-band R24   |
| 140 | GAL_HF_30R24_ERR | erg / (cm2 s) | None   |
| 141 | GAL_HF_R24 | erg / (cm2 s) | galfit HA flux within R-band R24   |
| 142 | GAL_HF_R24_ERR | erg / (cm2 s) | None   |
| 143 | GAL_HC30 | None | galfit HA C30 = flux w/in 0.3 R-band r24 / flux w/in R-band r24   |
| 144 | GAL_HC30_ERR | None | None   |
| 145 | GAL_HR_F95R24 | arcsec | galfit HA flux within 30% of R-band R24   |
| 146 | GAL_HR_F95R24_ERR | arcsec | None   |
| 147 | GAL_HF_TOT | erg / (cm2 s) | galfit HA total flux   |
| 148 | GAL_HF_TOT_ERR | erg / (cm2 s) | None   |
| 149 | GAL_HPETRO_R | arcsec | galfit petrosian radius: where sb is 0.2 times mean sb   |
| 150 | GAL_HPETRO_R_ERR | arcsec | None   |
| 151 | GAL_HPETRO_FLUX | erg / (cm2 s) | galfit flux enclosed within 2xpetro radius   |
| 152 | GAL_HPETRO_FLUX_ERR | erg / (cm2 s) | None   |
| 153 | GAL_HPETRO_R50 | arcsec | galfit radius enclosing 50% of petrosian flux   |
| 154 | GAL_HPETRO_R50_ERR | arcsec | None   |
| 155 | GAL_HPETRO_R90 | arcsec | galfit radius enclosing 90% of petrosian flux   |
| 156 | GAL_HPETRO_R90_ERR | arcsec | None   |
| 157 | GAL_HPETRO_CON | None | galfit 90% petro radius / 50% petro radius   |
| 158 | GAL_HPETRO_CON_ERR | None | None   |
| 159 | GAL_HPETRO_MAG | mag | galfit magnitude of petrosian flux   |
| 160 | GAL_HPETRO_MAG_ERR | mag | None   |
| 161 | GAL_LOG_SFR_HA | solMass / yr | log10 of HA SFR in Msun/yr   |
| 162 | GAL_LOG_SFR_HA_ERR | solMass / yr | error in log10 of HA SFR in Msun/yr   |
| 163 | GAL_SSFR_IN | None | F(HA)/F(r) within 0.3 R24   |
| 164 | GAL_SSFR_IN_ERR | None | None   |
| 165 | GAL_SSFR_OUT | None | F(HA)/F(r) within 0.3 R24   |
| 166 | GAL_SSFR_OUT_ERR | None | None   |
| 167 | R24 | arcsec | ellipse isophotal radius at 24mag/sqarc AB   |
| 168 | R24_ERR | arcsec | None   |
| 169 | R25 | arcsec | ellipse isophotal radius at 25mag/sqarc AB   |
| 170 | R25_ERR | arcsec | None   |
| 171 | R26 | arcsec | ellipse isophotal radius at 26mag/sqarc AB   |
| 172 | R26_ERR | arcsec | None   |
| 173 | R_F25 | arcsec | ellipse radius that encloses 25% of total flux   |
| 174 | R_F25_ERR | arcsec | None   |
| 175 | R24V | arcsec | ellipse isophotal radius at 24mag/sqarc Vega   |
| 176 | R24V_ERR | arcsec | None   |
| 177 | R25V | arcsec | ellipse isophotal radius at 24mag/sqarc Vega   |
| 178 | R25V_ERR | arcsec | None   |
| 179 | R_F50 | arcsec | ellipse radius that encloses 50% of total flux   |
| 180 | R_F50_ERR | arcsec | None   |
| 181 | R_F75 | arcsec | ellipse radius that encloses 75% of total flux   |
| 182 | R_F75_ERR | arcsec | None   |
| 183 | M24 | mag | ellipse isophotal mag within R24   |
| 184 | M24_ERR | mag | None   |
| 185 | M25 | mag | ellipse isophotal mag within R25   |
| 186 | M25_ERR | mag | None   |
| 187 | M26 | mag | ellipse isophotal mag within R26   |
| 188 | M26_ERR | mag | None   |
| 189 | F_30R24 | erg / (cm2 s) | ellipse flux within 30% of R24   |
| 190 | F_30R24_ERR | erg / (cm2 s) | None   |
| 191 | F_R24 | erg / (cm2 s) | ellipse flux within R24   |
| 192 | F_R24_ERR | erg / (cm2 s) | None   |
| 193 | C30 | None | ellipse C30 = flux w/in 0.3 r24 / flux w/in r24   |
| 194 | C30_ERR | None | None   |
| 195 | PETRO_R | arcsec | ellipse petrosian radius: where sb is 0.2 times mean sb   |
| 196 | PETRO_R_ERR | arcsec | None   |
| 197 | PETRO_FLUX | erg / (cm2 s) | ellipse flux enclosed within 2xpetro radius   |
| 198 | PETRO_FLUX_ERR | erg / (cm2 s) | None   |
| 199 | PETRO_R50 | arcsec | ellipse radius enclosing 50% of petrosian flux   |
| 200 | PETRO_R50_ERR | arcsec | None   |
| 201 | PETRO_R90 | arcsec | ellipse radius enclosing 90% of petrosian flux   |
| 202 | PETRO_R90_ERR | arcsec | None   |
| 203 | PETRO_CON | None | ellipse 90% petro radius / 50% petro radius   |
| 204 | PETRO_CON_ERR | None | None   |
| 205 | PETRO_MAG | mag | ellipse magnitude of petrosian flux   |
| 206 | PETRO_MAG_ERR | mag | None   |
| 207 | HR16 | arcsec | ellipse HA isophotal radius at 16erg/s/cm^2   |
| 208 | HR16_ERR | arcsec | None   |
| 209 | HR17 | arcsec | ellipse HA isophotal radius at 17erg/s/cm^2   |
| 210 | HR17_ERR | arcsec | None   |
| 211 | HR_F25 | arcsec | ellipse HA radius that encloses 25% of total flux   |
| 212 | HR_F25_ERR | arcsec | None   |
| 213 | HR_F50 | arcsec | ellipse HA radius that encloses 50% of total flux   |
| 214 | HR_F50_ERR | arcsec | None   |
| 215 | HR_F75 | arcsec | ellipse HA radius that encloses 75% of total flux   |
| 216 | HR_F75_ERR | arcsec | None   |
| 217 | HM16 | mag | ellipse HA isophotal radius at 16erg/s/cm^s   |
| 218 | HM16_ERR | mag | None   |
| 219 | HM17 | mag | ellipse HA isophotal radius at 17erg/s/cm^2   |
| 220 | HM17_ERR | mag | None   |
| 221 | HF_30R24 | erg / (cm2 s) | ellipse HA flux within 30% of R-band R24   |
| 222 | HF_30R24_ERR | erg / (cm2 s) | None   |
| 223 | HF_R24 | erg / (cm2 s) | ellipse HA flux within R-band R24   |
| 224 | HF_R24_ERR | erg / (cm2 s) | None   |
| 225 | HC30 | None | ellipse HA C30 = flux w/in 0.3 R-band r24 / flux w/in R-band r24   |
| 226 | HC30_ERR | None | None   |
| 227 | HR_F95R24 | arcsec | ellipse HA flux within 30% of R-band R24   |
| 228 | HR_F95R24_ERR | arcsec | None   |
| 229 | HF_TOT | erg / (cm2 s) | ellipse HA total flux   |
| 230 | HF_TOT_ERR | erg / (cm2 s) | None   |
| 231 | HPETRO_R | arcsec | ellipse petrosian radius: where sb is 0.2 times mean sb   |
| 232 | HPETRO_R_ERR | arcsec | None   |
| 233 | HPETRO_FLUX | erg / (cm2 s) | ellipse flux enclosed within 2xpetro radius   |
| 234 | HPETRO_FLUX_ERR | erg / (cm2 s) | None   |
| 235 | HPETRO_R50 | arcsec | ellipse radius enclosing 50% of petrosian flux   |
| 236 | HPETRO_R50_ERR | arcsec | None   |
| 237 | HPETRO_R90 | arcsec | ellipse radius enclosing 90% of petrosian flux   |
| 238 | HPETRO_R90_ERR | arcsec | None   |
| 239 | HPETRO_CON | None | ellipse 90% petro radius / 50% petro radius   |
| 240 | HPETRO_CON_ERR | None | None   |
| 241 | HPETRO_MAG | mag | ellipse magnitude of petrosian flux   |
| 242 | HPETRO_MAG_ERR | mag | None   |
| 243 | LOG_SFR_HA | solMass / yr | log10 of HA SFR in Msun/yr   |
| 244 | LOG_SFR_HA_ERR | solMass / yr | None   |
| 245 | SSFR_IN | None | F(HA)/F(r) within 0.3 R24   |
| 246 | SSFR_IN_ERR | None | None   |
| 247 | SSFR_OUT | None | F(HA)/F(R) outside 0.3R24   |
| 248 | SSFR_OUT_ERR | None | None   |
| 249 | CONTSUB_FLAG | None | Cont Sub Prob   |
| 250 | MERGER_FLAG | None | merger/tidal   |
| 251 | SCATLIGHT_FLAG | None | scattered light   |
| 252 | ASYMR_FLAG | None | asymmetric R-band   |
| 253 | ASYMHA_FLAG | None | asymmetric Ha   |
| 254 | OVERSTAR_FLAG | None | foreground star   |
| 255 | OVERGAL_FLAG | None | foreground gal   |
| 256 | PARTIAL_FLAG | None | galaxy is edge-on   |
| 257 | EDGEON_FLAG | None | galaxy is only partially covered by mosaic   |
| 258 | NUC_HA | None | nuclear ha emission   |
| 259 | COMMENT | None | None   |


Yup, that's right, we are up to 260 columns!

### To generate HTML table for this page
```
infile = '/home/rfinn/research/Virgo/gui-test2/test1-data-rfinn-2020-Jun-19.fits'
tab = Table.read(infile)
for i,c in enumerate(tab.columns): 
    print('|',i,'|',tab.columns[i].name,'|',tab.columns[i].unit,'|',tab.columns[i].description,'  |')
    if i%20 == 0:
        time.sleep(.5)

```
the sleep command is there to avoid an io error that arises from sending too many print commands.