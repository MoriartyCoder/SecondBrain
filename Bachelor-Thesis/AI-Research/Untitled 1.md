Ja. Ich habe wissenschaftliche Veröffentlichungen gefunden, die sich als Zitierquellen eignen. Besonders hilfreich sind zwei Papers, die konkrete mathematische Modelle für das Rauschen von Infrarotkameras enthalten.

## 1. NETD – Gaussian Noise bei IR-Bildern

Villa, E., Arteaga-Marrero, N., & Ruiz-Alzola, J. (2020)

[Performance Assessment of Low-Cost Thermal Cameras for Medical Applications](https://doi.org/10.3390/s20051321?utm_source=chatgpt.com) 

Sensors, 20(5), 1321.

Sehr gut geeignet

Dieses Paper ist für die gewünschte Augmentierung besonders relevant.

In Abschnitt 2.3.1, Gleichung (1) modellieren die Autoren das Ausgangssignal eines IR-Sensorpixels als:

$Ri,j=Gi,j⋅Yi,j+Bi,j+ni,jR_{i,j}=G_{i,j}\cdot Y_{i,j}+B_{i,j}+n_{i,j}$

Dabei gilt:

- $Gi,jG_{i,j}$: Verstärkungsfaktor (Gain)
- $Yi,jY_{i,j}$: einfallende Strahlung
- $Bi,jB_{i,j}$: Sensoroffset (Bias)
- $ni,jn_{i,j}$: Pixelrauschen, das laut Paper einer Gaußverteilung folgt

Abschnitt 2.3.3, Gleichung (2) definiert anschließend NETD:

$NETD=VnΔTΔVs\mathrm{NETD}=V_n\frac{\Delta T}{\Delta V_s}$

NETD setzt die Rauschamplitude ins Verhältnis zur Temperaturabhängigkeit des Sensorsignals.

MDPI

+1

Damit kann dein Freund eine Augmentierung mit additivem Gaußrauschen begründen:

$I_{aug}(x,y)=Clip⁡(I(x,y)+N(0,σ2),0,255)I_{\mathrm{aug}}(x,y)= \operatorname{Clip}\left( I(x,y)+\mathcal N(0,\sigma^2),0,255 \right)$

Wichtige Einschränkung: Der zusätzliche Faktor α\alpha in seiner ursprünglichen Formel beschreibt eine Intensitäts- bzw. Kontrastskalierung. Das ist nicht dasselbe wie NETD und sollte daher als separate Augmentierung behandelt werden.

Wenn die Bilder echte Temperaturwerte enthalten, kann man die Rauschstandardabweichung in Kelvin direkt an eine angenommene NETD koppeln. Bei 8-Bit-Bildern muss NETD dagegen erst anhand der Temperatur-zu-Pixelwert-Abbildung umgerechnet werden.

## 2. Common-Mode-Noise – korrelierte Sensorstörungen

Tian, J., Jin, L., & Chang, J. (2026)

[A Digital Twin-Inspired Correction Method for Infrared Detectors](https://doi.org/10.3390/photonics13040396?utm_source=chatgpt.com) 

Photonics, 13(4), 396.

Dieses Paper behandelt explizit Common-Mode-Störungen in Infrarotdetektoren.

In Abschnitt 2, Gleichung (8) wird das zeilenbezogene Rauschen als Kombination aus statischem Offset und zeitabhängiger Common-Mode-Störung dargestellt:

$R_{row}(x,y,t)=br(y)+kr(y)c(t)R_{\mathrm{row}}(x,y,t)=b_r(y)+k_r(y)c(t)$

Dabei ist br(y)b_r(y) der statische Zeilenoffset, c(t)c(t) eine gemeinsame, zeitabhängige Störung und kr(y)k_r(y) die Empfindlichkeit der jeweiligen Zeile gegenüber dieser Störung.

Die Autoren begründen dies unter anderem mit gemeinsam genutzten Ausleseschaltungen und zeitlich korrelierten Schwankungen.

MDPI

+1

Für die Augmentierung könnte man ein entsprechendes Muster erzeugen und zum Bild addieren. Anders als beim unabhängigen Gaußrauschen wird dabei nicht für jeden Pixel eine unabhängige Störung gezogen.

## 3. Noch ein besonders passendes Paper für die eigentliche Augmentierung

Lee, S., & Kim, S. (2025)

[DDR-Net: Dual-Stream for Degraded Infrared Image Restoration Network](https://doi.org/10.1109/ACCESS.2025.3640134?utm_source=chatgpt.com) 

IEEE Access, 13, 206531–206546.

Das ist vermutlich die beste einzelne Quelle für ein praktisches Augmentierungsverfahren.

In Abschnitt III werden synthetische Störungen in IR-Bilder eingebracht. Die Autoren modellieren eine Kombination aus Gaußrauschen, Streifenrauschen und niederfrequenten räumlichen Störungen.

In Gleichungen (1)–(5) wird unter anderem dieses Modell verwendet:

Idegraded=Iclean+NtotalI_{\mathrm{degraded}}=I_{\mathrm{clean}}+N_{\mathrm{total}}

Ntotal(x,y)=Ng(x,y)+Ns(x,y)+Nl,f(x,y)N_{\mathrm{total}}(x,y)=N_g(x,y)+N_s(x,y)+N_{l,f}(x,y)

Ns(x,y)=Nr(y)+Nc(x)N_s(x,y)=N_r(y)+N_c(x)

Die Zeilen- und Spaltenrauschwerte werden dabei aus Gaußverteilungen gezogen. Das Paper verwendet dieses Modell tatsächlich zur Erzeugung degradierter IR-Trainingsbilder und untersucht die Ähnlichkeit zum realen Sensorrauschen.

DOI

+1D

Das ist besonders nützlich, um die mathematische Form einer synthetischen Rauschaugmentation zu begründen. Allerdings sollte Streifenrauschen nicht pauschal mit Common-Mode-Noise gleichgesetzt werden.

## 4. Vorschlag für ein kombiniertes Augmentierungsmodell

Aus den beschriebenen Rauschkomponenten lässt sich beispielsweise folgendes eigenes Modell ableiten:

Iaug(x,y,t)=Clip⁡(αI(x,y,t)+ϵp(x,y,t)+ϵr(y)+ϵc(x)+kr(y)c(t),  0,  255)\boxed{ \begin{aligned} I_{\mathrm{aug}}(x,y,t)=\operatorname{Clip}\big(& \alpha I(x,y,t)\\ &+\epsilon_p(x,y,t)\\ &+\epsilon_r(y)+\epsilon_c(x)\\ &+k_r(y)c(t),\;0,\;255\big) \end{aligned} }

Dabei steht ϵp\epsilon_p für unabhängiges Pixelrauschen, ϵr\epsilon_r und ϵc\epsilon_c für Zeilen- und Spaltenoffsets und kr(y)c(t)k_r(y)c(t) für die zeitabhängige Common-Mode-Komponente.

Das ist eine aus den Papers abgeleitete Modellkombination, keine Gleichung, die dort exakt so veröffentlicht wurde.

Ein wichtiger methodischer Punkt: Ist das Ausgangsbild bereits verrauscht, addiert sich die Rauschvarianz. Die zusätzliche Rauschstärke muss deshalb entsprechend gewählt werden, wenn eine bestimmte Ziel-NETD simuliert werden soll.

## Meine Empfehlung

Für eine wissenschaftliche Arbeit würde ich die Quellen wie folgt verwenden:

Villa et al. (2020) für die physikalische NETD-Definition und das gaußförmig modellierte Pixelrauschen; Tian et al. (2026) für die explizite Common-Mode-Modellierung; und Lee & Kim (2025) als Beleg für die praktische Erzeugung synthetischer Rauschmuster auf IR-Bildern.

Damit hat dein Freund nicht nur zwei zitierfähige Grundlagen, sondern auch eine konkrete wissenschaftliche Referenz für den Augmentierungsschritt.

If you want, I can:

- Erkläre die Unterschiede zwischen NETD und Common-Mode-Noise in der Bildaugmentierung
    
- Formuliere eine konkrete Augmentierungsfunktion basierend auf den Rauschmodellen
    
- Schlage ein Validierungsverfahren vor, um synthetisches Rauschen im IR-Bild zu bewerten