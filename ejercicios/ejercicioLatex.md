
# Modelado matemático y balance energético

Para dimensionar correctamente la etapa de alimentación y verificar en laboratorio que el nodo supera el año de
autonomía sin mantenimiento, es necesario formular las relaciones analíticas que gobiernan su consumo eléctrico, la
estabilidad de la tensión regulada, el alcance radioeléctrico y el procesado de las medidas ambientales.

## Carga eléctrica consumida por ciclo de operación

Dado que el microcontrolador alterna periódicamente entre los estados de *Deep Sleep*, lectura de sensores por bus
I$^2$C y transmisión RF durante un periodo total $T = 3600$ s, la carga eléctrica acumulada en cada ciclo se obtiene
integrando la corriente instantánea $i(t)$ y discretizándola según los tres modos del perfil de consumo:

$$
Q_{ciclo} = \int_0^T i(t) dt = \sum_{k=1}^3 I_k \Delta t_k 
$$ {#eq-carga}

donde $I_k$ representa la corriente media y $\Delta t_k$ el tiempo activo de cada estado operativo ($15 \mu \text{A}$  durante 3590 s, 12 mA
durante 2 s y 120 mA durante 8 s).

## Transitorio de estabilización en el regulador LDO

Al despertar del modo Deep Sleep para activar el transceptor RF, el condensador de desacoplo $C_{dec}$ situado a la salida
del regulador LDO responde exponencialmente hasta estabilizar la línea de alimentación en $V_{CC}$ = 3,3 V (sin exceder
nunca el límite absoluto de 3,6 V):

$$ 
v_{C}(t) = V_{CC}(1- e^{-{\frac{t} {R_{LDO} C_{dec}}}}) + V_0 e^{-\frac{t} {R_{LDO} C_{dec}}}
$$ {#eq-transitorio}

siendo $V_0$ la tensión inicial previa al pulso de corriente y $R_{LDO}$ la resistencia equivalente de salida del regulador.

## Balance de enlace radioeléctrico en exteriores

La potencia recibida $P_{rx}$ en la estación base tras propagarse la trama de telemetría en espacio libre a una distancia $d$
y frecuencia portadora $f$ viene determinada por la expresión logarítmica de Friis:

$$
P_{rx} = P_{tx} + G_{tx} + G_{rx} - 20 \log_{10}(\frac{4 \pi d f}{c}) - L_{ext}
$$ {#eq-friis}

donde $P_{tx}$ es la potencia emitida por el módulo inalámbrico, $G_{tx}$ y $G_{rx}$ son las ganancias de antena, $c$ es la velocidad
de la luz en el vacío y $L_{ext}$ agrupa las pérdidas adicionales por atenuación ambiental en exteriores.

## Cálculo del punto de rocío a partir del sensor digital

A partir de la temperatura ambiente $T_{amb}$ (en ºC) y la humedad relativa $HR$ (en %) adquiridas por el sensor digital, el firmware estima la temperatura del punto de rocío $T_d$ mediante la aproximación logarítmica de Magnus-Tetens ($\alpha$ = 17,62 y $\beta$ = 243,12 ºC):

$$
T_d = \frac{\beta [\ln(\frac{HR} {100}) + \frac{\alpha T_{amb}} {\beta + T_{amb}}]}{\alpha - [\ln(\frac{HR} {100}) + \frac{\alpha T_{amb}} {\beta + T_{amb}}]}
$$ {#eq-rocio}

## Criterio de autonomía mínima de la batería LiPo

Finalmente, considerando una batería LiPo de capacidad nominal $C_{bat}$ (en mAh), una profundidad de descarga segura DoD, el rendimiento energético $\eta_{LDO}$ y la corriente media horaria $I_{media} = Q_{ciclo}/T$, el tiempo de operación autónoma sin aporte solar debe cumplir:

$$
A_{dias} = \frac{C_{bat} \eta_{LDO} DoD}{24 I_{media}} \geq 365
$$ {#eq-autonomia}