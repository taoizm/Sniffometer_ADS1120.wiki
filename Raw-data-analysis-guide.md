## Schematic of pre-amplifier

![sch](https://user-images.githubusercontent.com/13832818/193226220-9c50c4fb-9c93-4d55-86e3-5d088c21a424.png)

## From 16-bit code to thermistor resistance

$$V_{AIN0} = \frac{R_T}{R_0+R_T} \cdot V_{REF}$$

$$V_{AIN1} = \frac{R_2}{R_1+R_2} \cdot V_{REF}$$

$$V_{AIN0} - V_{AIN1} = \frac{Code}{2^{15}} \cdot \frac{V_{REF}}{Gain}$$

$$R_T =  \frac{R_0 \cdot A}{1-A}$$

$$A = \frac{Code}{2^{15} \cdot Gain} + \frac{R_2}{R_1+R_2}$$

Given that $R_1 = R_2$ and $Gain = 4$,

$$R_T = \frac{R_0 \cdot (2^{16}+Code)}{2^{16}-Code}$$

## From thermistor resistance to temperature

$$R_T = R_{REF} \cdot \exp\left(B \cdot \left(\frac{1}{T}-\frac{1}{T_0}\right)\right)$$ 

$$T = \dfrac{1}{\dfrac{1}{B} \cdot \ln\left(\dfrac{R_T}{R_{REF}}\right) + \dfrac{1}{T_0}}$$

