## Schematic of pre-amplifier

![sch](https://user-images.githubusercontent.com/13832818/193226220-9c50c4fb-9c93-4d55-86e3-5d088c21a424.png)

## From 16-bit code to thermistor resistance

Input voltage at input AIN0 and AIN1 is expressed as
$V_{AIN0} = \frac{R_T}{R_0+R_T} \cdot V_{REF}$ and
$V_{AIN1} = \frac{R_2}{R_1+R_2} \cdot V_{REF}$, respectively.

The ADC converts the input voltage difference into corresponding digital code as

$$V_{AIN0} - V_{AIN1} = \frac{Code}{2^{15}} \cdot \frac{V_{REF}}{Gain}$$

Solving this equation for $R_T$ yields the relationship between thermistor resistance and ADC code. Given that $R_1 = R_2$ and $Gain = 4$,

$$R_T = \frac{R_0 \cdot (2^{16}+Code)}{2^{16}-Code}$$

## From thermistor resistance to temperature

From the Steinhart-Hart equation with $a=\frac{1}{T_0}-\frac{1}{B}\ln{R_0}$, $b=\frac{1}{B}$ and $c=0$,

$$\frac{1}{T} = \frac{1}{T_0}+\frac{1}{B} \cdot ln\left(\frac{R_T}{R_0}\right)$$

Solving for $R$ yields

$$R_T = R_0 \cdot \exp\left(B \cdot \left(\frac{1}{T}-\frac{1}{T_0}\right)\right)$$

This can be solved for the temperature $T$ as

$$T = \dfrac{1}{\dfrac{1}{B} \cdot \ln\left(\dfrac{R_T}{R_0}\right) + \dfrac{1}{T_0}}$$

