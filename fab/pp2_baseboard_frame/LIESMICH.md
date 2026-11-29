<table><tr><td><img src="/images/96_RCC5V_Logo.png"></img></td><td>
Letzte &Auml;nderung: 14.10.2026 <a name="up"></a><br>   
<h1>Rahmenteile</h1><h3>3D-Druck-Teile zum Bau von N-Spur-Modul-Rahmen</h3>
<a href="#TableOfContents">==> Inhaltsverzeichnis</a>&nbsp; &nbsp; &nbsp;  &nbsp; 
<a href="README.md">==> English version</a>
</td></tr></table>   

<a name="x10"></a>   

# 🛠️ Worum geht es?

Die in diesem Repository vorgestellten **N-Spur-Module** sind in der Regel **25 cm breit** und **25 bis 100 cm lang**. Die dafür benötigten Rahmen werden üblicherweise aus Sperrholz gefertigt. Alternativ können die Rahmenteile auch im **3D-Druck** hergestellt werden.

Damit die Rahmenteile auf gängigen 3D-Druckern gefertigt werden können, wird der Rahmen in einzelne Abschnitte mit einer maximalen Länge von **26 cm** unterteilt.

Dieses Verzeichnis enthält detaillierte Informationen zu den einzelnen Rahmenteilen sowie die zugehörigen **FreeCAD-Zeichnungen**.

## 📐 Übersicht der Rahmenteile

Die folgende Abbildung zeigt die Anordnung und Lage der einzelnen Rahmenteile.

![Übersicht über Rahmenteile](/images/300_3D_frameparts2_overview.png "Übersicht über Rahmenteile")

*Abbildung 1: Übersicht über die Rahmenteile eines 750 mm langen Moduls*

<a name="TableOfContents"></a>   

Es gibt   
1. [Seitenteile ("West", "Ost" bzw. single und double-track)](#x10)   
2. [Frontrahmen (im Süden - "West", "Süd", "Ost")](#x20)   
3. [Rückseitiger Rahmen (im Norden - "West", "Süd", "Ost")](#x30)   
4. [Querstreben](#x40)   
5. [Distanzplättchen](#x50)   

Einen Spezialfall stellen 25 cm lange Module dar. Diese bestehen aus einem **230 mm** langen Süd- und Nordteil sowie den beiden Seitenteilen.


<a name="x10"></a>   

# 1. Seitenteile
Seitliche Rahmenteile ("Seitenteile") bestehen aus dem Basisteil und dem Aufsatz für das Gleis (im Bild blau markiert):   
![Seitlicher Rahmenteil](/images/300_frame_side_1-rail.png "Seitlicher Rahmenteil")   
_Bild 2: Seitlicher Rahmenteil mit einem Gleis in der Mitte_   

Die Maße zeigt das folgende Bild:   
![Maße seitlicher Rahmenteil](/images/300_frame_side_dim_1-rail.png "Maße seitlicher Rahmenteil")   
_Bild 3: Maße des seitlichen Rahmenteils mit einem Gleis in der Mitte_   

_**Dateinamen**_:   
* `frame_side_single-track_261013.FCStd` ... Eingleisiger Seitenteil mit Gleis in der Mitte des Rahmenteils   
* `frame_side_double-track_261013.FCStd` ... Zweigleisiger Seitenteil mit zwei Gleisen in der Mitte des Rahmenteils   

<a name="x20"></a>   

# 2. Frontrahmen
Die Längsrahmenteile haben kleine Haken (2 mm), damit sie zusammenhalten. Deshalb unterscheidet man   
* Frontrahmen West   
* Frontrahmen Süd (Mitte)   
* Frontrahmen Ost   

_**Zusammenbau**_   
Die Nasen der Frontrahmen werden zusammengehängt und durch die Noppen in den Querstreben sowie durch M3x25 mm Schrauben fixiert.   

![Rahmenverbindung1](/images/300_pp2_frame_joint1.png "Rahmenverbindung1") ![Rahmenverbindung2](/images/300_pp2_frame_joint2.png "Rahmenverbindung2")     
_Bild 4: Verschraubung der Frontrahmen_   

_**Dateinamen**_:   
Frontrahmen können Aussparungen für Steuerblöcke und/oder den OLED-Block (Steuerblock) enthalten. Dies steht dann in den Dateinamen:   

`frame_front_L_1234_240mm_261013.FCStd`   
` Name _ Typ _L_Fenster_Länge_Datum`   
mit   
`L ......` Lage: E = Ost (East), S = Süd, W = West, N = Nord   
`1234 ...` Fenster (1 bis 4 oder OLED)   

__*Beispiel*__   
Ein Frontrahmen an der Westseite mit Oled-Aussparung und einem Fenster an der 4. Position hat somit den Dateinamen   
`frame_front_W_Oled_4_240mm_261013.FCStd`    

![Rahmen_Front_W_Oled_4](/images/300_Rahmen_Front_W_Oled_4.png "Rahmen_Front_W_Oled_4")   
_Bild 5: Rahmen West mit OLED und Fenster Nummer 4_
 
### Außenmaße des Rahmens
![Rahmen_Front_W_Oled_34_Maße](/images/300_Rahmen_Front_W_Oled_34_dim.png "Rahmen_Front_W_Oled_34_Maße")   

<a name="x30"></a>   

# 3. Rückseitiger Rahmen ("Nord")
Der rückseitige (nördliche) Rahmen wird oft aus Pappelsperrholz gefertigt, da dieser meist einfach zu fertigen und preiswerter ist.   
Es können aber auch 3D-Frontrahmen ohne Aussparungen verwendet werden.   

<a name="x40"></a>   

# 4. Querstreben
Die Querstreben für den 3D-Rahmen unterscheiden sich von den Holzquerstreben durch die Lage der seitlichen Bohrungen, Noppen bei den Bohrungen und die Lage der seitlichen Durchführung:   

![Bohrungen Querstreben](/images/300_3D_pos_holes_cross_member2.png "Bohrungen Querstreben")   
_Bild 6: Maße der seitlichen Bohrungen und Durchführungen bei Holz- und 3D-Querstreben_   

Auf den seitlichen Bohrungen befinden sich Noppen, um die Frontteile zu fixieren. Die Größe der Noppen entspricht in etwa dem Kopf von Senkschrauben M3x25 mm.   

![Noppen Querstreben](/images/300_3D_nubs_cross_member.png "Noppen Querstreben")   
_Bild 7: Noppen auf den seitlichen Bohrungen bei 3D-Querstreben_   

_**Dateiname**_:   
`Rahmen_Quer_230mm_260313.FCStd`   

<a name="x50"></a>   

# 5. Rahmen-Distanzplättchen
Sollte die Zusammenstellung der Front- (oder Nord-) Rahmen zu kurz sein, so kann durch Einfügen von Rahmen-Distanzplättchen die passende Länge erreicht werden. Die Plättchen werden zB zwischen dem Front_E-Rahmen und dem Seitenteil eingefügt und haben Dicken von 0,8 mm, 1 mm, 2,5 mm oder 2 mm.   
![Rahmen-Distanzplättchen](/images/300_3D_frame_spacer_plate1.png "Rahmen-Distanzplättchen")   
_Bild 8: Rahmen-Distanzplättchen_   

_**Dateinamen**_:   
`Rahmen_Distanzplatte_0.8mm_260404.FCStd`   
`Rahmen_Distanzplatte_1.0mm_260404.FCStd`   
usw.   
[Zum Seitenanfang](#up)